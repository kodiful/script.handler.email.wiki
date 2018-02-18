RunPluginビルトイン関数を用いて、他のKodiアドオンから電子メールクライアントのメール送信機能を利用できます。
以下は、メッセージ _hello_ を、_foo＠kodiful.com_ へ送信する簡単な実行例です。

<pre>
xbmc.executebuiltin('RunPlugin(plugin://script.handler.email/?action=send&to=foo@kodiful.com&message=hello)')
</pre>

***

### API仕様

LINE Notifyハンドラは以下の引数を使用します。
引数は省略できません。

|引数名|内容||
|:---|:---|:---|
|action|send（固定文字列）|省略不可|
|to|送信先のメールアドレス|省略不可|
|cc|同報先のメールアドレス||
|subject|件名の文字列||
|message|本文の文字列||

***

### データを変数に格納して送信する例

引数を辞書に格納してurllib.urlencodeした文字列を、RunPluginビルトインの引数として記述します。

<pre>
subject = 'あいさつ'
message = 'こんにちは'
to = 'foo@kodiful.com'
cc = 'bar@kodiful.com'
values = {'action':'send', 'subject':subject, 'message':message, 'to':to, 'cc':cc}
postdata = urllib.urlencode(values)
xbmc.executebuiltin('RunPlugin(plugin://script.handler.email/?%s)' % (postdata))
</pre>