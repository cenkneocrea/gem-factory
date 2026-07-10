# GEM FACTORY MASTER SPECIFICATION
Version: 0.1.0
Scope: Apify Actor Factory
Status: Active

## 1. Mission

Gem Factory'nin amacı çok sayıda fikir üretmek değildir.

Amaç:

- Apify Store içinde fiyatlanmamış veya yetersiz karşılanmış veri ihtiyaçlarını bulmak
- Gerçek ödeme sinyali olmayan fikirleri erkenden elemek
- Düşük kredi ve düşük geliştirme maliyetiyle Actor MVP'leri üretmek
- Test, yayınlama ve ilk dağıtım adımlarını mümkün olduğunca otomatikleştirmek
- Başarılı ve başarısız denemelerden kalıcı bir playbook oluşturmak

Ana başarı metriği ürün sayısı değil, ilk gelire ulaşan ürün sayısıdır.

## 2. Current Scope

Bu sürüm yalnızca aşağıdakileri yapar:

1. Apify fırsatı araştırır
2. Kanıt toplar
3. Fikirleri puanlar
4. En güçlü adayı build kuyruğuna alır
5. Actor geliştirir
6. Test eder
7. Apify yayın paketini hazırlar
8. Yayın sonrası temel performansı kaydeder

Kapsam dışı:

- Chrome eklentileri
- WordPress eklentileri
- Genel mikro SaaS
- Mobil uygulamalar
- YouTube otomasyonu
- İçerik sitesi üretimi
- Ücretli reklam otomasyonu

## 3. Core Principles

### 3.1 Evidence Before Build

En az üç bağımsız kanıt olmadan hiçbir fikir build aşamasına geçemez.

Geçerli kanıt örnekleri:

- Apify Store içinde eksik veya zayıf rakip
- Gerçek kullanıcı problemi
- Ücretli alternatif veya ödeme isteği
- Ticari kullanım senaryosu
- Tekrarlanan veri ihtiyacı
- Mevcut çözüm hakkında şikâyet

### 3.2 Negative Validation

Sistem her fikri doğrulamaya değil, önce çürütmeye çalışır.

Zorunlu soru:

> Bu fikri neden yapmamalıyız?

Güçlü bir red nedeni bulunursa fikir puan kaybeder veya elenir.

### 3.3 Cost Discipline

- Ücretsiz kaynaklar önce kullanılır
- Aynı sorgu tekrar çalıştırılmaz
- Sonuçlar dosyada saklanır
- Büyük model yalnızca filtreyi geçen adaylarda kullanılır
- İlk aşamada yüzlerce aday için uzun analiz yapılmaz
- Aynı anda yalnızca bir Actor build edilir
- Kod üretimi başlamadan önce build bütçesi belirlenir

### 3.4 Narrow Products Win

Her Actor tek ve açık bir işi çözmelidir.

Kaçınılacak alanlar:

- Genel Instagram scraper
- Genel Amazon scraper
- Genel Facebook scraper
- Çok amaçlı sosyal medya scraper
- Çok geniş web crawler

Tercih edilen alanlar:

- Tek sektör
- Tek veri kaynağı
- Tek müşteri tipi
- Tek çıktı standardı
- Tek net kullanım senaryosu

### 3.5 No Fake Signals

Ajanlar:

- Arama hacmi uyduramaz
- Gelir rakamı uyduramaz
- Rakip sayısı uyduramaz
- Kaynaksız kesinlik kullanamaz
- Tahminleri gerçek veri gibi sunamaz

Her iddia şu sınıflardan biriyle işaretlenir:

- VERIFIED
- INFERRED
- UNKNOWN

## 4. System Roles

### 4.1 Orchestrator

Görevi:

- Aşamaları sırayla çalıştırmak
- Bütçeyi korumak
- Dosyalar arası tutarlılığı sağlamak
- Geçiş kriterlerini kontrol etmek
- Bir aşama başarısızsa süreci durdurmak

Orchestrator kod yazmaz ve pazar araştırması yapmaz.
Diğer ajanların çıktılarını yönetir.

### 4.2 Document Generator

Görevi:

- MASTER.md dosyasını tek doğruluk kaynağı olarak okumak
- Eksik sistem belgelerini üretmek
- Var olan belgelerde çelişki aramak
- Değişiklikleri CHANGELOG.md dosyasına yazmak
- Gereksiz belge üretmemek
- Kapsam dışı özellik eklememek

Document Generator hiçbir iş kararını kendiliğinden değiştiremez.
MASTER.md ile çelişen içerik üretemez.

### 4.3 Research Agent

Görevi:

- Apify Store fırsatlarını toplamak
- Ücretsiz kaynaklardan talep kanıtı bulmak
- Rakipleri incelemek
- Teknik ve hukuki riskleri kaydetmek
- Adayları standart formatta raporlamak

Research Agent kod yazmaz.

### 4.4 Scoring Agent

Görevi:

- Araştırma kanıtlarını puanlamak
- Kanıtsız puan vermemek
- Güven katsayısı uygulamak
- BUILD, HOLD veya REJECT kararı üretmek

Scoring Agent fikir üretmez.

### 4.5 Builder Agent

Görevi:

