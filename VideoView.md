## Usage

```Java
import android.media.MediaPlayer;
import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.widget.VideoView;

public class MainActivity extends AppCompatActivity {

    private VideoView mVideoView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        mVideoView = (VideoView)findViewById(R.id.videoView);
        mVideoView.setVideoPath("data/data/" + this.getPackageName() + "/sample.mp4");
        mVideoView.start();

        mVideoView.setOnCompletionListener(new MediaPlayer.OnCompletionListener() {
            @Override
            public void onCompletion(MediaPlayer mediaPlayer) {
                // メディア再生完了
                System.out.println("onCompletion");
            }
        });

        mVideoView.setOnErrorListener(new MediaPlayer.OnErrorListener() {
            @Override
            public boolean onError(MediaPlayer mediaPlayer, int what, int extra) {
                switch (what) {
                    case MediaPlayer.MEDIA_ERROR_UNKNOWN:
                        // 不明なエラーが発生
                        System.out.println("error_unknown");
                        return true;
                    case MediaPlayer.MEDIA_ERROR_SERVER_DIED:
                        // メディアサーバーが終了
                        System.out.println("error_unknown");
                        return true;
                    case MediaPlayer.MEDIA_ERROR_NOT_VALID_FOR_PROGRESSIVE_PLAYBACK:
                        // メディアデータが異常
                        System.out.println("error_not_valid_for_progressive_playback");
                        return true;
                }

                // falseを返すと再生完了が通知される
                return false;
            }
        });
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        // Activityが破棄される時にはViewoViewを破棄しておく必要がある
        mVideoView.stopPlayback();
    }
}
```