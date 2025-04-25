## 1. SSH鍵の再作成

```sh
ssh-keygen -t rsa -b 4096 -f ~/Desktop/ssh_key -C '<project_name>@github-actions'
```
上記実行により下記ファイルを作成。
- `~/Desktop/ssh_key` （シークレット・キー）
- `~/Desktop/ssh_key.pub` （パブリック・キー）

## 2. deploy先サーバーの設定

deploy先サーバーへ接続し、 `~/.ssh/authorized_keys`（ない場合は作成してパーミッションを600に） に、1で作った`~/Desktop/ssh_key.pub`をコピペして追加（ファイル末尾に空行があることを確認）

## 3. Secretsの登録

Githubのリポジトリ > Settings > Secrets

[事例](https://github.com/karappo/naname.school/settings/secrets)

1.  `SSH_KEY`を作成し、1で作った`~/Desktop/ssh_key`をコピペ（最後の空行を誤って削除しないように注意）
2.  `KNOWN_HOSTS`を作成し、下記をコピペ（SSH接続の際に接続先の信頼性を確認のため）
    1. ローカルマシンでdeploy先サーバーにssh
    2. ローカルマシンの `~/.ssh/known_hosts` に追記されたdeploy先サーバーの行（サーバーの公開鍵が登録されている）をコピー　（例↓）
      ```
      [ssh-xxx.heteml.net]:XXXX,[XXX.XXX.XXX.XXX]:XXXX ssh-rsa AAAAB...........Q==
      
      ```
      （最後の空行を忘れないように注意）

## 4. deploy.yml の作成

`<project>/.github/workflows/deploy.yml`を作成し、内容は下記などを参考に記述。

- [移行済みの事例](https://github.com/search?q=user%3Akarappo+path%3A%2F.github%2Fworkflows+filename%3Adeploy&type=Code) Toolによってdeploy方法変わってくるので注意。
- [オフィシャル・ドキュメント](https://help.github.com/ja/actions/automating-your-workflow-with-github-actions/about-github-actions)

## 5. Githubにpushして動作確認

リポジトリ > Actions タブ