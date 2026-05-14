# DBアクセス一覧化プロンプト集（Terasoluna Batch / Spring JDBC 向け）

## 概要

Terasoluna Batch の SQL管理XML と DAOクラス（JdbcTemplate / SqlSessionTemplate）から  
「機能名 → DAOメソッド → SQL ID → SQL種別 → テーブル名」を一覧化するためのAIプロンプト集です。

各プロンプトにソースコードを貼り付けて順番に実行することで、Excel出力用のデータを生成できます。  
ファイルが複数ある場合はステップ1・2をファイルごとに繰り返し、JSONをマージしてからステップ3以降に進んでください。

---

## ステップ1：SQL管理XMLの解析

```
以下はTerasoluna BatchのSQL管理XMLです。解析して指定のJSON形式で出力してください。

【SQL種別の判定ルール】
- SQL本文の先頭（コメント・空白・改行を除いた最初のキーワード）で判定する
  SELECT → SELECT、INSERT → INSERT、UPDATE → UPDATE、DELETE → DELETE
- INSERT INTO ... SELECT ... FROM ... の形式（SELECT-INSERT）は
  SQL種別を INSERT とすること（SELECT キーワードが含まれていても先頭優先）

【テーブル名の抽出ルール】
テーブルの役割を以下のように書き込み・読み取りで分けて抽出する。
エイリアス・スキーマ名は除外すること。

  write_tables（書き込み対象）：
  - INSERT INTO <テーブル名>
  - UPDATE <テーブル名>
  - DELETE FROM <テーブル名>

  read_tables（読み取り対象）：
  - SELECT ... FROM <テーブル名>
  - JOIN / LEFT JOIN / INNER JOIN / OUTER JOIN <テーブル名>
  - INSERT INTO ... SELECT ... FROM <テーブル名>（SELECT-INSERTのFROM句）

- write_tables と read_tables の両方に同じテーブルが入る場合はそのまま両方に記載する
- サブクエリ内のテーブルも対象に含める

【その他の抽出ルール】
- <sql id="..."> タグのid属性の値 → SQL ID
- ファイル名またはパス（可能であれば）

【出力形式】
余分な説明・コードブロック記号は不要です。JSONのみ出力してください。

[
  {
    "sql_id": "selectUserById",
    "sql_type": "SELECT",
    "write_tables": [],
    "read_tables": ["m_user", "m_user_role"],
    "source_file": "UserSql.xml",
    "note": ""
  },
  {
    "sql_id": "insertWorkFromSource",
    "sql_type": "INSERT",
    "write_tables": ["work_table"],
    "read_tables": ["source_table"],
    "source_file": "WorkSql.xml",
    "note": "INSERT INTO ... SELECT 形式"
  },
  ...
]

【対象ファイル内容】
---
{ここにXMLの内容を貼り付ける}
---
```

---

## ステップ2：DAOクラスの解析

```
以下はTerasoluna BatchのDAOクラス（Java）です。解析して指定のJSON形式で出力してください。

【抽出ルール】
- クラス名（パッケージ名を含むフルクラス名）
- 各publicメソッドの名前
- メソッド内でSQL IDを参照している箇所を特定する
  以下のパターンを対象とする：
  - jdbcTemplate.query("SQL_ID", ...)
  - jdbcTemplate.queryForList("SQL_ID", ...)
  - jdbcTemplate.queryForObject("SQL_ID", ...)
  - jdbcTemplate.update("SQL_ID", ...)
  - sqlSession.selectList("SQL_ID", ...)
  - getSqlSession().selectOne("SQL_ID", ...)
  - queryRunner.query("SQL_ID", ...)
  - その他、文字列リテラルとして渡されているSQL IDと思われるもの
- SQL IDが定数（static final String）で定義されている場合は、定数名と値を対応付けて解決する

【出力形式】
余分な説明・コードブロック記号は不要です。JSONのみ出力してください。

[
  {
    "dao_class": "com.example.batch.dao.UserDao",
    "dao_method": "findById",
    "called_sql_id": "selectUserById",
    "note": ""
  },
  ...
]

※ SQL IDが特定できない場合は called_sql_id を null にして note に理由を記載してください。

【対象ファイル内容】
---
{ここにJavaソースコードを貼り付ける}
---
```

