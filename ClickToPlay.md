## Namespace

Entity of ClickToPlay module is located in the global.WebModule.ClickToPlay.
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> ClickToPlay モジュールの実体は、global.WebModule.ClickToPlay にあります。
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.ClickToPlay でもアクセス可能になります。

## API

- [new ClickToPlay](#new-clicktoplay)
    - [#ready](#clicktoplayprototypeready) - 制限解除済みのリソースを利用可能な状態で true を返します
    - [#video](#clicktoplayprototypevideo) - autoplay 制限解除済みの HTMLVideoElement の配列を取得します
    - [#audio](#clicktoplayprototypeaudio) - autoplay 制限解除済みの HTMLAudioElement の配列を取得します
    - [#sound](#clicktoplayprototypesound) - autoplay 制限解除済みの WebAudio の AudioContext の配列を取得します
- [ClickToPlay.RESTRICTED](#clicktoplayrestricted) - autoplayが制限されている環境で true を返します

## new ClickToPlay

new ClickToPlay(**order**:Object, **readyCallback**:Function, **target**:Node|MouseEvent|TouchEvent = document.body):void は初期化を行い `<video>`, `<audio>`, AudioContext が利用可能な状態になるとコールバックします。

- **order**
    - **order** には、事前に生成し制限を解除した状態でストックしておくリソースの個数を `{ video: UINT8, audio: UINT8, sound: UINT8 }` の形で指定します
        - video には HTMLVideoElement (`<video>`) の個数を指定します
        - audio には HTMLAudioElement (`<audio>`) の個数を指定します
        - sound には WebAudio の AudioContext の個数を指定します
- **readyCallback**
    - 初期化完了で **readyCallback** を readyCallback(**video**:HTMLVideoElementArray, **audio**:HTMLAudioElementArray, **sound**:AudioContextArray):void の形でコールバックします
- **target**
    - **target** には既に発火済みの TouchEvent や MouseEventか、それらのイベントが発火する予定の(監視対象の) DOM Node を指定します
        - **target** に TouchEvent または MouseEvent を指定すると即座に **readyCallback** を呼び出します
        - DOM Node を指定した場合は、touchstart または onclick イベント発生後に **readyCallback** を呼び出します
        - Mobile Safari と Chrome for Android においては、ユーザが画面をタッチすることで autoplay の制限を解除できます


以下は、play button 押下で発生するイベントを利用して制限を解除するコードです。

```html
<input type="button" value="play sound" onclick="playSound()">
<script>
var clickToPlay = null;

function playSound(clickEvent) {
    clickToPlay = new ClickToPlay({ video: 0, audio: 0, sound: 1 }, function(video, audio, sound) {
            var playableAudioContext = sound[0];
                :
                :
                :
        }
    }, clickEvent);
}
</script>
```

こちらは、画面のどこかがタッチされたタイミングで発生するイベントを利用して制限を解除するコードです。

```js
var clickToPlay = new ClickToPlay({ video: 0, audio: 0, sound: 1 }, function(video, audio, sound) {
    var playableAudioContext = sound[0];
        :
        :
        :
}, document.body);
```

## ClickToPlay.prototype.ready

ClickToPlay#ready:Boolean は、制限解除済みのリソースを利用可能な状態で true を返します。

```js
var clickToPlay = new ClickToPlay({ video: 0, audio: 0, sound: 1 }, function(video, audio, sound) {

    console.log(clickToPlay.ready) // -> true

}, document.body);

console.log(clickToPlay.ready) // -> false
```

## ClickToPlay.prototype.video

ClickToPlay#video:HTMLVideoElementArray は制限解除済みの HTMLVideoElement の配列を返します。

## ClickToPlay.prototype.audio

ClickToPlay#audio:HTMLAudioElementArray は制限解除済みの HTMLAudioElement の配列を返します。

## ClickToPlay.prototype.sound

ClickToPlay#sound:AudioContextArray は制限解除済みの AudioContext の配列を返します。

WebAudio が利用できない場合は、null の配列を返します。

## ClickToPlay.RESTRICTED

ClickToPlay.RESTRICTED:Boolean は、autoplayが制限されている環境で true を返します。

- Mobile Safari と Chrome for Android 51+ で true になります

```js
console.log( ClickToPlay.RESTRICTED ) // -> true (Mobile Safari, Chrome for Android 51+)
```
