## 実装済みのプレハブ
* `Prefabs/VTSWP`: WebPanelの出力をRender Textureに伝えるためのオブジェクト
    * 必ずワールド中に1つ存在する必要あり
* `Prefabs/VTSAnalogClock`: アナログ時計
    * `Materials/VTSAnalogClock`のテクスチャ (正方形) を変更することで文字盤・時針・分針・秒針をカスタマイズ可能
        * 針のテクスチャは12時方向を向いた透過画像、テクスチャに内接するような円の外側は描画されない
* `Prefabs/VTSDigitalClock`: デジタル時計
    * `Materials/VTSDigitalClock`のテクスチャを変更することで文字をカスタマイズ可能
        * 横2:縦1の比率で上段左から0,1,…,7、下段左から8,9,コロン(消灯),コロン(点灯)
* `Prefabs/VTSMoon`: 満ち欠けする月
    * `Materials/VTSMoon`のテクスチャを変更することでカスタマイズ可能
        * 横8:縦1の比率で上段左から新月…上弦…満月 (計8枚)、下段左から満月…下弦…新月 (計8枚)
* `Materials/VTSSkybox`: 実時間が反映された空模様
    * テクスチャを変更することでカスタマイズ可能
        * Noon: 昼
        * Night: 夜
        * Sunset: 夕焼け・朝焼け