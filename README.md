# Cebir Laboratuvarı

Lise matematik öğretiminde kullanılmak üzere geliştirilen etkileşimli 3D cebir terazisi ve cebir karoları materyali.

## İçerik

- Sayılarla çalışma, birinci ve ikinci dereceden cebir modülleri
- Normal iki kefeli terazi ve dört kefeli cebir terazisi
- Denklem, eşitsizlik, serbest çalışma ve öğretmen sunum modları
- Cebir karoları, matematik motoru ve testler

## Kurulum

Gereksinim: Node.js ve npm.

```bash
npm install
npm run dev
```

Üretim derlemesi:

```bash
npm run build
```

Testler:

```bash
npm test
```

Windows'ta `BASLAT.bat` dosyası bağımlılıkları kontrol eder, üretim derlemesini oluşturur ve uygulamayı `http://localhost:4173` adresinde açar.

## Proje yapısı

- `src/` — Uygulama kaynak kodları
- `tests/` — Matematik motoru testleri
- `scripts/` — Yerel sunucu yardımcıları
- `package.json` ve `package-lock.json` — Bağımlılıklar ve komutlar

`node_modules/` ve derleme çıktısı `dist/` depoda tutulmaz; yerel olarak yeniden oluşturulur.
