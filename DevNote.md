開発上のメモ
============

## リリース手順

### バージョン番号の変更

各 `package.json` と `AssemblyInfo.cs` のバージョン番号箇所を変更する．

- `Assets/koturn/LilCrossFade/Editor/AssemblyInfo.cs`
- `Assets/koturn/LilCrossFade/package.json`
- `Assets/koturn/LilEmissionWave/Editor/AssemblyInfo.cs`
- `Assets/koturn/LilEmissionWave/package.json`
- `Assets/koturn/LilHueShift/Editor/AssemblyInfo.cs`
- `Assets/koturn/LilHueShift/package.json`
- `Assets/koturn/LilOptimized/Editor/AssemblyInfo.cs`
- `Assets/koturn/LilOptimized/package.json`
- `Assets/koturn/LilRefProbe/Editor/AssemblyInfo.cs`
- `Assets/koturn/LilRefProbe/package.json`
- `Assets/koturn/LilTextOverray/Editor/AssemblyInfo.cs`
- `Assets/koturn/LilTextOverray/package.json`
- `Assets/koturn/LilVisibility/Editor/AssemblyInfo.cs`
- `Assets/koturn/LilVisibility/package.json`
- `Assets/koturn/LilWireframe/Editor/AssemblyInfo.cs`
- `Assets/koturn/LilWireframe/package.json`
- `Assets/koturn/Tools/LilKustomShaders/Editor/AssemblyInfo.cs`

下記コマンドで一括変更できる（誤った箇所まで置換されていないか注意）．
※1.2.0から1.2.1に変更する例．

```shell
find . -name 'AssemblyInfo.cs' -o -name 'package.json' | xargs sed -e 's/1\.2\.0/1\.2\.1/g' -i
find . -name -name 'package.json' | xargs sed -e 's/#120/#121/g' -i
```

### unitypackage と VPM用zipファイルの作成

Export用ツールとして `Assets/koturn/Tools/LilKustomShaders/Editor/ExportMenu.cs` を用意している．
このツールのExport定義は `Assets/koturn/Tools/LilKustomShaders/Editor/ExportConfig.json` であり，新しいExport対象が出来た場合は追記すること．
zipファイル末尾に付与するバージョン番号は `Assets/koturn/Tools/LilKustomShaders/Editor/AssemblyInfo.cs` から取得している．
このツールを使用するには，Projectタブで右クリックして出てくるメニューから

koturn > Tool > LilKustomShader > Export Package

と辿って押下する．

## templateブランチのzipファイル化

`*.meta` ファイルは除外してzipファイルにする．
ついでにディレクトリエントリも除外しておく．

```
$ zip -9 -D -x '*.meta' -r /tmp/TemplateAll.zip TemplateAll/
```

## その他

Include Resolverで生成されるファイルはなるべくNTFSでMFTに格納されるような小さいファイルサイズにしておきたい（512 Bytes ?）．
