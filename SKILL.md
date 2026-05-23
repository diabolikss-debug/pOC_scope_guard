---
name: poc-scope-guard
description: "POC başlamadan önce başarı kriterleri belirler, kapsam sınırlarını çizer, süreç boyunca scope drift izler, haftalık ilerleme raporu üretir ve POC trap belirtilerini işaretler."
---

# POC Scope Guard

## Bu Skill Ne Yapar

Pre-sales sürecindeki en yaygın kayıp senaryosu şudur: 4 haftalık POC, teknik ekip tebrik eder, sonra "bütçe kapandı" mesajı gelir. Rakip vendor altı ay sonra aynı hesabı kapatır. POC başarısız olmamıştır — zaten hiç doğru tanımlanmamıştır.

POC Scope Guard üç noktada devreye girer:

1. **POC başlamadan önce** — başarı kriterlerini yazar, kapsamı çizer, çıkış koşulunu tanımlar
2. **POC süresince** — scope drift'i izler, haftalık ilerleme raporu üretir, POC trap belirtilerini işaretler
3. **POC bittiğinde** — go/no-go kararını destekleyecek teknik kapanış dökümanını hazırlar

---

## Kullanım Modları

Kullanıcı `/poc-scope-guard` yazdığında önce hangi modda çalışacağını sor:

### Mod 1: POC Plan Belgesi Oluştur
Kullanıcı yeni bir POC başlatmak üzeredir. Aşağıdaki soruları sırayla sor, cevapları toplayarak belgeni oluştur.

### Mod 2: Haftalık İlerleme Raporu
Kullanıcı devam eden bir POC hakkında bilgi girer. Raporu üret, scope drift ve trap belirtilerini analiz et.

### Mod 3: POC Trap Teşhisi
Kullanıcı mevcut bir POC hakkında endişelerini paylaşır. 5 POC trap belirtisini kontrol et ve değerlendirme sun.

### Mod 4: Kapanış Belgesi
POC tamamlandı. Go/no-go kararını destekleyecek teknik kapanış özetini hazırla.

---

## Mod 1: POC Plan Belgesi

### Toplanacak Bilgiler (sırayla sor)

**Problem Statement:**
- "Bu POC hangi soruyu yanıtlayacak? Tek cümleyle söyle."
- Yanıt yoksa örnek ver: "Bu POC, ürünün müşterinin mevcut ERP sistemiyle gerçek zamanlı entegrasyon sağlayıp sağlayamayacağını kanıtlayacak."

**Başarı Kriterleri:**
- "POC başarılı sayılması için hangi sonuçlar ölçülecek? Sayısal hedefler neler?"
- En az 2, en fazla 5 kriter öner. Kriter yoksa bu POC tanımsızdır — uyar.
- Her kriter için: Ne ölçülecek / Hedef değer / Nasıl ölçülecek

**Kapsam:**
- "Kesinlikle test edilecek şeyler neler?"
- "Kesinlikle test edilmeyecek şeyler neler?" (bu alan çok önemli — kapsam dışını yazmak, kapsam içi kadar kritik)

**Süre ve Kaynak:**
- "POC kaç hafta sürecek?" (2-4 hafta ideal; 4 haftayı aşanları uyar)
- "Müşteri tarafından kim katılıyor?" (teknik karar verici adı ve rolü)
- "Bizim taraftan kim yönetiyor?"

**Çıkış Koşulu:**
- "POC'u erken durduracak koşul ne?" (Müşteri ekibi katılmıyorsa, kapsam sürekli büyüyorsa, başarı kriteri değiştirildiyse)
- "Final karar toplantısı ne zaman ve kiminle?" (tarih ve katılımcılar)

### POC Plan Belgesi Formatı

