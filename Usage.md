##Permission
Don't forget to add WRITE_EXTERNAL_STORAGE in your Wear AndroidManifest.xml
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```

##Simple usage
And use it wherever you want
```java
DaVinci.with(context).load("/image/0").into(imageView);
DaVinci.with(context).load("http://i.imgur.com/o3ELrbX.jpg").into(imageView);
```

##Sources
You can use DaVinci with
-Url : http://i.imgur.com/o3ELrbX.jpg
-Path : /image/0

The default asset name will be "image".

##Into an imageview
```java
DaVinci.with(context).load("/image/0").into(imageView);
```

##Into a FragmentGridPagerAdapter
```java
@Override
public Drawable getBackgroundForRow(final int row) {
    return DaVinci.with(context).load("/image/" + row).into(this, row);
}
```

##Into a CallBack
```java
DaVinci.with(context).load("http://i.imgur.com/o3ELrbX.jpg").into(new DaVinci.Callback() {
            @Override
            public void onBitmapLoaded(String path, Bitmap bitmap) {

            }
});
```

##Asset name
By default, the asset name used for the bitmap is "image", you can modify this 
```java
DaVinci.with(context).load("/image/0").setImageAssetName("myImage").into(imageView);
```