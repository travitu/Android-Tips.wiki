## Summary
クラスのインスタンスの書き込みや復元が可能なインターフェース。  
独自クラスのメンバごと一時的に状態を保存したい場合などに使える。

https://developer.android.com/reference/android/os/Parcelable.html

## Example
### UserDataParcelable.java
```Java
package com.example.parcelablesample;

import android.os.Parcel;
import android.os.Parcelable;

public class UserDataParcelable implements Parcelable {

    private String mName;
    private int mAge;

    protected UserDataParcelable(Parcel in) {
        mName = in.readString();
        mAge = in.readInt();
    }

    public UserDataParcelable(String name, int age) {
        mName = name;
        mAge = age;
    }

    @Override
    public void writeToParcel(Parcel dest, int flags) {
        dest.writeString(mName);
        dest.writeInt(mAge);
    }

    @Override
    public int describeContents() {
        return 0;
    }

    public static final Creator<UserDataParcelable> CREATOR = new Creator<UserDataParcelable>() {
        @Override
        public UserDataParcelable createFromParcel(Parcel in) {
            return new UserDataParcelable(in);  // ここでParcelを引数とするUserDataParcelableのコンストラクタを呼び出している。
        }

        @Override
        public UserDataParcelable[] newArray(int size) {
            return new UserDataParcelable[size];
        }
    };
}

```

### MainActivity.java

```Java
package com.example.parcelablesample;

import android.os.Bundle;
import android.os.PersistableBundle;
import android.support.v7.app.AppCompatActivity;
import android.view.View;

public class MainActivity extends AppCompatActivity {

    private UserDataParcelable mUserDataParcelable;
    private final static String PARCELABLE_KEY = "userData";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        mUserDataParcelable = new UserDataParcelable("Hamkichi", 5);

        findViewById(R.id.button).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                finish();
            }
        });
    }

    @Override
    public void onSaveInstanceState(Bundle outState, PersistableBundle outPersistentState) {
        super.onSaveInstanceState(outState, outPersistentState);
        // 状態を保存する
        outState.putParcelable(PARCELABLE_KEY, mUserDataParcelable);
    }

    @Override
    protected void onRestoreInstanceState(Bundle savedInstanceState) {
        super.onRestoreInstanceState(savedInstanceState);
        // 保存した状態を復元する
        mUserDataParcelable = savedInstanceState.getParcelable(PARCELABLE_KEY);
    }
}
```

#### 参考
* http://y-anz-m.blogspot.jp/2010/03/androidparcelable.html
* http://techbooster.jpn.org/andriod/application/7131/
* http://d.hatena.ne.jp/sei10sa10/20110807/1312728208
* http://tech-blog.fancs.com/entry/%3Fp%3D4459