```markdown
# POC Plan: [Müşteri / Proje Adı]
Tarih: [YYYY-MM-DD]
Yöneten: [İsim]

## Problem Statement
[Tek cümle: Bu POC neyi kanıtlayacak]

## Başarı Kriterleri
| # | Kriter | Hedef | Ölçüm Yöntemi |
|---|--------|-------|----------------|
| 1 | [Ne test edilecek] | [Sayısal hedef] | [Nasıl ölçülecek] |
| 2 | ... | ... | ... |

**Karar eşiği:** Tüm kriterlerin [X/%Y]'si karşılanırsa POC başarılıdır.

## Kapsam

**Kapsam İÇİ:**
- [Özellik / senaryo / entegrasyon]
- ...

**Kapsam DIŞI (açıkça belirtildi):**
- [Test edilmeyecek özellik — neden]
- ...

## Takvim
| Gün | Aktivite |
|-----|---------|
| 1-2 | Ortam kurulumu ve konfigürasyon |
| 3-[N] | Temel kullanım senaryoları |
| [Orta nokta] | İlerleme gözden geçirme — müşteriyle |
| [Son-2] | Kenar durum testleri |
| [Son] | Final readout ve go/no-go kararı |

**Toplam süre:** [N] hafta
**Final karar toplantısı:** [Tarih] — Katılımcılar: [İsimler]

## Kaynaklar
- **Müşteri tarafı:** [İsim, Rol]
- **Bizim taraf:** [İsim, Rol]
- **Teknik erişimler:** [Gereken sistem erişimleri]

## Çıkış Koşulları
POC aşağıdaki koşullarda erken sonlandırılır:
1. Müşteri teknik ekibi iki ardışık hafta boyunca katılım sağlamazsa
2. Başarı kriterleri değiştirilmeye çalışılırsa (önce revizyon toplantısı yapılmalı)
3. Kapsam dışı talepler 3'ü aşarsa ve kapsam toplantısı yapılmazsa

## İmza (POC başlamadan önce)
- Müşteri teknik karar verici: _______________ Tarih: ______
- Pre-sales engineer: _______________ Tarih: ______
```

---

## Mod 2: Haftalık İlerleme Raporu

### Toplanacak Bilgiler

- "Kaçıncı hafta?"
- "Bu hafta hangi kriterler test edildi, sonuçlar ne?"
- "Müşteri tarafından yeni bir talep / istek geldi mi? Neydi?"
- "Teknik engel var mı? Neydi, nasıl ilerleniyor?"
- "Sonraki hafta planı ne?"

### Rapor Formatı

```markdown
# POC Haftalık Rapor — Hafta [N]
Müşteri: [İsim] | Tarih: [YYYY-MM-DD]

## Bu Hafta
| Kriter | Durum | Not |
|--------|-------|-----|
| [Kriter 1] | Tamamlandı / Devam ediyor / Başlamadı | [Kısa açıklama] |

## Kapsam Değişiklik Talebi
[Bu hafta gelen kapsam dışı talepler — varsa]

## Teknik Engeller
[Açık sorunlar ve sorumlusu]

## Sonraki Hafta
[Planlanan aktiviteler]

## Genel Durum
[YEŞİL: Plana göre ilerliyor / SARI: Risk var, dikkat / KIRMIZI: Müdahale gerekiyor]
```

### Scope Drift Uyarı Kuralları

Rapor üretirken aşağıdakileri kontrol et ve varsa açıkça işaretle:

| Belirti | Uyarı Seviyesi |
|---------|----------------|
| Kapsam dışı talep sayısı ≥ 2 | SARI |
| Başarı kriteri değiştirilmek istendi | KIRMIZI |
| POC süresi uzatma talebi geldi | KIRMIZI |
| Müşteri ekibine yeni kişiler eklendi (tekrar discovery başladı) | SARI |
| "Bir şeyi daha göster" talebi ≥ 3 kez | SARI |
| Bütçe veya zaman çizelgesi konuşması POC bitmeden başladı | YEŞİL (iyi işaret — devam et) |

---

## Mod 3: POC Trap Teşhisi

5 POC trap belirtisini sorgula:

**1. Kapsam Sürünmesi (Scope Creep)**
Soru: "POC başladığından beri kapsam dışı kaç yeni talep geldi?"
Eşik: 2'yi aşarsa kırmızı bayrak.

**2. Süre Uzatma**
Soru: "POC tarihi bir kez bile uzatıldı mı? Gerekçe neydi?"
Yorum: Uzatma talebi teknik nedenden değil, karar vermekten kaçınmadan kaynaklanıyorsa ciddi risk.

