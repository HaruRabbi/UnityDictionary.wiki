## Unity Remote でできること
AndroidまたはiOSデバイスでのシミュレーションとデバイスからの各種入力のテストがビルドなしでできる。あくまでもPCで実行してデバイスと送受信しているだけなので、フレームレートや画質は落ちる。開発初期段階のテストに使用し、最終的には実機で確認する必要がある。

### デバイスから取得できる情報
* タッチとスタイラスの入力
* 加速度センサー
* ジャイロ
* カメラストリーム
* コンパス
* GPS
* ジョイスティックの名前と入力

## Unity Remote のインストール
AndroidまたはiOSデバイスにUnity Remoteをインストールする。Unity Remoteは各デバイスのストアからダウンロードできる。
* [Android](https://play.google.com/store/apps/details?id=com.unity3d.genericremote)
* [iOS](https://itunes.apple.com/us/app/unity-remote-4/id871767552)

## Unity Remote の実行手順
1. PCにデバイスのドライバーをインストールする
1. PCとデバイスを接続する
1. Build Settingsでシーンを登録する
1. Project Settingsでデバイスを選択する
1. デバイスでUnity Remoteを起動する
1. UnityエディターのPlayボタン![Playボタン](img/UnityToolbarPlay.png)を押す

## うまくいかない時のチェックポイント
### Windows編
* 実機（Android/iOS）で Unity Remote を起動している
  * UnityエディターのPlayボタンを押す前に起動しておく
* Windowsがデバイスを認識しているか
  * iOSはiTunseをインストールすると、同時にドライバーがインストールされる
* Unityエディターでリモートデバイスの設定がしてあるか
  * Editor Settings（[Edit]>[Project Settings]>[Editor]）を開き、Deviceが正しく設定
* 実行するシーンが「Scene In Build」に含まれているか
  * Build Settings（[File]>[Build Settings]）の[Scene In Build]にシーン登録されているか確認する