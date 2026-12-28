# こだま板 for Beat Saber

Beat Saberの曲選択画面からこだま板のスレッドを読み、レスに書かれた譜面キーで曲を取得・選択できるPC向けModです。

## 導入

1. 使用中のBeat Saber版に対応するBSIPA、BeatSaberMarkupLanguage（BSML）、SongCore、BeatSaverSharpを導入します。
2. [Releases](https://github.com/hosinohito/KodamaitaBeatSaber/releases) から対応するZIPをダウンロードし、Beat Saberのフォルダーに展開します。ファイルは Plugins/KodamaitaBeatSaber.dll です。

| Beat Saber | ZIP | BSIPA | BSML | SongCore | BeatSaverSharp |
|---|---|---|---|---|---|
| 1.29.1 | BS1.29.1 | 4.3.6 | 1.6.10 | 3.10.3以降 | 3.4.4以降 |
| 1.47.0 | BS1.47.0 | 4.3.8 | 1.14.4 | 3.17.0 | 3.4.4以降 |

依存Modは [BeatMods](https://beatmods.com/mods) から使用するゲーム版に合わせて導入してください。

## 使い方

- Soloの曲選択画面にあるModsタブから「こだま板」を開きます。
- 「スレ取得」で取得した一覧を表示し、「追加取得」でさらに探せます。題名検索・スレッドID指定も使えます。
- スレッドを開くと新しいレスが上に並びます。青い譜面キーにポイントすると下部にサムネイルと曲情報を表示します。
- 譜面キーをクリックするとBeatSaverから曲を取得し、取得済みになると「プレイ」で通常の曲選択画面に移動して譜面を選択します。
- 「日本語変換」「PC入力」「貼付」「コピー」で検索語を入力できます。日本語変換にはWindowsの日本語IMEを使います。
- 「設定」から接続コード・公開接続先を追加できます。通常は複数の親サーバーと保管ノードを自動的に利用します。

## こだま板

[こだま板の配布ページ](https://github.com/hosinohito/kodamaita/releases)