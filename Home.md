# Ubuntuで定期自動ログインする改

旧版は[こちら](https://github.com/korosuke613/miyadai-sso-auto-login/wiki/Ubuntuで定期自動ログインする)

- 実行時間を表示するため、動いているかどうかの確認ができます
- スリープ時間を短時間にすることで、少しでも早い起動が実現できます

```sh
while true; do ./croning.sh > /dev/null; date; sleep 10; done
```