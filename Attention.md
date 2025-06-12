# Androidネイティブ開発環境以外の場合の注意事項

現在、Androidネイティブ開発環境以外（Flutter、React Nativeなど）で、maio SDKの `AndroidManifest.xml` のマージに失敗する事象が確認されております。

該当の環境で同様の問題が発生した場合、 `AndroidManifest.xml` に手動で以下のActiveityの設定を追加してください。

```xml
<activity
    android:name="AdActivity"
    android:configChanges="orientation|screenLayout|screenSize"
    android:hardwareAccelerated="true"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
</activity>
<activity
    android:name="PlayableActivity"
    android:configChanges="orientation|screenLayout|screenSize"
    android:hardwareAccelerated="true"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
</activity>
```
