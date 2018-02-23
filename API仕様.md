RunPluginビルトイン関数を用いて、他のKodiアドオンから電子メールクライアントのメール送信機能を利用できます。
以下は、メッセージ _hello_ を、_foo@[]()kodiful.com_ へ送信する簡単な実行例です。

<pre>
xbmc.executebuiltin('RunPlugin(plugin://script.handler.email/?action=send&to=foo@kodiful.com&message=hello)')
</pre>

### API仕様

電子メールクライアントのアドオンID、および送信機能の引数は以下の通りです。

|アドオンID|
|:---|
|script.handler.email|


|引数名|内容|その他|
|:---|:---|:---|
|action|send（固定文字列）|省略不可|
|to|送信先のメールアドレス（※１）|省略不可|
|cc|同報先のメールアドレス（※１）||
|subject|件名の文字列||
|message|本文の文字列||

（※１）複数ある場合はカンマ（,）で区切ってください。

### データを変数に格納して実行する例

引数を辞書に格納してurllib.urlencodeした文字列を、RunPluginビルトイン関数の引数として記述します。

<pre>
subject = 'あいさつ'
message = 'こんにちは'
to = 'foo@kodiful.com'
cc = 'bar@kodiful.com'
values = {'action':'send', 'subject':subject, 'message':message, 'to':to, 'cc':cc}
postdata = urllib.urlencode(values)
xbmc.executebuiltin('RunPlugin(plugin://script.handler.email/?%s)' % (postdata))
</pre>