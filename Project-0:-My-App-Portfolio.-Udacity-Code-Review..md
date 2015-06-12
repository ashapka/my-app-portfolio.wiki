### app/src/main/res/layout/activity_main.xml

1. 
```xml
    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/spotify_streamer"
        android:id="@+id/button"
```
> Identifiers similar to this one are not very descriptive. In the future please try to add identifier which would better describe the purpose of your views.

***

2.
```xml
        android:layout_alignWithParentIfMissing="false"
        android:background="#F08C35"
```
> Similar to how it is a good practice to keep your labels and prompts inside of the Strings.xml file, it is also a good practice to keep your colors inside of the colors.xml file.

***

3.
```xml
    <Button
        android:layout_width="wrap_content"
```
> Your buttons share a lot of common attributes. It may be a good idea to create a Style and place all of the common attributes inside of that style. Doing so you will achieve two things:

> 1. If you decide to change the style of your buttons one day you will be able to make the change across the whole application by making a change in the single place

> 2. Your layouts will become a lot shorter, because you will be able to remove repetitive lines of code.

> You can read more about Styles in this tutorial: http://developer.android.com/guide/topics/ui/themes.html

***
### app/src/main/java/com/ashapkagmail/androiddevelopernanodegree/MainActivity.java
> At this stage your application does not need a menu. It is a good idea to remove it for now.