```kotlin

rememberLauncherForActivityResult(contract = ActivityResultContracts.PickVisualMedia()) { uri ->
...
}
```
による[写真選択ツール](https://developer.android.com/training/data-storage/shared/photopicker?hl=ja)で取得したuriからexifを取得できない(contentresolver#queryでSecurityExceptionになる)問題について

https://issuetracker.google.com/issues/243294058?pli=1



https://developer.android.com/reference/android/provider/MediaStore.Images.ImageColumns#summary
> This constant was deprecated in API level 29. location details are no longer indexed for privacy reasons, and this value is now always null.

<img width="842" alt="スクリーンショット 2023-12-30 0 42 48" src="https://github.com/dorulovesreptominsuper/DoruPlayground/assets/132065899/1ae9f968-3cdb-44aa-bfab-83974f65fb14">
