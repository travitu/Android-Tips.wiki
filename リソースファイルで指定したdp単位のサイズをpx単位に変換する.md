### リソースファイルで指定したdp単位のサイズをpx単位に変換する
* dp → px
```Java
int pixelSize = getResources().getDimensionPixelSize(R.dimen.sample_size);

// Usage Example 1
layoutParams.setMargins(0, 0, 0, pixelSize);
// Usage Example 2
new LayoutParams(pixelSize, pixelSize);
```