### 「CakePHPで学ぶ継続的インテグレーション」正誤表

#### P-319〜320 Users プラグインのインストール

Usersプラグインのバージョンアップで互換性の無い修正が入ったため、2.1.0を指定する様修正する必要があります。

誤

	composer require 'cakedc/users:2.*'

正

	composer require 'cakedc/users:2.1.0'
