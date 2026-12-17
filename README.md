# DuckDB ハンズオン

手元の CSV に SQL を直接投げて集計するところまでを、30 分ほどで一通り体験するハンズオンです。

DuckDB はサーバを立てずに使える分析用のデータベースです。ざっくり言うと「集計に強い SQLite」で、CSV や Parquet のファイルを取り込まずに、そのまま `FROM` に書いて SQL を実行できます。

## 準備

macOS なら Homebrew でインストールできます。

```sh
brew install duckdb
```

```sh
duckdb --version
```

このハンズオンは DuckDB v2.0.1 で動作を確認しています。

次に、このリポジトリをクローンして中に移動します。以降のコマンドはすべてこのフォルダで実行します。

```sh
git clone https://github.com/kuracchi-enj/duckdb-hanson.git
cd duckdb-hanson
```

## サンプルデータ

`sales.csv` は、架空の小売チェーンの 2026 年 1 年分の売上データ（10,000 行）です。値はランダムに作ったもので、実在の店舗や商品とは関係ありません。

| 列 | 内容 | 例 |
|:---|:---|:---|
| `order_id` | 注文番号（1〜10000） | `1` |
| `order_date` | 注文日 | `2026-10-26` |
| `store` | 店舗（6 店舗） | `福岡店` |
| `category` | カテゴリ（食品、飲料、日用品、家電、衣料） | `食品` |
| `product` | 商品名（12 商品） | `おにぎり` |
| `quantity` | 個数 | `2` |
| `unit_price` | 単価（円） | `150` |
| `amount` | 金額（個数 × 単価） | `300` |
| `payment` | 支払方法（現金、カード、QR） | `現金` |

## DuckDB の起動

引数なしで `duckdb` を実行すると、対話モードで起動します。このハンズオンの SQL はここに貼り付けて実行してください。

```sh
duckdb
```

SQL の末尾には `;` が必要です。終了するときは `.quit` と入力します。

対話モードに入らずに 1 本だけ実行したいときは、`-c` で SQL を渡します。

```sh
duckdb -c "SELECT COUNT(*) FROM 'sales.csv';"
```

## Step 1. CSV の中身を見る

ファイル名をそのまま `FROM` に書けば、CSV をテーブルのように読めます。

```sql
SELECT * FROM 'sales.csv' LIMIT 5;
```

DuckDB は区切り文字、ヘッダの有無、各列の型をファイルの中身から自動で推定します。推定された型は `DESCRIBE` で確認できます。

```sql
DESCRIBE SELECT * FROM 'sales.csv';
```

`order_date` が `date`、`quantity` や `amount` が `bigint` になっていれば、日付や数値として扱えています。

## Step 2. 集計する

店舗ごとの注文件数と売上合計を出してみます。

```sql
SELECT store, COUNT(*) AS orders, SUM(amount) AS total
FROM 'sales.csv'
GROUP BY ALL
ORDER BY total DESC;
```

大阪店が 4,919,734 円で 1 位になれば正解です。

`GROUP BY ALL` は DuckDB の便利な構文で、`SELECT` に書いた列のうち集計関数を使っていない列（ここでは `store`）でグループ化してくれます。`GROUP BY store` と同じ意味ですが、列が増えても書き直さずに済みます。

## Step 3. 条件で絞り込む

`WHERE` で条件を付けます。12 月の家電の売上を、商品ごとに見てみましょう。

```sql
SELECT product, SUM(quantity) AS qty, SUM(amount) AS total
FROM 'sales.csv'
WHERE category = '家電'
  AND order_date BETWEEN DATE '2026-12-01' AND DATE '2026-12-31'
GROUP BY ALL
ORDER BY total DESC;
```

`order_date` は日付型として読まれているので、日付どうしで大小を比べられます。

## Step 4. クロス集計する

店舗を縦、カテゴリを横に並べた表は `PIVOT` 1 文で作れます。Excel のピボットテーブルと同じ考え方です。

```sql
PIVOT 'sales.csv'
ON category
USING SUM(amount)
GROUP BY store
ORDER BY store;
```

`ON` に横へ並べる列、`USING` に表の中に入れる値、`GROUP BY` に縦に並べる列を書きます。普通の SQL で同じ表を作ると、カテゴリの数だけ `CASE WHEN` を並べることになります。

## Step 5. 月別の推移と前月比を出す

まずは月ごとの売上です。`strftime` で日付を `2026-01` の形の文字列に変換して、その値でグループ化します。

```sql
SELECT strftime(order_date, '%Y-%m') AS month, SUM(amount) AS total
FROM 'sales.csv'
GROUP BY ALL
ORDER BY month;
```

前月比も付けてみます。ウィンドウ関数の `lag()` を使うと、1 つ前の行の値を取ってこられます。

