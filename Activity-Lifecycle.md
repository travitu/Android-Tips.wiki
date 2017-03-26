https://developer.android.com/guide/components/activities/activity-lifecycle.html

```
onCreate
↓
onStart
↓
onResume
↓
[Activity Running]
↓
onPoase
↓
onStop
↓
onDestroy
```

#### onCreate
onCreateは必ず実装する。
onCreateの間に作成したバックグラウンドスレッド、または正常に閉じないとメモリリークを起こす可能性のある長時間使用するリソースが含まれている場合は、onDestoryの間にそれらを破棄する必要がある。例外は、onCreate内からfinishを呼び出してアクティビティを破棄する場合、システムは他のライフサイクルのメソッドを呼ぶことなく、すぐにonDestroyを呼び出す。

#### onPuase
Android7.0以降はonPauseが呼ばれた場合でもマルチウィンドウモードで実行される可能性がある。
onPuase内では、DBへの書き込みなどCPUに高負荷のかかる処理は避ける。次のアクティビティへの表示遷移が遅れる可能性がある。代わりにonStopメソッドで高負荷処理を行う。

#### onResume
アクティビティが一時停止されるとActivityインスタンスはメモリに常駐し、アクティビティが再開された時に再び呼び出される。
一時停止状態からアクティビティを再開した場合、システムはonResumeを呼び出す。
新規作成された場合も含め、アクティビティがフォアグラウンドに表示されるたびにonResumeが呼び出されるので、onResume内で解放したコンポーネントの初期化やアクティビティが再開状態になるたびに発生するその他初期化を行う。

#### onStop
onStopが呼ばれてアクティビティが停止すると、システムはonDestroyを呼び出すことなく、アプリのプロセスを強制終了する場合があるため、onStopでメモリリークを起こす可能性があるリソースを解放しておくことが重要。

#### onRestart
アクティビティが停止状態からフォアグラウンドに復帰したときだけonStartの後に呼ばれる。

#### onStart
アクティビティが表示される（再起動または新規作成）たびに呼ばれる。

#### onRestoreInstanceState
onCreate内で状態を復元する代わりに、onStartの後に呼び出されるこのメソッドを実装すると、復元対象の保存済みの状態がある場合のみ呼び出されるため、Bundleのnullチェックは不要。

#### onSaveInstanceState
onCreate（Bundle）またはonRestoreInstanceState（Bundle）で状態を復元できるように、アクティビティからインスタンス単位の状態を取得するために呼び出されます（このメソッドによって設定されたBundleは両方に渡されます）。

このメソッドはアクティビティが強制終了される前に呼び出され、将来何時かに戻ると状態を復元できるようになります。たとえば、アクティビティBがアクティビティAの前で起動され、アクティビティAがリソースを再利用するために殺された場合、アクティビティAはこのメソッドを介してそのユーザインターフェイスの現在の状態を保存し、アクティビティAに対して、onCreate（Bundle）またはonRestoreInstanceState（Bundle）を使用してユーザーインターフェイスの状態を復元できます。

#### 共通
これらのメソッドで操作する前にスーパークラスの実装を呼び出す必要がある。