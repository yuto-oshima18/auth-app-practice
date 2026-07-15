# auth-app-practice

## 概要
COACHTECH Laravel基礎 「10-1-6: 認証機能 - ハンズオン演習」にて作成

## 使用技術
- PHP 8.5.8
- Laravel 10.50.2
- Laravel Fortify（認証）
- MySQL 8.4.10
- phpMyAdmin 5.2.3

## 学んだこと
- Laravel Fortifyによるユーザ登録・認証機能の作成方法
- Fortifyによるバックエンド認証ロジックの提供部分の把握
- セッション情報のやり取りのロジック

## 動作確認
- ①sailコマンドによりバックグラウンドで起動(sail up -d)
- ②sailコマンドによるコンテナ状態確認(sail ps)
- ③http://localhost/registerへアクセス
- ④下記要件を満たしていることを確認し、各ページが表示されることも確認
- (tests/Browser/screenshotsへ証跡格納済)
- 　・/registerでユーザー登録ができる
- 　・/loginでログインができる
- 　・ユーザー登録後、ダッシュボードにリダイレクトされる
- 　・未ログインで/dashboardにアクセスするとログインページにリダイレクトされる
- 　・ダッシュボードにユーザー名が表示される
- 　・ログアウト後、ウェルカムページにリダイレクトされる
