```kotlin

rememberLauncherForActivityResult(contract = ActivityResultContracts.PickVisualMedia()) { uri ->
...
}
```
による[写真選択ツール](https://developer.android.com/training/data-storage/shared/photopicker?hl=ja)で取得したuriからexifを取得できない(contentresolver#queryでSecurityExceptionになる)問題について

https://issuetracker.google.com/issues/243294058?pli=1