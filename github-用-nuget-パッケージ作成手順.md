## github リポジトリの nuget パッケージとして 公開する。

[Personal access tokens](https://github.com/settings/tokens) のページに行って 
パッケージ作成用の API キーを作成する。
作成した時にしか表示されないので メモする。

```
dotnet nuget add source https://nuget.pkg.github.com/kkato233/index.json -n github -u kkato233 -p [パッケージ作成用 APIキー] 
dotnet pack --configuration Release Azuki.Core.csproj -p:PackageVersion=1.0.1
dotnet nuget push "bin/Release/Azuki.Core.1.0.1.nupkg" --source "github"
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

## パッケージを利用する時

.NET Core 3.1 Windows Form を作成する場合

```
dotnet new winforms
dotnet add package Azuki.Core -s https://nuget.pkg.github.com/kkato233/index.json
```
をすると プロジェクトの参照するパッケージに Azuki.Core が追加される。

しかし、それを別のパソコンに持っていくとビルドに失敗する。
`nuget.config`
ファイルを作成して
```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <packageSources>
        <add key="github_kkato233" value="https://nuget.pkg.github.com/kkato233/index.json" />
    </packageSources>
</configuration>
```
の定義を入れておく。

すると次からそのリポジトリからパッケージを取得するようになる。


