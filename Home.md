## 概要
vrchat-time-shadersはVRChatに時間に関係するちょっとしたオブジェクトを追加するパッケージです。

## 使用方法
1. `unity-packages/vrchat-time-shaders.unitypackage`をプロジェクトにインポートします。
    * 事前に`VRCSDK`フォルダがAssets直下にあることを確認してください。
2. `vrchat-time-shaders/Prefabs/VTSWebPanel`プレハブをワールドに追加します。
    * プレハブはプレイヤーに見えない・かつ遠すぎない箇所 (床の下や天井の上など) に配置してください。
    * プレハブ内のカメラとWebPanelの間に何か遮蔽物が入るとシェーダの動作が乱れるため、他のオブジェクトがめり込んでくるほうな場所は避けてください。
3. 後述のお好きなプレハブをワールドに追加します。

## 実装済みプレハブ
[リンク](Prefabs)

## API
[リンク](API)

## その他の機能
* GETパラメータ`timezone`を変更することで日本以外のタイムゾーンを指定できます (配布パッケージ中のデフォルト値は+9)　。
* GETパラメータ`demo`を1にすることでデモ動作が有効になります (現在時刻に関係なく高速に時間が経過するようになります) 。
* ~`Shaders/VTSGenericShader`でシェーダから取得できる全情報のサンプルを確認できます。~
* ~`Shaders/Examples`以下で`VTSGenericShader`の改造例を確認できます。~
    * ~`Shaders/Examples/VTSNoonNight`: 昼と夜でテクスチャを切り替えるシェーダ~
    * ~`Shaders/Examples/VTSFullMoonOnly`: 満月の夜のみ見えるようになるシェーダ~