---

## ステップ3：機能名の対応付け

```
以下のDAOデータに「機能名」を付与してください。

【機能名の推定ルール（優先順）】
1. 以下の機能マッピング表に一致するキーワードがクラス名・パッケージ名に含まれる場合はそれを使用
2. マッピング表に一致しない場合は、クラス名から日本語の業務名を推定する
   例：UserDao → ユーザー管理、OrderItemDao → 受注明細処理
3. 判断できない場合は「不明」とし、note に理由を記載する

【機能マッピング表】
※ プロジェクトに合わせて書き換えてください
| クラス名・パッケージ名のキーワード | 機能名             |
|------------------------------------|--------------------|
| user / User                        | ユーザー管理       |
| order / Order                      | 受注処理           |
| payment / Payment                  | 決済処理           |
| stock / Stock / inventory          | 在庫管理           |
| batch / job / step                 | バッチ共通         |

【入力データ（ステップ2の出力JSONをそのまま貼る）】
---
{ここにステップ2のJSON出力を貼り付ける}
---

【出力形式】
余分な説明・コードブロック記号は不要です。JSONのみ出力してください。

[
  {
    "feature_name": "ユーザー管理",
    "dao_class": "com.example.batch.dao.UserDao",
    "dao_method": "findById",
    "called_sql_id": "selectUserById",
    "note": ""
  },
  ...
]
```

---

## ステップ4：XMLとDAOの突合・整合チェック

```
以下の2つのデータを突合して、整合性を確認してください。

【確認内容】
1. DAOが呼び出しているSQL IDがXMLに定義されているか（→ 定義漏れ）
2. XMLに定義されているSQL IDがDAOから呼び出されているか（→ 孤立SQL）
3. SQL種別とDAO側の呼び出しメソッド名が矛盾していないか
   例：SELECT文なのに jdbcTemplate.update() で呼んでいる、など

【XMLデータ（ステップ1の出力JSONをそのまま貼る）】
---
{ここにステップ1のJSON出力を貼り付ける}
---

【DAOデータ（ステップ3の出力JSONをそのまま貼る）】
---
{ここにステップ3のJSON出力を貼り付ける}
---

【出力形式】
余分な説明・コードブロック記号は不要です。JSONのみ出力してください。

{
  "matched": [
    {
      "feature_name": "ユーザー管理",
      "dao_class": "com.example.batch.dao.UserDao",
      "dao_method": "findById",
      "sql_id": "selectUserById",
      "sql_type": "SELECT",
      "write_tables": [],
      "read_tables": ["m_user", "m_user_role"],
      "note": ""
    }
  ],
  "unmatched_dao": [
    {
      "dao_class": "...",
      "dao_method": "...",
      "called_sql_id": "...",
      "note": "XMLに定義なし"
    }
  ],
  "orphan_sql": [
    {
      "sql_id": "...",
      "sql_type": "...",
      "write_tables": [],
      "read_tables": [],
      "note": "DAOから呼ばれていない"
    }
  ]
}
```

---

## ステップ5：Excel出力スクリプトの生成

```
以下のJSONデータをExcelに出力するPythonスクリプトを生成してください。

【要件】
- ライブラリ：openpyxl のみ使用（pip install openpyxl で導入可能）
- 出力ファイル名：db_access_list.xlsx
- シート1「DBアクセス一覧」：matched データを以下の列順で出力
    A: 機能名
    B: DAOクラス名（パッケージ含む）
    C: DAOメソッド名
    D: SQL ID
    E: SQL種別（SELECT / INSERT / UPDATE / DELETE）
    F: 書き込みテーブル（write_tables、複数の場合はカンマ区切りで1セル）
    G: 読み取りテーブル（read_tables、複数の場合はカンマ区切りで1セル）
    H: 備考
- INSERT INTO ... SELECT 形式（write_tablesとread_tablesの両方に値がある INSERT）は
  備考列に「SELECT-INSERT」と自動付与すること
- シート2「要確認」：unmatched_dao と orphan_sql を出力
    A: 区分（「DAOのみ」または「XMLのみ」）
    B: DAOクラス名 または namespace
    C: DAOメソッド名 または SQL ID
    D: 備考
- ヘッダー行は太字、背景色をグレーにする
- 列幅はデータに合わせて自動調整する
- データが0件の場合も正常に動作すること

【入力データ（ステップ4の出力JSONをそのまま貼る）】
---
{ここにステップ4のJSON出力を貼り付ける}
---
```

