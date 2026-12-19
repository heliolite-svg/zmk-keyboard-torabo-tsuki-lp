
[torabo-tsuki LP](https://github.com/sekigon-gonnoc/torabo-tsuki-lp)用のZMKファームウェア

* _centralがついているuf2をトラックボールがついている方に、_peripheralを反対側に書き込んでください
* キーマップはkeymap-editorおよびzmk-studioで編集できます
    * keymap-editorは`#if`などのプリプロセッサ条件分岐を解釈できないため、`config/keymap.keymap`には書かないでください。スニペットに依存する設定(hires-dialの`sensor-bindings`など)は`boards/shields/torabo_tsuki_lp/torabo_tsuki_lp.keymap`に記述しています
    * キー位置は全ビルド共通で、0-65がキーマトリクス、66-70が4方向スイッチ(上・下・左・右・押し込み)、71がダイヤルの押し込みです。搭載していないハードウェアの位置は押されることはありません
