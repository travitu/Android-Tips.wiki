>Androi 1.6~  
>lpiLevel 4~  

アプリの持つ内部ストレージに保存される

http://qiita.com/operandoOS/items/8af20ac09a9d6acb075e

`MODE_PRIVATE` : getDefaultSharedPreferencesを使用した場合は常にMODE_PRIVATEで作成される。
getSharedPreferencesの場合は自分でMODEを指定する。


### SharedPreferences.Editor
* commit()　同期処理
* apply()　非同期処理