```sql
WITH monthly AS (
  SELECT strftime(order_date, '%Y-%m') AS month, SUM(amount) AS total
  FROM 'sales.csv'
  GROUP BY ALL
)
SELECT
  month,
  total,
  round(100.0 * (total / lag(total) OVER (ORDER BY month) - 1), 1) AS mom_pct
FROM monthly
ORDER BY month;
```

`mom_pct` が前月比（%）です。1 月は前月がないので `NULL` になります。

`WITH` を使わずに 1 つの `SELECT` で書こうとすると、`Cannot mix aggregates with non-aggregated columns!` というエラーになります。`SUM()` で集計した結果にさらにウィンドウ関数をかけるときは、このように `WITH` で集計を先に済ませておくと通ります。

## Step 6. 結果をファイルに書き出す

`COPY ... TO` で、クエリの結果をファイルに保存できます。Step 4 のクロス集計を CSV に書き出してみます。

```sql
COPY (
  PIVOT 'sales.csv' ON category USING SUM(amount) GROUP BY store ORDER BY store
) TO 'pivot.csv' (HEADER);
```

Parquet 形式でも書き出せます。Parquet は分析用の列指向ファイル形式で、CSV より小さく、読み込みも速いのが特徴です。

```sql
COPY (SELECT * FROM 'sales.csv') TO 'sales.parquet' (FORMAT parquet);
```

v2.0.1 で試したところ、約 630KB の CSV が約 87KB の Parquet になりました。

書き出した Parquet も CSV と同じように `FROM` に書いて読めます。

```sql
SELECT category, SUM(amount) AS total
FROM 'sales.parquet'
GROUP BY ALL
ORDER BY total DESC;
```

## Step 7. データベースファイルに保存する

ここまでは、毎回 CSV を直接読んでいました。何度も使うデータはテーブルとしてデータベースファイルに保存しておくこともできます。

いったん `.quit` で抜けて、ファイル名を付けて起動し直します。ファイルがなければ新しく作られます。

```sh
duckdb hands_on.duckdb
```

CSV からテーブルを作ります。

```sql
CREATE TABLE sales AS SELECT * FROM 'sales.csv';
```

以降は普通のデータベースと同じようにテーブル名で参照できます。

```sql
SELECT payment, COUNT(*) AS orders FROM sales GROUP BY ALL ORDER BY orders DESC;
```

`.quit` で抜けたあとに `duckdb hands_on.duckdb` で開き直しても、`sales` テーブルは残っています。

## 演習

ここまでの内容を使って、次の 3 つを集計してみてください。解答は折りたたんであります。

### 演習 1. 支払方法ごとの売上と構成比

支払方法ごとに、売上合計と、全体の売上に占める割合（%）を出してください。

<details>
<summary>解答例</summary>

```sql
SELECT
  payment,
  SUM(amount) AS total,
  round(100.0 * SUM(amount) / SUM(SUM(amount)) OVER (), 1) AS share_pct
FROM 'sales.csv'
GROUP BY ALL
ORDER BY total DESC;
```

`SUM(SUM(amount)) OVER ()` で、集計後の全行の合計（全体の売上）を取っています。

</details>

### 演習 2. 店舗ごとに一番売れた商品

店舗ごとに、売上金額が一番大きい商品を 1 つずつ出してください。

<details>
<summary>解答例</summary>

```sql
SELECT store, product, SUM(amount) AS total
FROM 'sales.csv'
GROUP BY store, product
QUALIFY row_number() OVER (PARTITION BY store ORDER BY total DESC) = 1
ORDER BY store;
```

`QUALIFY` は、ウィンドウ関数の結果で行を絞り込む構文です。`WHERE` や `HAVING` と違って、`row_number()` などの結果を条件に使えます。

ここでは `GROUP BY ALL` ではなく、列を明示して `GROUP BY store, product` と書いています。v2.0.1 では `QUALIFY` と `GROUP BY ALL` を一緒に使うと、`Combining QUALIFY with GROUP BY ALL is not supported yet` というエラーになるためです。

</details>

### 演習 3. 曜日別の売上

曜日ごとの売上合計を、月曜日から日曜日の順に出してください。

<details>
<summary>解答例</summary>

```sql
SELECT isodow(order_date) AS dow, dayname(order_date) AS day, SUM(amount) AS total
FROM 'sales.csv'
GROUP BY ALL
ORDER BY dow;
```

`isodow()` は月曜日を 1、日曜日を 7 とする曜日番号を返します。曜日名で並べると英語のアルファベット順になってしまうので、番号で並べています。

</details>

## 後片付け

ハンズオン中に作ったファイルは次の 3 つです。不要になったら削除してください。

```sh
rm pivot.csv sales.parquet hands_on.duckdb
```

## 参考

- [DuckDB 公式ドキュメント](https://duckdb.org/docs/)
- [DuckDB の GitHub リポジトリ](https://github.com/duckdb/duckdb)
