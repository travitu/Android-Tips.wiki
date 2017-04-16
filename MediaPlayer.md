```Java
    @Override
    protected void onDestroy() {
        super.onDestroy();
        // Activityが破棄される時にはMediaPlayerクラスを解放しておく必要があります。
        mMediaPlayer.stop();
        mMediaPlayer.release();
    }
```