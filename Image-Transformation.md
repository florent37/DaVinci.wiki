##Specify Transformations
You can specify custom transformations on your Bitmaps

```java
public class ResizeTransformation implements Transformation {
    private int targetWidth;

    public ResizeTransformation(int width) {
        this.targetWidth = width;
    }

    @Override
    public Bitmap transform(Bitmap source) {
        double aspectRatio = (double) source.getHeight() / (double) source.getWidth();
        int targetHeight = (int) (targetWidth * aspectRatio);
        Bitmap result = Bitmap.createScaledBitmap(source, targetWidth, targetHeight, false);
        if (result != source) {
            // Same bitmap is returned if sizes are the same
            source.recycle();
        }
        return result;
    }

    @Override
    public String key() {
        return "ResizeTransformation"+targetWidth;
    }
}
```

Pass an instance of this class to the transform method

```java
DaVinci.with(context).load(url).transform(new ResizeTransformation(300)).into(imageView);
```

##Prodvided Transformations

**Blur**
```java
DaVinci.with(context).load(url).transform(new BlurTransformation()).into(imageView);
```

**Resizing**
```java
DaVinci.with(context).load(url).transform(new ResizeTransformation(maxWidth)).into(imageView);
```