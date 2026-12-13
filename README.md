# Il2CppDumper GitHub Actions

`libil2cpp.so` ve `global-metadata.dat` dosyalarını yerel makinede uğraşmadan doğrudan GitHub Actions üzerinde dump etmek için hazır şablon.

## Kullanım

1. Bu arşivi aç ve içeriğini yeni bir GitHub deposuna yükle.
2. `giris/` klasörünün içine oyundan çıkardığın `.so` (`libil2cpp.so`) ve `.dat` (`global-metadata.dat`) dosyalarını koy.
3. Değişiklikleri GitHub'a pushla (veya **Actions** sekmesinden manuel olarak **Run workflow** de).
4. İşlem bitince **Actions** sekmesinde ilgili çalışmanın içine gir ve en alttaki **Artifacts** bölümünden **`il2cpp-dump-ciktisi`** arşivini indir.

## Not: 100 MB Üzeri `.so` Dosyaları
GitHub normal push işleminde tek dosya için 100 MB sınırı koyar. Eğer `libil2cpp.so` dosyan 100 MB'den büyükse yüklemeden önce klasörde şu komutları çalıştırarak Git LFS kullanabilirsin:

```bash
git lfs install
git lfs track "*.so"
git add .gitattributes giris/
git commit -m "so ve dat eklendi"
git push
```
