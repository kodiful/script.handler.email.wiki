RunPluginビルトイン関数を用いて、他のKodiアドオンから音声合成ハンドラを利用できます。
以下は“hello”を音声合成して発話する簡単な実行例です。

<pre>
xbmc.executebuiltin('RunPlugin(plugin://script.tts.wrapper/?text=hello)')
</pre>

***

### API仕様

音声合成ハンドラは以下の引数をサポートします。

|引数名|内容|指定しない場合|
|:---|:---|:---|
|lang|言語（※１）|アドオン設定の言語の指定にしたがいます|
|amp|音量（0.0〜2.0、標準1.0、※２）|アドオン設定の音量の指定にしたがいます|
|speed|速度（0.0〜3.0、標準1.0、※３）|アドオン設定の速度の指定にしたがいます|
|silent|音声合成結果を再生しない場合（ファイル出力するだけの場合）はtrueを、再生する場合はfalseを指定してください|音声合成結果を再生します|
|text|音声合成する文字列<br/>txt_fileが指定されている場合この指定は無視されます|アドオン設定のテスト文字列の指定にしたがいます|
|txt_file|音声合成する文字列を記述したテキストファイルの絶対パス|textの指定にしたがいます|
|wav_file|音声合成結果の出力先とするファイルの絶対パス|ファイル出力されません|

#### ※１　言語

各国語に対して以下の値を指定してください。
自動判定する場合はautoを指定してください。

|言語|値|
|:---|:---|
|アフリカーンス語|Afrikaans|
|イタリア語|Italian|
|オランダ語|Dutch|
|カタロニア語|Catalan|
|カンナダ語|Kannada|
|ギリシャ語|Greek|
|クロアチア語|Croatian|
|スウェーデン語|Swedish|
|スペイン語|Spanish|
|スロバキア語|Slovak|
|スワヒリ語|Swahihi|
|タミル語|Tamil|
|チェコ語|Czech|
|デンマーク語|Danish|
|ドイツ語|German|
|トルコ語|Turkish|
|ハンガリー語|Hungarian|
|フィンランド語|Finnish|
|フランス語|French|
|ポーランド語|Polish|
|ポルトガル語|Portuguese|
|ラトビア語|Latvian|
|ルーマニア語|Romanian|
|英語|English|
|日本語|Japanese|

言語としてJapaneseを選択した場合は、音声合成ソフトウェアとしてOpenJTalkが使用されます。
Japanese以外を選択した場合は、音声合成ソフトウェアとしてeSpeakが使用されます。

#### ※２　音量

指定した値（amp）は以下のように変換され、各音声合成ソフトウェアのオプションとして引き渡されます。

|音声合成ソフトウェア|オプション|引き渡される値|
|:---|:---|:---|
|eSpeak|-a|amp*100|
|OpenJTalk|-g|10*log(amp)/log(10)|

#### ※３　速度

指定した値（speed）は以下のように変換され、各音声合成ソフトウェアのオプションとして引き渡されます。

|音声合成ソフトウェア|オプション|引き渡される値|
|:---|:---|:---|
|eSpeak|-s|speed*175|
|OpenJTalk|-r|speed|


***

### ファイル出力の確認

ファイル出力の完了を待って次の処理を実行するために、以下のように出力ファイルの有無を確認してください。

<pre>
# 音声合成結果をWAV_FILEに出力
xbmc.executebuiltin('RunPlugin(plugin://script.tts.wrapper/?text=hello&silent=true&wav_file=%s)' % urllib.quote(WAV_FILE))
# WAV_FILEの生成を確認
while not os.path.exists(WAV_FILE):
  sleep(0.1)
# 出力されたWAV_FILEを再生
xbmc.executebuiltin('PlayMedia(%s)' % WAV_FILE)
</pre>