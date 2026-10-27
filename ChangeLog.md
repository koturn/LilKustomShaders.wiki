Change Log
==========

## v1.2.3

- LilOptimized.NDMFが非破壊操作になっていなかった問題を修正
- LilHueShiftで時間ソースに依らず，常に経過時間を使用していた問題を修正
- `ltsmulti_o` （MultiシェーダーのOutlineバリエーション）のレンダーキューの誤りを修正 ([lilxyzw/lilToon#435](https://github.com/lilxyzw/lilToon/pull/435 "fix: Correct RenderQueue value for multi outline shader by SafariMonkey · Pull Request #435 · lilxyzw/lilToon"))
- メニューアイテムのバリデーションメソッドで，マテリアルバリアントを検出してもログを出力しないように修正
- package.jsonに下記セクションを追加
    - `dependencies`
    - `author`
    - `vpmDependencies`

## v1.2.2

- LilPolygonBursLilPolygonBurstを追加tを追加
- 経過時間によるアニメーションの時間ソースとして，Fake TimeとVRChatの時刻変数を選択できるように改善
- 言語ファイルに韓国語，中国語（簡体字），中国語（繁体字）を追加
- LilWireFrameがLinuxでコンパイルできなかった問題を修正
- LilWireFrameのファーシェーダーがlilToon 2.0.0以降でコンパイルできなかった問題を修正

## v1.2.1

- プロパティの検索に対応
- インスペクタの言語ファイルを描画の度に行うのではなく，必要時（初回または言語切り替え時など）のみに行うように変更
- URPとHDRPのSubshaderがlilToon本体と同じバリエーションを利用するように修正

## v1.2.0

- lilToon 2.1.2 対応
    - lilToon 2.0.0 の暗号化機能削除に伴う `lil_vert_encryption.hlsl` のインクルードリゾルバファイル生成を除去
- DLL名とアセンブリ名を変更
- typoを修正: LilTextOverray -> LilTextOverlay

## v1.1.4

- LilOptimizedのNDMFプラグインを実装
- LilEmissionWaveで4色までの波の色と乗算カラーをサポート
- LilCrossFadeでアトラステクスチャをサポート
- "Convert material to custom shader" と "Convert material to original shader" メニュー実行時にマテリアルバリアントは対象外とするように修正
- LilVisibilityへの `package.json` の追漏れに対応
- `FakeShadow` 指定時に `lil_override.hlsl` でコンパイルエラーが発生する問題を修正

## v1.1.3

- 各カスタムシェーダーにインクルードリゾルバファイルを再生成するメニューを追加
- 各カスタムシェーダーのインスペクタで "Custom Shader" ではなく，そのカスタムシェーダー名を表示するように変更
- 下記4つの本体側シェーダーとの対応誤り（本体側シェーダーの名称誤り）を修正
    1. `*/[Optional] OutlineOnly/Cutout`
    2. `*/[Optional] OutlineOnly/Transparent`
    3. `*/[Optional] FurOnly/Transparent`
    4. `*/[Optional] FakeShadow`
- LilWireframeで下記3点の問題に対応
    1. ファーシェーダ指定時にコンパイルエラー: X8000 が発生する問題を修正
    2. 本体側の "LightMode = Never" のダミーのパスでコンパイルエラーが発生する問題に対応
    3. LilWireframeにおいて， multi版のシェーダーでコンパイル警告が出ていた問題に対応
- "Refrash shader cache" 実行時にカスタムシェーダーの再インポート後に本体シェーダーを再インポートするように変更
- "Convert material to custom shader" と "Convert material to original shader" メニューのバリデーション処理を高速化
- 各カスタムシェーダーのasmdefファイルで "Auto Referenced" をオフに変更
