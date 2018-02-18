RunPluginビルトイン関数を用いて、他のKodiアドオンからLINE Notifyハンドラを利用できます。
以下は、“mytoken”と名前をつけたトークンを用いて、メッセージ“hello”を、LINE Notifyへ送信する簡単な実行例です。

<pre>
xbmc.executebuiltin('RunPlugin(plugin://script.handler.line.notify/?action=send&name=mytoken&message=hello)')
</pre>

***

### API仕様

LINE Notifyハンドラは以下の引数を使用します。
引数は省略できません。

|引数名|内容|
|:---|:---|
|action|send（固定文字列）|
|name|トークン名の文字列|
|message|メッセージの文字列|

***

### トークン名、メッセージを変数に格納して送信する例

引数を辞書に格納しurllib.urlencodeした文字列を、RunPluginビルトインの引数として記述します。

<pre>
name = 'mytoken'
message = 'こんにちは'
values = {'action':'send', 'name':name, 'message':message}
postdata = urllib.urlencode(values)
xbmc.executebuiltin('RunPlugin(plugin://script.handler.line.notify/?%s)' % (postdata))
</pre>