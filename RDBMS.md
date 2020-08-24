# RDBMSとは
### RDBMS【 Relational DataBase Management System 】
* 関連性のあるデータを表形式( Excelのように)で紐づけて管理するデータマネジメントシステム
* RDBは一件のデータを複数の属性の値の組として表現し、組を列挙することでデータを格納していく方式

例）MySQL、PostgreSQL、SQLite等


### MySQLとは
* オープンソース(GPL)で基本的に無料
* Linux、Windows、Mac OS Xなど複数のOSで利用可
* 巨大サイトの利用に耐える頑丈さ
* 操作方法はシンプル
* オラクルが開発(サン・マイクロシステムズより買収)
* 便利な管理ツールが充実(phpMyAdmin、MySQL Workbenchなど)

### PostgreSQLとは
* オープンソース(GPL)で基本的に無料
* Linux、Windows、Mac OS Xなど複数のOSで利用可
* PostgreSQL Global Development Groupによって開発
* 多機能である

### MySQLとPostgreSQLの違い
|    |  MySQL  |  PostgreSQl  |
| ---- | ---- | ---- |
|  一言で |  シンプルなWebサービスに向いている  | 	多機能　 |
|  コスト |  △  | ○　 |
|  ストレージアーキテクチャ |  更新型 | 追記型　  |
|  便利機能 |  | PostGIS というサードパーティの OSS ツール<br>　(PostgreSQL が選ばれる理由)  |


* コスト：ポスグレはオープンソースなので、無料。MySQLは無料〜¥600,000/年
* ストレージアーキテクチャ:

 　　更新型・・・更新する場合は既存データをそのまま書き換え

 　　追記型・・・既存レコードを保持したまま、空き領域を使用して更新データを追記する

- PostGIS
   - PostgreSQL データベースで地理空間情報を扱うための拡張である
   - 地理データ型として、点、線分、ポリゴン とそれらの複数の組み合わせを扱うことができる。
   - 地理空間情報とそれ以外の情報を組み合わせて検索することができる


- 多機能
  - ストアドプロシージャ・トリガ・ビュー・ユーザー定義関数・トランザクション……。

### 扱えるデータ型やコマンド、書き方等についてのリンク
- [MySQLとPostgresのデータ型対応表](https://qiita.com/suin/items/85b1e3eebb99777b171d)
- [MySQLとPostgreSQLコマンド比較表](https://qiita.com/aosho235/items/c657e2fcd15fa0647471)
- [PostgreSQLに入門して感じた18のギャップ](https://qiita.com/laqiiz/items/05975f662fc9697cfd21)


### postgreSQLの拡張性についてのリンク
- https://www.ntt-tx.co.jp/column/postgresql_blog/20180320/
- PostgreSQLでは自分でデータ型を作成して組み込むことが可能、データ定義がユーザー定義
- 型に固有の操作を、アプリケーション側ではなくデータベース側に任せられる点が大きい。特に、比較演算をデータベース側で行うことにより、データベースからアプリケーションへのデータ転送量の減少も期待できます
- 例）分数型のデータを扱う、型変換


参考サイト
- https://employment.en-japan.com/engineerhub/entry/2017/09/05/110000
- https://agency-star.co.jp/column/postgresql
