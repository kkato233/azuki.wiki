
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
