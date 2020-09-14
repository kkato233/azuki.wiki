## github リポジトリの nuget パッケージとして 公開する手順

### nuget の source "github" の登録

[Personal access tokens](https://github.com/settings/tokens) のページに行って 
パッケージ作成用の API キーを作成する。
作成した時にしか表示されないので メモする。

```
dotnet nuget add source https://nuget.pkg.github.com/kkato233/index.json -n github -u kkato233 -p [パッケージ作成用 APIキー] 
```
これで nuget の `--source "github"` を指定すると `https://nuget.pkg.github.com/kkato233/index.json` と `[パッケージ作成用 APIキー]` キーが自動的に利用されるようになる。

最初に1回だけ登録すればよい。

環境が変わったら その環境で同様に登録する。


### dotnet nuget で パッケージを作成する場合
```
dotnet pack --configuration Release Azuki.Core.csproj -p:PackageVersion=1.0.1
```

### .nuspec ファイルを使って パッケージを作成する場合 

※ .NET Core と .NET Framework 同時にパッケージする設定はこちら。

`Azuki.nuspec` ファイルの バージョン情報と commit 情報を書き換えて
```
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://schemas.microsoft.com/packaging/2013/05/nuspec.xsd">
  <metadata>
    <id>Azuki</id>
    <version>1.7.10.2</version>
    ・・・
    <repository type="git" url="https://github.com/kkato233/azuki.git" branch="main" commit="00534453acafb7fabf8663d0a2662f6f607d1df9" />
```
編集後に
```
build_nuget.bat
```
を実行する。

### 作成した パッケージファイルを github に登録する。

```
dotnet nuget push Azuki.[バージョン番号].nupkg --source "github"
```
エラーっぽいメッセージが出るが 
``` 
Azuki.Core.1.0.1.nupkg を 'https://nuget.pkg.github.com/kkato233' にプッシュしています...
  PUT https://nuget.pkg.github.com/kkato233/
  OK https://nuget.pkg.github.com/kkato233/ 1825 ミリ秒
パッケージがプッシュされました。
```
のようなメッセージが出れば正常に Push できている。
[パッケージ一覧](https://github.com/kkato233/azuki/packages)
に パッケージが登録されている。


