# Icon Setup for Android

If you're looking for edit the app resources, go to [this path](https://github.com/unrealsunnydev/ASTHE/blob/main/_project/templates/android/template/app/src/main/res/)

## VectorDrawable (Adaptive)

### Prepare your icon

You will need:
  - An **adaptive icon XML manifest file**, the file name should match the entry on [this line in the project](https://github.com/unrealsunnydev/ASTHE/blob/main/project.hxp#L210), by default, it should be named as `ic_launcher.xml`
  - **Optimized SVGs (at least `108x108`px)** converted into a **Android Vector Drawable**.
    - The icon background and foreground can be named **as anything what you wants**, but we'll call it `ic_launcher_background` and `ic_launcher_foreground` respectively
    - *(Optional)* Do the same for the **Monochrome icon** (Android 13+ themed icons)! We will call it `ic_launcher_monochrome`.

### Making it work

First, navigate to the [Android template folder](https://github.com/unrealsunnydev/ASTHE/blob/main/_project/templates/android/template/app/src/main/res) in the project

1. Move your `ic_launcher_background`, `ic_launcher_foreground` (and `ic_launcher_monochrome`) into the `drawable` folder, create the folder if it doesn't exists.
2. Inside `mipmap-anydpi-v26`, paste your adaptive metadata file (`ic_launcher.xml`)
3. There you go! It's done!


The metadata should be similar as this syntax:
```xml
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
  <background android:drawable="@drawable/ic_launcher_background" />
  <foreground android:drawable="@drawable/ic_launcher_foreground" />

  <!-- Optional: Monochrome icon for Android 13+ -->
  <monochrome android:drawable="@drawable/ic_launcher_monochrome" />
</adaptive-icons>
```

> [!TIP]
> Learn more about [Adaptive Icons here](https://developer.android.com/develop/ui/compose/system/icon_design_adaptive).

## For `mipmaps`

### Adaptive icons (Android 8.0+)

 - Your icon canvas must be at least `108x108` px;
 - The core visible artwork must be placed within the inner `72x72` px safe zone (leaving an 18px margin on all sides). Otherwise, your icon will be cropped by the Android Launcher mask. (Tip: Use an icon mask overlay to help align your artwork).

### Legacy Raster Icons (Android 7.0-)
Place your .png icons in their respective folders:

|Directory              |Size   |
|:----------------------|------:|
|mipmap-ldpi (UNUSED) |36x36  |
|mipmap-mdpi          |48x48  |
|mipmap-hdpi          |72x72  |
|mipmap-xhdpi         |96x96  |
|mipmap-xxhdpi        |144x144|
|mipmap-xxxhdpi       |192x192|
|drawable-xhdpi (OUYA Banner) |732x412|