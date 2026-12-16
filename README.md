# Ayame Labo ドキュメント

- 日時: 2025-10-28
- 作: [時雨堂](https://shiguredo.jp)
- 資料: バージョン: 2026.12.0
- URL:  <https://ayame-labo.shiguredo.app/>

これは時雨堂が提供している [Ayame Labo](https://ayame-labo.shiguredo.app/) のドキュメントです。

## お知らせ

## FAQ

- Ayame Labo とはなんですか？
  - [WebRTC Signaling Server Ayame 仕様](https://github.com/OpenAyame/ayame-spec) に準拠したシグナリングサーバーを提供しているサービスです
- Ayame Labo は無料ですか？
  - 無料で利用できます
- Ayame Labo は日本国外から利用できますか？
  - 日本国外からは利用できません
- Ayame Labo は商用目的で利用できますか？
  - できますが、サインアップとルーム認証の利用が必須になります
- Ayame Labo をサービスに利用できますか？
  - できますが、サインアップとルーム認証の利用が必須になります
- Ayame Labo は法人や個人事業主で利用できますか？
  - できますが、サインアップとルーム認証の利用が必須になります
- Ayame Labo はアカデミックで利用できますか？
  - できますが、サインアップとルーム認証の利用が必須になります
- Ayame Labo は長期間利用しても問題ありませんか？
  - 問題ありません
- Ayame Labo は長時間接続しても問題ありませんか？
  - 問題ありません
- Ayame Labo は転送量制限がありますか？
  - ありません
  - TURN 経由の接続は 1 接続あたり 500 kbps に抑えられます
- Ayame Labo は同時接続制限がありますか？
  - ありません
  - ただし Ayame の仕様上、1 ルームに接続できるのは 2 人までです
- Ayame Labo の接続時間制限はありますか？
  - ありません
- Ayame Labo は STUN を提供していますか？
  - サインアップした場合のみ提供しています
  - STUN は 3478/UDP ポートで提供しています
- Ayame Labo は TURN-UDP を提供していますか？
  - サインアップした場合のみ提供しています
  - TURN-UDP は 3478/UDP ポートで提供しています
- Ayame Labo は TURN 転送量制限がありますか？
  - ありません
- Ayame Labo は TURN-TCP や TURN-TLS を提供していますか？
  - サインアップした場合のみ提供しています
  - TURN-TCP は 3478/TCP ポートで提供しています
  - TURN-TLS は 5349/TCP ポートで提供しています
- Ayame Labo は IPv6 に対応していますか？
  - 対応していません
- Ayame Labo は映像ビットレートの制限はありますか？
  - TURN を利用している場合は 1 接続あたり 500 kbps に抑えられます
- Ayame Labo の SLA はいくつですか？
  - 保証はありません
- Ayame Labo はウェブフック機能を提供していますか？
  - 提供していません
- Ayame Labo は Ayame の HTTP API を提供していますか？
  - 提供していません
- Ayame Labo はサポートを提供していますか？
  - 提供していません
- Ayame Web SDK のサポートは提供していますか？
  - 提供していません
- WebRTC Native Client Momo の Ayame モードのサポートは提供していますか？
  - 提供していません
- メンテナンス告知は行いますか？
  - 行いません
- Ayame Labo の Ayame のバージョンはいくつですか？
  - [2026.2.5](https://github.com/OpenAyame/ayame/releases/tag/2026.2.5) を利用しています
- 認証エラー理由に ``InvalidSignalingKey`` が出ました
  - シグナリングキーが誤っているか、ルーム ID の GitHub Username とシグナリングキーの持ち主が一致していません
- 認証エラー理由に ``MissingGithubUsername`` が出ました
  - シグナリングキーを指定しているのに、ルーム ID の先頭に ``<GitHub Username>@`` を指定していません
- 認証エラー理由に ``MissingAccount`` が出ました
  - ルーム ID に指定した GitHub Username の Ayame Labo アカウントが見つかりません
- 認証エラー理由に ``InvalidJson`` が出ました
  - シグナリングのメッセージが不正か、サインアップ済みの GitHub Username をルーム ID に指定しているのにシグナリングキーを指定していません

## Discord

- サポート
  - しません
- アドバイス
  - します
- フィードバック
  - 歓迎します

<https://discord.gg/shiguredo>

## 制限

- Ayame の **ウェブフック機能は利用できません**
- Ayame Labo は Ayame Web SDK と WebRTC Native Client Momo 以外での利用を想定していません
- TURN のビットレート制限は 1 接続あたり 500 kbps です

## 禁止

- サインアップなしでの法人や個人事業主での利用
- サインアップなしでのアカデミックでの利用
- サインアップなしでの商用目的での利用
- 負荷試験ツールの利用
- Ayame Labo のベンチマーク結果を第三者へ公開すること
- 日本国外からの利用

## 不特定向けのサービスでの利用について

Ayame Labo のシグナリングキーの仕組みは不特定多数向けのサービスでの利用を想定していません。
シグナリングキーは簡単に悪用することが可能なためです。

もし不特定多数向けのサービスに Ayame を利用したい場合は、
Ayame Labo を利用せず、自前で Ayame の運用をすることをお勧めします。

## 法人や商用利用について

Ayame Labo はサインアップし、ルーム認証を利用する事で法人や商用利用を許可しています。

## 利用可能な SDK やクライアント、ライブラリ

### 公式 SDK

[OpenAyame/ayame-web-sdk: Ayame Web SDK](https://github.com/OpenAyame/ayame-web-sdk)

### サードパーティ

動作確認などは取っていません。

- [tarukosu/MixedReality-WebRTC-ayame: MixedReality-WebRTC にて、シグナリングサーバとして Ayame を利用するためのコード](https://github.com/tarukosu/MixedReality-WebRTC-ayame)
- [hakobera/go-ayame: go-ayame is go client library for WebRTC Signaling Server Ayame](https://github.com/hakobera/go-ayame)
- [tarakoKutibiru/UnityRenderStreaming-Ayame-Sample](https://github.com/tarakoKutibiru/UnityRenderStreaming-Ayame-Sample)

## サインアップありでの利用方法

サインアップすると、シグナリングキーを発行してルーム認証を利用でき、STUN サーバーと TURN サーバーも利用できます。

### シグナリングキー設定済みのサンプルを利用する

ダッシュボードページにルーム認証用のルーム ID とシグナリングキーを埋め込んであるサンプルを用意してあります。

- 送信専用
- 受信専用
- 送受信
- 画面共有
- データチャネル

送受信、送信のみ、受信のみは [Ayame Web SDK の DevTools](https://openayame.github.io/ayame-web-sdk/devtools/index.html) を、画面共有とデータチャネルは Ayame Labo のサンプルを利用しています。

### ルーム認証とは

サインアップありで利用する場合は、シグナリングキーを利用してルームに認証をかけられます。

ルーム認証を利用する場合は、ルーム ID の前に GitHub アカウントの Username を指定する必要があります。

`shiguredo` という GitHub Username であれば、その後 @ を挟んでルーム ID を指定してください。

以下は `ayame-labo` というルーム ID に `shiguredo` という GitHub Username を指定した例です。

ルーム認証を適用したルーム ID は `shiguredo@ayame-labo` です。

### Ayame Web SDK でルーム認証を利用する

<https://github.com/OpenAyame/ayame-web-sdk>

Ayame Web SDK を利用する場合は、オプションの `signalingKey` にシグナリングキーを指定してください。

シグナリングキーが `jGTYhHBYhIF0IvzTTvPub0aO8qsmshksqACOCou2GrcOSNTa` の場合は次のようになります。

```javascript
const signalingUrl = "wss://ayame-labo.shiguredo.app/signaling";
const roomId = "shiguredo@ayame-labo";
const options = Ayame.defaultOptions;
options.signalingKey = "jGTYhHBYhIF0IvzTTvPub0aO8qsmshksqACOCou2GrcOSNTa";
const conn = Ayame.connection(signalingUrl, roomId, options, true);
conn.on('disconnect', (e) => console.log(e));
const startConn = async () => {
  const mediaStream = await navigator.mediaDevices.getUserMedia({audio: true, video: true});
  await conn.connect(mediaStream);
  // あとは色々かいていく
};
```

### WebRTC Native Client Momo でルーム認証を利用する

[shiguredo/momo: WebRTC Native Client Momo](https://github.com/shiguredo/momo)

Momo で Ayame Labo を利用できます。

- ルーム ID を `<自分の GitHub Username>@<好きな Room ID>` のように指定してください
  - ここでは GitHub Username を `shiguredo` としています
- 自分のシグナリングキーを `--signaling-key` で指定してください
  - ここではシグナリングキーを `jGTYhHBYhIF0IvzTTvPub0aO8qsmshksqACOCou2GrcOSNTa` としています

#### GitHub Username が shiguredo で、ルーム ID が ayame-labo の場合

```console
./momo --no-audio-device ayame --signaling-url wss://ayame-labo.shiguredo.app/signaling \
    --room-id shiguredo@ayame-labo \
    --signaling-key jGTYhHBYhIF0IvzTTvPub0aO8qsmshksqACOCou2GrcOSNTa
```

Momo の Ayame モードの詳しい使い方は [Ayame モードを利用して Momo を動かしてみる](https://github.com/shiguredo/momo/blob/develop/doc/USE_AYAME.md) を確認してください。

### サインアップなしでの利用方法

> [!CAUTION]
> サインアップなしでの利用はサインアップありでの利用に比べて制限が多いためお勧めしません。

Ayame Labo はサインアップせずに、シグナリングサーバーだけを利用できます。

ただし、その場合はルームの認証を行うことや、STUN/TURN サーバーを利用することができません。

次の URL で利用できます。ルーム ID を利用する場合は、他の人に推測されにくい ID を指定してください。

`wss://ayame-labo.shiguredo.app/signaling`

### サインアップなしでの制限

Ayame Labo にサインアップせずにルーム認証を利用しない場合は次の制限があります。

- ルーム認証の利用不可
- STUN サーバの利用不可
- TURN サーバの利用不可
- 商用目的での利用不可
- サービスでの利用不可
- 法人や個人事業主の利用不可
- アカデミックの利用不可

### サインアップなしで WebRTC Native Client Momo で Ayame Labo を利用する

[shiguredo/momo: WebRTC Native Client Momo](https://github.com/shiguredo/momo)

Momo で Ayame を利用できます。

#### ルーム ID を ayame-labo に指定した場合

```console
./momo --no-audio-device ayame --signaling-url wss://ayame-labo.shiguredo.app/signaling --room-id ayame-labo
```

### Ayame Labo のアカウントを削除する

もし今後、Ayame Labo を利用しないのであればアカウントを削除できます。

ダッシュボードの一番下にアカウントの削除があります。
