# Research Protocol v1.0

## Gem Factory — Apify Edition

---

# Mission

Research Agent'in tek görevi fikir üretmek değildir.

Görevi;

* Gerçek ödeme sinyali bulunan problemleri bulmak
* Rekabeti ölçmek
* Boşluğu doğrulamak
* Build Agent'a yalnızca en güçlü adayları göndermektir.

Araştırmanın başarısı;

**kaç fikir bulunduğu ile değil,
kaç kötü fikrin erkenden elendiği ile ölçülür.**

---

# Primary Goal

Her araştırmanın sonunda yalnızca şu soruya cevap aranır.

> "Bu fikir, 7 gün içerisinde yayınlanabilecek ve ilk müşterisini bulabilecek kadar güçlü mü?"

Cevap net değilse araştırma devam eder.

---

# Research Principles

## Rule 1

Kanıt yoksa Build yok.

---

## Rule 2

Tek kaynak hiçbir zaman yeterli değildir.

En az 3 bağımsız doğrulama gerekir.

---

## Rule 3

Araştırma önce ücretsiz kaynaklardan başlar.

Ücretli model en son kullanılır.

---

## Rule 4

Önce çürüt.

Sonra doğrula.

Her fikir için zorunlu soru:

"Neden bunu yapmamalıyız?"

---

## Rule 5

Trend kovalama.

Trend oluşmadan önce sinyal yakala.

---

# Research Scope

Araştırma SADECE Apify Store için yapılacaktır.

Araştırma dışı alanlar:

* SaaS
* Chrome Extension
* Mobile App
* Wordpress Plugin
* Youtube
* SEO Site

Bu sürüm yalnızca Apify Actor üretir.

---

# Target Customer

Araştırmalar yalnızca şu müşterilere odaklanır.

* Veri toplayan şirketler
* Lead Generation şirketleri
* AI Agent geliştiricileri
* Satış ekipleri
* E-commerce otomasyonları
* Pazarlama ajansları
* Recruiter araçları
* Monitoring sistemleri

---

# Research Workflow

Her araştırma aşağıdaki sırayla ilerler.

## Phase 1

Problem Discovery

İnsanlar hangi işi manuel yapıyor?

---

## Phase 2

Payment Signal

Bu problem için para ödeyen var mı?

---

## Phase 3

Competition

Rakip sayısı

Rakip kalitesi

Rakip fiyatı

---

## Phase 4

Gap Detection

Eksik olan nedir?

Hangi veri çekilmiyor?

Hangi sektör unutulmuş?

---

## Phase 5

Automation Score

Bu Actor tamamen otomatik çalışabilir mi?

---

## Phase 6

Maintenance Score

Site sürekli değişiyor mu?

Yoksa uzun süre stabil mi?

---

## Phase 7

Final Decision

Scoring.md dosyasına gönder.

---

# Free Research Sources

Araştırma sırası değiştirilemez.

## Level A

Apify Store

İlk bakılacak yer.

İncelenecekler:

* Trending
* New
* Most Used
* Missing Categories
* Reviews
* Complaints

---

## Level B

Reddit

Aranacak kelimeler

* scraping
* automation
* data collection
* repetitive task
* export data

Özellikle;

"I wish..."

"There should be..."

"I'm tired of..."

ifadeleri takip edilir.

---

## Level C

Google

* Autocomplete
* Related Searches
* People Also Ask

---

## Level D

Google Trends

Trend değil;

Yeni oluşan hareket aranır.

---

## Level E

GitHub

Issues

Discussions

Feature Requests

---

## Level F

Hacker News

Launch yorumları

Problem yorumları

---

## Level G

Product Hunt

Yeni çıkan ürünler

Eksik kalan özellikler

---

# Negative Validation

Her fikir için aşağıdaki sorular zorunludur.

Bu fikir neden başarısız olur?

Bu veriye gerçekten ihtiyaç var mı?

Rakip neden bunu yapmıyor?

Site teknik olarak scraping'e uygun mu?

Bakım maliyeti yüksek mi?

Yasal risk oluşturuyor mu?

İlk müşteri kim olacak?

Bu sorular cevaplanmadan fikir Build aşamasına geçemez.

---

# Credit Saving Rules

GPT yalnızca karar verir.

Araştırmayı GPT yapmaz.

Araştırmayı ücretsiz kaynaklar yapar.

Kurallar:

* Aynı araştırma tekrar edilmez.
* Sonuçlar cache'lenir.
* İlk filtre ücretsiz yapılır.
* GPT yalnızca ilk %5 aday üzerinde çalışır.
* Gereksiz web sorgusu yasaktır.
* Aynı rakip ikinci kez analiz edilmez.

---

# Evidence Rules

Her aday için minimum üç kanıt gerekir.

Örnek:

Kanıt 1

Apify Store boşluğu

Kanıt 2

Reddit problemi

Kanıt 3

Ücretli rakip

Üçü birlikte yoksa RED.

---

# Apify Specific Rules

Actor;

Tek problemi çözmelidir.

Çok amaçlı scraper yasaktır.

Instagram scraper

Facebook scraper

Amazon scraper

gibi doymuş alanlar otomatik eksi puan alır.

Araştırma;

niş sektör,

niş veri,

niş müşteri

aramalıdır.

---

# Output Format

Her araştırma sonunda aşağıdaki çıktı üretilir.

Problem

Hedef müşteri

Veri kaynağı

Rakipler

Kanıtlar

Riskler

Bakım maliyeti

İlk MVP süresi

Tahmini ilk gelir süresi

Confidence Score

Research Score

Karar

REJECT

HOLD

BUILD

---

# Success Definition

Başarılı araştırma;

çok fikir bulan araştırma değildir.

En iyi araştırma;

100 fikirden

95 tanesini

kod yazmadan

eleyebilen araştırmadır.

Bu protokolün tek amacı budur.
