

# ログインが表示されず
Localで開発をしていたためにログイン機能がうまく表示しませんでした。

そこでこれを使いました。

ルートを確認
```
$ php artisan route:list 
```
ルートをクリア
```
$  php artisan route:clear
```
viewをクリア
```
$ php artisan view:clear 
```
viewをキャッシュ
```
$ php artisan view:cache 
```
キャッシュをすることで解決できました。
ちゃんと実装したのにうまく反映されないならキャッシュをやって見るといいと思います。

# 注意
Jetstreamをい入れすぎるとまずいことになりました。
他にもlivewireなどログイン機能のツールを入れすぎないようにしましょう。汗


# ログインで知っておくべき機能

Leavel のログインについては下記サイトに書かれ
ている内容を理解する必要があります。


全体的

https://reffect.co.jp/laravel/laravel-authentification-by-code-base

登録

https://kumatetsublog.com/shoot/blog/laravel-library-auth-register

トレイト

https://laraweb.net/practice/2577/



# 参考資料

https://reffect.co.jp/laravel/laravel9-laravel-ui


https://qiita.com/Ping/items/10ada8d069e13d729701






