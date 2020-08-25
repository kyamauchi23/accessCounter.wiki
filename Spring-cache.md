# Spring cache(Cache Abstraction)
- Cache AbstractionはSpringでキャッシュ機能を使用するためのライブラリ
- Spring Cacheでは抽象的なキャッシュ機能の枠組みを提供します。そのため、内部の具体的な実装を気にせずに簡単にキャッシュ機能を使うことができます
- DBアクセスなど処理に時間が掛かるメソッドなどに使用します
- setメソッドでは本来の更新処理に加えてキャッシュ値の更新を行います

## キャッシュ
- よく使うデータへのアクセスを速くするために、より高速な記憶装置に一時的に保存する仕組み

 例）訪問した “ ウェブページの情報 ” を一時的に保存する仕組み（またはその一時的なデータそのもの）のことで、よく訪問するページの表示スピードが上がるというメリットがある。ページを表示する際には、そのページのデータをダウンロードする必要があるが、画像やテキスト情報など、キャッシュという一時的な保存データがスマホやPC内にあることで、再表示のスピードが上がる。

## 既存のキャッシュライブラリを使用可
- Generic
- JCache (JSR-107) (EhCache 3, Hazelcast, Infinispan, etc)
- EhCache 2.x
- Hazelcast
- Infinispan
- Couchbase
- Redis 　　　　（今回はこれ使いそう）
- Caffeine等



# Spring Cacheの主な機能
## @Cacheable
- メソッドを呼び出した結果（戻り値）をキャッシュすることが出来るアノテーション
- @Cacheable("xxx")でキャッシュに名前をつけることができます。

※指定した引数に対して、メソッドが既に実行されているかどうかをチェックする
- 実行されていた場合、実際のメソッドを実行せずにキャッシュを返却する。
- 実行されていない場合、そのメソッドを実行し、結果をキャッシュに格納する。

## @CachePut
- @CachePutでキャッシュの値を更新できます。
- @CachePutを付与したメソッドの結果でキャッシュが更新されます。

## @CacheRemove
- @CacheRemoveでキャッシュの値を削除できます。
- @CacheRemoveを付与したメソッドで引数をキーとしてキャッシュを削除します。

## @CacheRemoveAll
- @CacheRemoveAllを指定するとキャッシュ全体を削除できます。



### 参考サイト
- http://pppurple.hatenablog.com/entry/2017/02/21/235733
- https://rennnosukesann.hatenablog.com/entry/2019/08/12/100220
