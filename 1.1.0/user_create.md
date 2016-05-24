# [POST] /user/create
Sena-apiを利用するためのユーザーを作成します。<br>
レスポンスにアクセストークン `accessToken` を発行します。他のAPI利用時にアクセストークンを使用し、データ抽出、登録、更新を行います。


## リクエストURL
```
https://sena-api.yellow-man.yokohama/1.0.0/user/create.json
```



### リクエストパラメータ
|パラメータ                  |論理名       |型 (文字数) |説明  |
| :---                       | :---        | :---:      | :--- |
|**accountId**<br>*required* |アカウントID |String(20)  |アカウントIDを指定してください。<br>アルファベット大文字、小文字、数字、記号（_-.）が利用可能です。|
|**password**<br>*required*  |パスワード   |String(20)  |パスワードを指定してください。<br>アルファベット大文字、小文字、数字、記号（_-.）が利用可能です。<br>**注意：他のサイトで利用しているアカウントID、パスワードの組み合わせはご遠慮ください。**|
|**nickname**<br>*required*  |ニックネーム |String(20)  |ニックネームを指定してください。<br>全角半角日本語、アルファベット大文字、小文字、数字、記号（_-.）が利用可能です。|



### リクエストサンプル
```
[POST]

https://localhost/1.0.0/user/create.json?accountId=taro&password=hogehoge&nickname=太郎
```



### レスポンスサンプル（正常）
```json
{
  "result": 0,
  "accessToken": "DSppLO5fTAwieE5njSnN5hh2QqcGAVC4FnryyoSYzyUzinxxXpmNdtkVOnojHFo8q09TECo4zCRWWOsR0ERyirYonADkvNad73gYJP7z8F19jshvW7xF6IvO9pMTEKoF"
}
```
