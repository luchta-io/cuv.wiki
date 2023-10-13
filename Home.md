## ブランチ戦略

* Github Flowを採用しています
  * `main`ブランチのみを維持し、開発は`issue`ブランチで行ない、`main`へのマージはPRによって行います
  * リリースタイミングでブランチにタグを打ちます
  * 特定バージョンに対するhotfixが必要な場合は、該当のタグからブランチし、hotfixバージョンをリリースします

## リリース

* このライブラリはnpmjsへリリースしています
* リリースは任意のタイミングで、手動で行います

### リリース作業の前提

* npmjs( https://www.npmjs.com/ )のアカウントがあること
* そのアカウントが `@luchta-io` organization（ https://www.npmjs.com/org/luchta-io ）にメンバとして登録されていること
* ローカルで`npm login`を実行し、npmjsアカウントにログインしていること

### プレリリースバージョン

本リリース前にalphaバージョンを作成し、プレリリース版をリリースします。
バージョンを上げるには、状況に応じて以下のコマンドを使い分けます。
（このコマンドを実行するとpackage.jsonのversionが書き換わり、gitにcommitされ、更にtagが打たれます）

* メジャーバージョンのプレリリース
  * `npm version premajor --preid alpha` コマンドでalphaバージョンにします（ex. 1.0.2 -> 2.0.0-alpha.0）
* マイナーバージョンのプレリリース
  * `npm version preminor --preid alpha` コマンドでalphaバージョンにします（ex. 1.0.2 -> 1.1.0-alpha.0）
* alphaバージョンを上げる
  * `npm version prerelease` コマンドでalphaバージョンを上げます（ex. 1.1.0-alpha.0 -> 1.1.0-alpha.1）

### リリースバージョン

alphaバージョンで検証し、安定したと判断できたら、正式版をリリースします。
alphaを取るには、状況に応じて以下のコマンドを使い分けます。

* メジャーバージョンの正式リリース
  * `npm version major` コマンドで正式バージョンにします（ex. 2.0.0-alpha.1 -> 2.0.0）
* マイナーバージョンの正式リリース
  * `npm version minor` コマンドで正式バージョンにします（ex. 1.1.0-alpha.0 -> 1.1.0）
* パッチバージョンのリリース
  * `npm version patch` コマンドでpatchバージョンを上げます（ex. 1.0.2 -> 1.0.3）

### npmjsへのリリース

1. バージョンを上げるためのブランチを作成します（ex. `git switch -C release/v1.1.0-alpha.0` ）
2. 1で作ったブランチでバージョンを上げます（ex. `npm version preminor --preid alpha`）
3. `npm run build` してリリースするライブラリをビルドします
4. `npm publish` でリリースします
5. mainブランチに対してPRを出し、mainブランチにマージします

### githubのリリースを作成する

npmjsへリリースし、mainブランチにマージしたら、リリースしたバージョンのtagをgithubのリリースにします

https://github.com/luchta-io/cuv/releases

## Tips

ローカルのNode.jsプロジェクトは `npm install {対象のプロジェクトへのファイルパス}` のコマンドでinstallできます

ex.
```
npm install ~/Workspace/github.com/luchta-io/jupiter
```

アンインストールする場合はライブラリ名を指定してuninstallします（npmjsからinstallしたものをuninstallするやり方と同じです）

```
npm uninstall @luchta-io/cuv
```

## Change log

* v1.2.0-alpha-8以前のnpmライブラリは https://www.npmjs.com/package/@actier-luchta/cuv にあります