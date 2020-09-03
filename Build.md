## ビルド手順

### インストール
HELP ファイル作成のため
https://github.com/EWSoftware/SHFB/releases
より `Sandcastle Help File Builder and Tools` をインストールします。

[Visual Studio 2019](https://visualstudio.microsoft.com/ja/downloads/)

### ビルド手順

Visual Studio 2019 の 開発コマンドプロンプトを開いて

```
msbuild Azuki.vs2010.sln -t:Rebuild -p:Configuration=Release
msbuild doc\Document.shfbproj
makedist [バージョン番号]
```

とすると `package` フォルダに

```
Azuki-[バージョン番号]-api-chm.zip
Azuki-[バージョン番号]-api-web.zip
Azuki-[バージョン番号]-bin.zip

```
ファイルが作成されます。
