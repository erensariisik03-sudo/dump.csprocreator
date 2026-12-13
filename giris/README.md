# Giriş Klasörü

Bu klasörün içine şu iki dosyayı atıp GitHub'a pushla:

1. `libil2cpp.so` (APK içindeki `lib/arm64-v8a/` veya `lib/armeabi-v7a/` klasöründen)
2. `global-metadata.dat` (APK içindeki `assets/bin/Data/Managed/Metadata/` klasöründen)

Push işleminden sonra GitHub Actions otomatik olarak çalışır ve `dump.cs` dosyasını **Actions -> Artifacts** kısmında indirilebilir olarak sunar.