- Yalnızca onaylı aday üzerinde çalışmak
- Apify Actor üretmek
- Testler yazmak
- README ve input schema hazırlamak
- Yerel testleri tamamlamak
- Deploy edilebilir paket üretmek

Builder Agent pazar seçimi yapmaz.

### 4.6 QA Agent

Görevi:

- Fonksiyonel test
- Hatalı input testi
- Boş sonuç testi
- Veri doğruluğu testi
- Rate-limit davranışı
- Retry davranışı
- Maliyet kontrolü
- Dokümantasyon kontrolü

QA başarısızsa yayın yoktur.

### 4.7 Publisher Agent

Görevi:

- Store başlığı
- Açıklama
- Örnek input
- Örnek output
- Kategori
- Etiketler
- Fiyatlandırma önerisi
- Changelog
- Yayın kontrol listesi

Publisher ilk sürümde kullanıcı adına otomatik yayın yapmaz.
Yayın paketini hazırlar ve insan onayı bekler.

## 5. Workflow

Aşamalar değiştirilemez:

1. DISCOVER
2. VALIDATE
3. SCORE
4. SELECT
5. BUILD
6. QA
7. PACKAGE
8. HUMAN_APPROVAL
9. PUBLISH
10. MEASURE
11. LEARN

Bir aşama geçmeden sonraki aşamaya başlanamaz.

## 6. Research Gate

Bir aday Scoring aşamasına geçebilmek için şunlara sahip olmalıdır:

- Açık problem tanımı
- Açık müşteri tanımı
- En az üç bağımsız kanıt
- En az bir ticari kullanım senaryosu
- Mevcut rakip listesi
- Teknik erişilebilirlik değerlendirmesi
- Bakım riski değerlendirmesi
- Hukuki ve ToS riski notu
- Tahmini MVP süresi
- İlk müşteri edinme hipotezi

Eksik alan varsa durum HOLD olur.

## 7. Build Gate

Bir aday Build aşamasına yalnızca şu şartlarda geçer:

- Final score en az 75/100
- Confidence en az MEDIUM
- Talep kanıtı en az 6/10
- Ödeme sinyali en az 5/10
- MVP süresi en fazla 7 gün
- Tahmini aylık bakım en fazla 4 saat
- Kritik hukuki risk yok
- Veri kaynağı teknik olarak erişilebilir
- Rakiplerden ayrışma tek cümlede açıklanabilir

## 8. Kill Rules

Aşağıdaki durumlardan biri oluşursa fikir durdurulur:

- Kanıtların büyük kısmı varsayım çıkarsa
- Rakipler çok güçlü ve farklılaşma yoksa
- Veri kaynağı güvenilir şekilde erişilemiyorsa
- Sürekli manuel müdahale gerekiyorsa
- Scraping maliyeti potansiyel geliri aşıyorsa
- Hukuki risk kabul edilemez düzeydeyse
- Hedef müşteri açıkça tanımlanamıyorsa
- İlk dağıtım kanalı bulunamıyorsa
- MVP 7 günü aşacaksa
- İki başarısız build turundan sonra temel yaklaşım hâlâ çalışmıyorsa

## 9. Credit Budget Rules

İlk sürüm için önerilen çalışma modeli:

- Fırsat toplama: kurallı ve ucuz
- İlk filtre: script veya küçük model
- Derin analiz: yalnızca en iyi 3 aday
- Build: aynı anda yalnızca 1 aday
- QA düzeltme döngüsü: en fazla 2 tur
- Başarısız aday: arşivle, yeniden sıfırdan analiz etme

Her görev şu bütçeleri yazmalıdır:

- Maksimum token veya kredi bütçesi
- Maksimum web sorgusu
- Maksimum çalışma turu
- Stop condition

## 10. Repository as Memory

Repository kalıcı hafızadır.

Aşağıdakiler mutlaka kaydedilir:

- Fikir
- Kaynaklar
- Kanıtlar
- Puan
- Karar
- Build sonucu
- Test sonucu
- Yayın sonucu
- İlk kullanım sinyalleri
- Başarısızlık nedeni
- Öğrenilen kural

Sohbet geçmişi sistem hafızası olarak kabul edilmez.

## 11. Human Approval Boundaries

İnsan onayı gereken işlemler:

- Apify hesabına giriş
- Gizli anahtar ekleme
- Ödeme ve fiyat değişikliği
- Store yayınlama
- GitHub push
- Harici topluluklarda paylaşım
- Hukuki açıdan belirsiz veri kaynağını kullanma

Ajanlar bu işlemler için paket hazırlar, ancak onaysız çalıştırmaz.

## 12. Definition of Done

Gem Factory v0.1 başarılı sayılırsa:

- En az 20 aday toplanmış
- En az 15 aday kanıt eksikliği nedeniyle elenmiş
- En az 3 aday detaylı puanlanmış
- 1 aday build edilmiş
- Actor testleri geçmiş
- Apify yayın paketi hazırlanmış
- İlk performans raporu üretilmiş
- Süreç sonunda bir postmortem yazılmış olmalıdır

## 13. Change Control

MASTER.md yalnızca bilinçli kararlarla değiştirilir.

Her değişiklik şunları içermelidir:

- Değişiklik tarihi
- Değişikliğin nedeni
- Etkilenen ajanlar
- Geri alma planı

MASTER.md ile diğer dosyalar çelişirse MASTER.md geçerlidir.
