# Generate Document Prompt

Repository'deki `MASTER.md` ve `agents/document-generator.md` dosyalarını oku.

Görev:
`{{TARGET_FILE}}` dosyasını oluştur veya güncelle.

Kurallar:

- Gem Factory v0.1 yalnızca Apify Actor üretimine odaklanır.
- MASTER.md tek doğruluk kaynağıdır.
- Gereksiz kapsam ekleme.
- Belgeyi doğrudan uygulanabilir kurallarla yaz.
- Giriş kriterleri, işlem adımları, çıkış formatı ve stop condition ekle.
- Kanıtsız iddia üretme.
- Mevcut dosyalarla çelişki varsa dosyayı değiştirmeden önce raporla.
- İş bitince CHANGELOG.md için kısa kayıt öner.

Çıktı:

1. Tam dosya içeriği
2. Çelişki raporu
3. TODO listesi
4. Sonraki tek önerilen adım
