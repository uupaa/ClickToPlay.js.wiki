ClickToPlay.js は [`<video>`, `<audio>`, WebAudio の autoplay に関する機能制限](#auto-play-restricted)を回避するためのライブラリです。

```js
// 指定した個数分の <video>, <audio>, AudioContext の初期化終了で readyCallback をコールバックします
// 画面のタッチ判定は document.body で行っています

var readyCallback = function(video,   // @arg HTMLVideoElementArray
                             audio,   // @arg HTMLAudioElementArray
                             sound) { // @arg WebAudioContextArray
    console.log("auto-play ready");

    playBGM( sound[0] ); // WebAudio を使い BGM を再生します
};

var clickToPlay = new ClickToPlay({ video: 1, audio: 1, sound: 1 },
                                  readyCallback, document.body);
```


## auto-play restricted

Mobile Safari と Chrome for Android には `<video>`, `<audio>`, WebAudio の利用に関する重大な制限があります。

- `<video>`, `<audio>`, WebAudio は、ユーザアクション(画面のタッチやクリック)を起点とした流れの中でダウンロードや再生を開始する必要があります
    - つまり`[再生]`ボタンクリックや画面タップの流れで `video.play()` はできますが、ページをロードしただけで巨大な動画ファイルを勝手にダウンロードし再生する事はできません
    - 制限された状態だと、ファイルのダウンロードは始まらず再生もできません(WebAudio は音が鳴りません)
- この制限は iOS デバイス(iPhone, iPad, iPod) と Chrome for Android 51+ 以降に存在します
- 制限を解除したそのノードやコンテキストにおいてはページをリロードするまで制限が解除された状態になります

- `<video>` の制限
    - audio.src = `video-url` に指定したファイルは、touchstart, touchend, click などの DOMEvent ハンドラ内で
      video.load() や video.play() メソッドを実行しないとダウンロードが始まりません
    - `setTimeout(...)` などのユーザアクションとは無関係な Timer API を途中に挟んでしまうと、制限解除に失敗します

- `<audio>` の制限
    - audio.src = `sound-url` に指定したファイルは、touchstart, touchend, click などの DOMEvent ハンドラ内で
      audio.load() や audio.play() メソッドを実行しないとダウンロードが始まりません(つまり音が鳴りません)
    - `setTimeout(...)` などのユーザアクションとは無関係な Timer API を途中に挟んでしまうと、制限解除に失敗します

- WebAudio の制限
    - touchstart, touchend, click などの DOMEvent ハンドラ内で `AudioBufferSourceNode#start()` を実行しないと音がでません
    - 音源ファイルのダウンロードや `AudioContext.decodeAudioData()` は可能です
    - `setTimeout(...)` などのユーザアクションとは無関係な Timer API を途中に挟んでしまうと、制限解除に失敗します

[iOS デバイスにおける WebAudio の制限](https://gist.github.com/uupaa/f3ecf8c50412641b4f43#ios-%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B-webaudio-%E3%81%AE%E5%88%B6%E9%99%90) も参照してください。
