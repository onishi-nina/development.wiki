### 埋め込み用HTMLの取得
ライブラリ「twitteroauth」を使用しての取得  
statuses/oembed(GETメソッド)で対象のツイートの埋め込みコードを取得するエンドポイント。  
対象のツイートのURLを指定することでjsonが返ってくる。  

参考:  
[ツイートの埋め込み用HTMLを取得する](https://syncer.jp/Web/API/Twitter/REST_API/GET/statuses/oembed/#section-2)  
[「Twitter oembed API」を使って埋め込みツイートを表示させる！ | もブログ！](http://moblog.absgexp.net/oembed/)

### 注意点
API制限が15分あたりのリクエスト可能回数が制限されている  
リクエスト数は「180」※執筆時

参考：  
[TwitterのAPI制限 [2017/05/07現在] - Qiita](https://qiita.com/mpyw/items/32d44a063389236c0a65)  
[API レート制限 - Twitter 開発者ドキュメント 日本語訳](http://westplain.sakuraweb.com/translate/twitter/Documentation/REST-APIs/Public-API/API-Rate-Limits.cgi)