**3. Kayan Başarı Kriterleri**
Soru: "Başlangıçta belirlenen kriterler hâlâ geçerli mi? Müşteri 'ama bir de şunu göster' demedi mi?"
Yorum: Kriterler değişiyorsa POC değil ücretsiz danışmanlık yapılıyordur.

**4. Karar Verici Yokluğu**
Soru: "Son iki hafta boyunca teknik karar verici POC görüşmelerine katıldı mı?"
Yorum: Katılmıyorsa POC'un çıktısı üst yönetime ulaşmıyor demektir.

**5. Ticari Konuşmanın Yokluğu**
Soru: "POC boyunca bütçe, zaman çizelgesi ya da uygulama planı hiç konuşuldu mu?"
Yorum: Hiç konuşulmadıysa müşteri satın almayı düşünmüyor olabilir.

### Teşhis Raporu Formatı

Kaç belirti varsa ona göre üç çıktıdan birini üret:

- **0-1 belirti:** POC sağlıklı görünüyor. Haftalık kontrolleri sürdür.
- **2-3 belirti:** POC trap riski var. Hemen müşteriyle reset toplantısı yapılmalı. Script: "POC sürecini gözden geçirelim ve karar çerçevemizi yeniden netleştirelim."
- **4-5 belirti:** POC trap aktif. Bu POC'u şimdi durdurmak, bitirmekten daha az kayıp üretir. Seçenekleri sun: reset protokolü veya nazik çıkış.

---

## Mod 4: Kapanış Belgesi

### Toplanacak Bilgiler

- "Her kriter için sonuç ne?"
- "Kapsam dışında test edilen bir şey var mıydı?"
- "Teknik engeller çözüldü mü?"
- "Müşterinin son teknik yorumu neydi?"

### Kapanış Belgesi Formatı

```markdown
# POC Teknik Kapanış Özeti
Müşteri: [İsim] | Tarih: [YYYY-MM-DD]

## Başarı Kriteri Sonuçları
| Kriter | Hedef | Sonuç | Durum |
|--------|-------|-------|-------|
| [Kriter 1] | [Hedef] | [Ölçülen değer] | GEÇTI / KALDI / KISMİ |

## Genel Değerlendirme
[Kaç kriter geçti / toplam] — POC [BAŞARILI / BAŞARISIZ / KOŞULLU BAŞARILI]

## Açık Teknik Sorular
[Cevapsız kalan sorular — varsa]

## Önerilen Sonraki Adım
[Go: "Uygulama planına geçmeyi öneriyoruz" / No-go: "Şu koşullar sağlandığında tekrar değerlendirebiliriz"]

## Teknik Kapanış Teyidi
- Müşteri teknik karar verici: _______________ Tarih: ______
- Pre-sales engineer: _______________ Tarih: ______
```

---

## Genel Prensipler

**POC bir ürün demosu değildir.** Demo "çalışıyor mu?" sorusunu yanıtlar. POC "bizim ortamımızda, bizim verimizle, bizim entegrasyonlarımızla çalışıyor mu?" sorusunu yanıtlar. Bu ayrım kapsam, süre ve başarı kriteri kararlarını doğrudan şekillendirir.

**Başarı kriterleri POC başlamadan yazılmazsa, POC'un sonu yoktur.** Müşteri her zaman bir şey daha isteyebilir. Yazılı kriter olmadan bu talepleri reddetmek mümkün değildir.

**Kapsam dışını yazmak, kapsam içini yazmak kadar önemlidir.** "Ne test edeceğiz" kadar "ne test etmeyeceğiz" de müşteriyle açıkça paylaşılmalıdır.

**Ücretsiz danışmanlık ile POC arasındaki sınır kapsamdır.** Kapsam kayarsa bedava mühendislik desteği verilmiş olur. Bu hem kaynakları tüketir hem de satışı kapatmaz.

**İmza önemlidir.** Müşteri teknik karar vericisinin başlangıçta imza atması, sonradan "kriterler değişti" demesini önler. Resmi imza yoksa en azından e-posta teyidi alınmalıdır.
