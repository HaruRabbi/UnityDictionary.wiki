## Unity Remote のインストール
* [Android](https://play.google.com/store/apps/details?id=com.unity3d.genericremote)
* [iOS](https://itunes.apple.com/us/app/unity-remote-4/id871767552)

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