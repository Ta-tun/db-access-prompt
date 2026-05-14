# DBアクセス一覧化プロンプト集

Terasoluna Batch / Spring JDBC プロジェクトのソースコード（SQL管理XML・DAOクラス）を  
AIに読み込ませて、DBアクセス一覧をExcelに出力するためのプロンプト集です。

---

## 背景

従来はサクラエディタでSQL IDをgrepして、機能ごとにExcelへ手作業で転記していました。  
この作業をAIを使って効率化するために作成したプロンプト集です。  
同じような作業をしている方の参考になれば幸いです。

---

## 対象環境

- フレームワーク：**Terasoluna Batch / Spring JDBC**
- SQL管理：XMLファイルに `<sql id="...">` タグでSQL定義
- DAOの呼び出し：SQL IDを文字列でJdbcTemplate / SqlSessionTemplateに渡すパターン
- 言語：Java

---

## できること

XMLとDAOのソースコードをAIに貼り付けるだけで、以下の情報を抽出してExcel一覧を生成できます。

| 項目 | 内容 |
|------|------|
| 機能名 | パッケージ名・クラス名から推定 |
| DAOクラス名 / メソッド名 | ソースから抽出 |
| SQL ID | XMLのid属性から抽出 |
| SQL種別 | SELECT / INSERT / UPDATE / DELETE |
| 書き込みテーブル | INSERT INTO / UPDATE / DELETE FROM 句から抽出 |
| 読み取りテーブル | FROM / JOIN 句から抽出 |
| 備考 | INSERT INTO ... SELECT 形式は「SELECT-INSERT」と自動付与 |

`INSERT INTO ... SELECT ...` のような複合SQL（SELECT-INSERT）も、  
書き込み先と読み取り元テーブルを分けて正確に抽出します。

---

## 使い方

[db_access_prompt_terasoluna.md](./db_access_prompt_terasoluna.md) を開き、ステップ順にAIへ貼り付けてください。

| ステップ | 内容 | AIへの入力 |
|----------|------|------------|
| 1 | SQL管理XMLを解析 | XMLファイルの中身 |
| 2 | DAOクラスを解析 | Javaファイルの中身 |
| 3 | 機能名を対応付け | ステップ2のJSON出力 |
| 4 | XMLとDAOを突合・整合チェック | ステップ1＋3のJSON出力 |
| 5 | Excel出力用Pythonスクリプトを生成 | ステップ4のJSON出力 |

ファイルが複数ある場合は、ステップ1・2をファイルごとに繰り返してJSONをマージしてから  
ステップ3以降に進んでください。

ファイル数が多い場合は、プロンプト集末尾の **オプション：一括解析Pythonスクリプトの生成プロンプト** を使うと  
ローカルで自動解析することもできます。

---

## 動作確認

- Claude Sonnet（claude.ai）

他のAI（ChatGPT、Gemini等）でも基本的に動作すると思いますが、未確認です。

---

## ファイル構成

```
.
├── README.md                              # このファイル
└── db_access_prompt_terasoluna.md         # プロンプト集本体
```

---

## ライセンス

MIT License  
自由に使用・改変・再配布していただいて構いません。
