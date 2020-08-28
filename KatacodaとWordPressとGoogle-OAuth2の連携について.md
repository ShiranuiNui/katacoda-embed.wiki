Katacodaでユーザーによって違う環境等を実行したいというニーズがあった為、
プロトタイプとしてWordPressを用いて、Googleのユーザー情報をKatacodaに渡すコードを書いた。
調査した事柄を順に記述していく。

## KatacodaをWordPressに埋め込む
以下のようなHTMLを記述する事で、Katacodaを任意のサイトに埋め込む(Embed)する事が出来る
```
<script src="//katacoda.com/embed.js"></script>
<div data-katacoda-id="<ユーザー名>/<シナリオ名>" id="katacoda-scenario-1"></div>
```

上記のサンプルではシナリオを指定しているが、検証時等、シナリオが無い場合にも対応している。

この例では、ターミナルにてKatacoda公式のbashイメージを取得して実行している。
```
<script src="//katacoda.com/embed.js"></script>
<div id="katacoda-scenario-1" data-katacoda-env="bash"></div>
```

（公式ドキュメント：https://www.katacoda.community/embed.html)

## 埋め込んだKatacodaに任意のデータを渡す
`data-katacoda-command` 属性(Attribute)を用いる事で、ターミナルが起動された際に実行するコマンドを指定する事が出来る。  
これを用いる事で、任意のデータをKatacodaのターミナルに渡す事が出来る。

例として、環境変数に値を設定する際はこのように記述する。
```
<script src="//katacoda.com/embed.js"></script>
<div 
    id="katacoda-scenario-1" data-katacoda-env="bash" 
    data-katacoda-command="WP_USER_EMAIL=foo@example.com">
</div>
```

`data-katacoda-command` 属性に動的にコマンドを渡す事で、ユーザー毎に違う環境を作る事も可能であると考えている。

（公式ドキュメント：https://www.katacoda.community/embed-customizations.html)

## WordPressのユーザー情報をKatacodaに渡す

WordPressのユーザー情報は、WordPressに用意されている`wp_get_current_user()` 関数を用いる事で可能である。

今回はWordPressのショートコード機能を用いてユーザー情報(メールアドレス)を取得し、KatacodaのHTMLを生成する関数を書いた。  
このコードは用いているテーマの`functions.php` に追記する事で動作する。
```
function katacodaFunc() {
	$current_user = wp_get_current_user();
	return '<script src="//katacoda.com/embed.js"></script>
	<div
	id="katacoda-scenario-1"
	data-katacoda-env="bash"
	data-katacoda-command="WP_USER_EMAIL='.$current_user->user_email.'"
	style="height: 600px;"
  ></div>';
}
add_shortcode('katacoda', 'katacodaFunc');
```

記事の編集画面で`[katacoda]`と記述する事で表示する事が出来る。

(ショートコードについてのドキュメント:https://wpdocs.osdn.jp/%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%B3%E3%83%BC%E3%83%89_API)

## WordPressの外部のOAuth2等からユーザー認証を行うプラグイン
WordPressにはいくつかの外部サイトを用いたユーザー認証用のプラグインがあるが、今回は[Nextend Social Login and Register](https://ja.wordpress.org/plugins/nextend-facebook-connect/)を用いた。

このプラグインを用いて、Googleのアカウントでログイン出来るように設定した。  
設定方法等は[プラグインのドキュメントの通り](https://nextendweb.com/nextend-social-login-docs/provider-google/)であるので割愛。

## ユーザー認証を行い、ユーザー情報をKatacodaに渡す。

このプラグインでは、記事に`[nextend_social_login]`と記述する事で、よく見かける外部サイトのログインボタンを表示させる事が出来る。  
（尚、ログインしている際は非表示になる仕様）

![Continue with Google button](https://github.com/ShiranuiNui/katacoda-embed/wiki/images/image1.png)

ボタンを押下しログインする事で、PHP側で`wp_get_current_user()` 関数を用いてユーザー情報を取得し、HTMLに動的にメールアドレスが差し込まれ、  
Katacodaのターミナルが起動した際に環境変数に設定される事が確認出来た。

![Continue with Google button](https://github.com/ShiranuiNui/katacoda-embed/wiki/images/image2.png)