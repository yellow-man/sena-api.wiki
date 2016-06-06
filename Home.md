# Sena-api WebAPI仕様
Sena-apiは、Senaアプリケーションのデータを読み書きするプログラムアクセスを提供します。<br>
また、Sena-apiのレスポンスはすべてjsonで利用いただけます。



## 概要
以下は、Sena-apiを利用する上での概要を記載しています。

* [ユーザー認証](#auth)
* [レスポンス](#response)
    * [正常レスポンス](#response_success)
    * [異常レスポンス](#response_error)
* [機能 エンドポイント概要](#function)
    * [users](#users)
    * [account_stocks](#account_stocks)



### <a name="auth" />ユーザー認証



### <a name="response" />レスポンス
WebAPIリクエストに対するレスポンスの説明です。



#### <a name="response_success" />正常レスポンス
リクエストに対する処理が正常に完了した場合、返却値に`result=0`を含むjsonが返却されます。<br>
また、リクエストするWebAPIエンドポイントにより付随する情報が返却されることがあります。返却値の詳細については各WebAPIエンドポイント仕様をご確認ください。
<p>レスポンスサンプル：
```json
{
  "result": 0
}
```



#### <a name="response_error" />異常レスポンス
リクエストに対する異常レスポンスが返却されるパターンは、大きく2種類あります。
<p>
1. 不正な利用により各WebAPIのパラメータ仕様から外れた値を指定しリクエストした場合
1. プログラムの不具合等により、正常な値を返却できない場合

1の場合、バリデーションエラーという扱いになり、返却値`result`の値に0以外の値を含むjsonを返却します。<br>
また、バリデーションエラーとなった理由を返却値`errors`の値に指定し返却します。
<p>レスポンスサンプル：
```json
{
  "result": 1,
  "errors": {
    "date": [
      "取得日時（date）が不正です。"
    ],
    "stocksJson": [
      "銘柄情報（stocksJson）が不正です。"
    ]
  }
}
```

2の場合、システムエラーという扱いになり、返却値`result`の値に900番台の値を含むjsonを返却します。
<p>レスポンスサンプル：
```json
{
  "result": 999
}
```



### <a name="function" />機能 エンドポイント概要



#### <a name="users" />users



#### <a name="account_stocks" />account_stocks
