## 株価取得ロジック

株価取得ロジックは、大きく分けて2種類の方法でデータを取得しています。

- APIによる取得

`pandas-datareader`などのライブラリを使って、API経由でデータを取得します。

- クローリング・スクレイピングによる取得

`BeautifulSoup`などのライブラリを使って、Web上のデータを取得します。

2種類に分けている理由は、`pandas-datareader`で取得できるデータについて金曜日の株価が翌月曜日に更新されるためです。

クローリング・スクレイピングを使用せずに、APIでの取得のみを行った方が、信頼性が高いのですが、上記の理由により必要最小限の範囲でクローリング・スクレイピングによる株価取得を併用しています。

## 利用方法

あらかじめ[リポジトリトップ](https://github.com/ds-hack/data-infrastracture/)のREADME-インストールに従って、必要なインストールを行っておきます。

クーロンジョブを含むローカルデプロイは、Makefileに登録しているため、makeコマンドにより起動できます。

```
make up-local
```

データの取得は日次のクーロンジョブで、Companyテーブルのレコードを参照して行います。

1. `Company`テーブルにレコードを登録する。
2. `Company`テーブルに含まれる全てのStockCodeを参照し、取得した株価データを`StockPrice`テーブルに格納する。

Companyテーブルに登録する情報は、[DBドキュメント](https://ds-hack.github.io/data-infrastracture/index.html)を参照。

## クラス設計 (Abstract Factory)

![stock_class_diagram](https://user-images.githubusercontent.com/56133802/76170304-fe3aba00-61c3-11ea-90b2-3447a92cb04f.png)

クラス図ではインターフェース(StockAPIクラスやStockCrawlerクラス)を記載していますが、ダックタイピングを利用しているので、実際には作成していません。（設計の意図を分かりやすくするために図に載せています）

当面は日本企業に絞って、株価データの分析を行う予定ですが、将来的に国外の株式市場も扱うことになった場合の変更が予想される箇所をカプセル化出来るような設計を意識しました。

APIの取得先やクローリングの取得先は、日本企業のみを扱う場合でもAPIやWebが利用不可となったり、API仕様やWeb構成が変更されたことにより、システムが動かなくなる可能性があるので、クラスを切り出しています。

各クラスの責務を下記にまとめます。

### StockClientクラス

StockFactoryクラスを使って必要なAPIとCrawlerをインスタンス化し、対象の銘柄コードと共に、StockManagerクラスに渡す。

株価の取得自体はStockManagerクラスが担当し、StockClientクラスは戻された結果をDBに格納する。

### StockFactoryクラス

JP・US・EUなど国や市場によって、使用するAPIとCrawlerは異なるので、特定のファミリ(JP・US・EU等)に必要なAPIとCrawlerを生成する責務をFactoryクラスに持たせる。

上記によって、StockClientクラスやStockManagerクラスで条件分岐によるAPIやCrawlerの判定を実装せずに済むため、凝集度が高くなり、複雑化が防止できる。

### StockManagerクラス

StockAPIクラスとStockCrawlerクラスを受け取り、それらを使って株価を取得する。また、それらをStockPriceテーブルのDTOに整形した上で、StockClientクラスに返却する。

StockManagerクラスは具体的にどのStockAPI,StockCrawlerを使用しているのかは関知せず、それぞれの`get_stock_price()`メソッドを呼び出している。実装は隠蔽されているため、APIとCrawlerを切り替えてもStockManagerクラスに影響は及ばない。

### StockAPIクラス

`get_stock_price()`インタフェースを実装し、API経由で株価データを取得する。

今回は`pandas-datareader`を使ってstooqというポーランドのサイトからデータを取得するStooqAPIクラスを実装したが、異なるAPIや異なるデータソースが必要となった場合も`get_stock_price()`を実装し、StockFactoryクラスで生成するStockAPIクラスを変更するだけで、API経由のデータ取得処理を変更できる。

### StockCrawlerクラス

`get_stock_price()`インタフェースを実装し、Webクローリング経由で株価データを取得する。

StockAPIクラス同様にCrawlerも容易に切り替えが可能となる。今回はhttps://kabutan.jp/ からのクローリングを行うKabutanCrawlerクラスを実装した。