---

## 使い方まとめ

| ステップ | 何をするか | AIへの入力 | AIの出力 |
|----------|-----------|------------|----------|
| 1 | SQL管理XMLを解析 | XMLファイルの中身 | JSON（SQL定義リスト） |
| 2 | DAOクラスを解析 | Javaファイルの中身 | JSON（DAO呼び出しリスト） |
| 3 | 機能名を対応付け | ステップ2のJSON | JSON（機能名追加済み） |
| 4 | XMLとDAOを突合 | ステップ1＋3のJSON | JSON（突合・整合チェック済み） |
| 5 | Excelスクリプトを生成 | ステップ4のJSON | Pythonスクリプト |

### 複数ファイルがある場合

```
ステップ1をXMLファイルの数だけ繰り返す
  → 得られたJSONを手動でマージ（配列を結合するだけ）
ステップ2をDAOファイルの数だけ繰り返す
  → 得られたJSONを手動でマージ
ステップ3以降は1回でOK
```

### マージの方法（JSONの配列結合）

```
ステップ1を3回実行して以下が得られた場合：
  実行A: [ {...}, {...} ]
  実行B: [ {...} ]
  実行C: [ {...}, {...}, {...} ]

マージ後：
  [ {...}, {...}, {...}, {...}, {...}, {...} ]

（外側の [ ] を一つにして、要素をカンマでつなぐだけでOK）
```

---

## オプション：一括解析Pythonスクリプトの生成プロンプト

ファイル数が多くAIへの貼り付けが大変な場合は、以下でPythonスクリプトを生成してローカルで自動解析できます。

```
以下の条件でPythonスクリプトを生成してください。

【目的】
Terasoluna Batch のプロジェクトを自動解析し、
DBアクセス一覧を db_access_list.xlsx に出力する。

【対象ファイル】
- SQLファイル：src/main/resources 以下の **/*.xml（<sql id="..."> タグを含むもの）
- DAOファイル：src/main/java 以下の **/*Dao.java

【XML解析の仕様】
- xml.etree.ElementTree で <sql id="..."> タグを走査
- SQL本文の先頭キーワード（コメント・空白除去後）で SELECT / INSERT / UPDATE / DELETE を判定
  INSERT INTO ... SELECT ... の形式も先頭が INSERT なので INSERT と判定する
- テーブル名は役割別に分けて抽出（正規表現使用、エイリアス除外）：
    write_tables：INSERT INTO <T> / UPDATE <T> / DELETE FROM <T> の直後
    read_tables ：FROM <T> / JOIN <T> の直後（INSERT-SELECTのFROM句も含む）
- INSERT種別かつ read_tables が空でない場合は note に「SELECT-INSERT」を付与

【DAO解析の仕様】
- re モジュールで以下のパターンを検索：
    jdbcTemplate\.(query|queryForList|queryForObject|update)\(\s*["']([^"']+)["']
    sqlSession\.(selectList|selectOne|insert|update|delete)\(\s*["']([^"']+)["']
- static final String 定数で SQL ID を定義している場合は定数名と値を先に収集して解決する

【機能名の推定】
- パッケージ名から以下のキーワードでマッピング（ファイル先頭に定数として定義し編集しやすくする）
    USER → ユーザー管理
    ORDER → 受注処理
    PAYMENT → 決済処理
  マッチしない場合はクラス名をそのまま使う

【出力】
- openpyxl でシート「DBアクセス一覧」「要確認」の2シート構成で出力
- 列：機能名 / DAOクラス / DAOメソッド / SQL ID / SQL種別 / 書き込みテーブル / 読み取りテーブル / 備考
- INSERT INTO ... SELECT 形式は備考列に「SELECT-INSERT」を自動付与
- ヘッダー行は太字・グレー背景・列幅自動調整

【使用ライブラリ】
xml.etree.ElementTree / re / pathlib / openpyxl（外部ライブラリはopenpyxlのみ）
```
