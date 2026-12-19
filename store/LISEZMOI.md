# RAM Store : le catalogue

- `apps.json` : la liste que l'app RAM Store (`com.caprallye.ramstore`) lit à chaque ouverture.
- Les APK sont à côté. Pour une nouvelle version d'une app : mettre son APK ici, puis changer `versionCode`, `versionName`, `apk`, `sha256` et `taille` dans `apps.json`.
- RAM Store vérifie l'empreinte SHA-256 de chaque APK avant de l'installer.
- L'app RAM Store elle-même est bâtie sur la branche `ram-store` du dépôt privé CAP-rallye-roadbook.
