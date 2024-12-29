# <PROJE_ADI>
**PROJE ÖN ANALİZ DOKÜMANI**

---

## <Takım Üyeleri>
202X

---

## İNDEKS (İÇİNDEKİLER)
- [Giriş](#giriş)
- [Genel Bakış](#genel-bakış)
- [Kullanıcı Departmanlar](#kullanıcı-departmanlar)
- [İş Gereksinimleri](#iş-gereksinimleri)
- [Kullanıcı Türleri ve Yetkiler](#kullanıcı-türleri-ve-yetkiler)
- [Teknik Kapsam ve Ön Analiz](#teknik-kapsam-ve-ön-analiz)
- [İşlevsel ve Görsel Analiz](#işlevsel-ve-görsel-analiz)
- [Süreç Analizi](#süreç-analizi)
- [Entegrasyonlar](#entegrasyonlar)
- [Proje Planı](#proje-planı)
- [Risk ve Varsayımlar](#risk-ve-varsayımlar)

---

## Giriş
Event Planner System, kullanıcıların o gün yapmak istedikleri etkinlik türünü tarif etmelerine olanak sağlayan ve bu tariflere uygun lokasyonları harita üzerinde gösteren bir mobil/masaüstü uygulamasıdır.

Proje, kullanıcıların günlük etkinliklerini daha verimli planlaması ve zaman kazanmaları için bir öneri sistemi sunar. Gerçek zamanlı veri çekimi ve harita yönlendirmeleri gibi fonksiyonlar ile kullanıcı deneyimini üst seviyeye çıkarmayı amaçlamaktadır.

---

## Genel Bakış
Event Planner System, modern kullanıcıların etkinlik planlama ihtiyaçlarını karşılamayı hedefleyen yenilikçi bir platformdur. Kullanıcılar, uygulama üzerinde yapmak istedikleri etkinlik türünü kolayca tarif ederek, hem yerel hem de turistik lokasyonlar içerisinde en uygun olanların önerilerini alırlar. 

- Uygulama, API entegrasyonları sayesinde gerçek zamanlı olarak veri toplayarak kullanıcılara en güncel ve doğru bilgilere ulaşma imkânı sunar.
- Platform, yalnızca bireysel kullanıcılara değil, aynı zamanda organizasyon firmaları ve etkinlik düzenleyen şirketlere de hitap eder. 
- Google Maps API kullanılarak sağlanan yorum ve puanlama entegrasyonu, kullanıcıların karar alma süreçlerini daha da kolaylaştırır.
- **Hedef:** Büyük şehirlerden başlayarak tüm Türkiye genelinde bir etkinlik planlama ekosistemi oluşturmaktır.

---

## Kullanıcı Departmanlar
(Not: Projeyi kullanacak departmanların listesi belirtilecek.)

---

## İş Gereksinimleri

### 1. Kullanıcı Etkileşimi
- Kullanıcılar etkinlik türünü **serbest metin girişi** veya **kategori seçimi** yoluyla tarif edebilmelidir.
- Sistem, kullanıcının tarifine uygun etkinlikleri ve lokasyonları listelemelidir.
- Kullanıcı, haritada önerilen lokasyonlara dair yorumları görebilmeli ve karar verebilmelidir.
- **“Yol Tarifi Bul”** butonuyla harita uygulamasına (Google Maps vb.) yönlendirme sağlanmalıdır.

### 2. Etkinlik ve Lokasyon Verileri
- İlk kapsamda API bağlantıları yerine **web scraping** kullanılarak etkinlik ve lokasyon verileri elde edilmelidir.
- Web scraping işlemi için hedef siteler belirlenmelidir (ör. Biletix, BuGece, İBB etkinlik sayfası).
- Web scraping işlemi günlük olarak çalıştırılacak bir **otomatik job** ile yapılmalıdır.
- Günlük scraping job’ı, güncellenen verileri düzenleyip veri tabanı yerine geçici dosya sisteminde saklayabilmelidir.
- Google Maps API kullanılarak lokasyonlara ait kullanıcı yorumları ve puan bilgileri alınmalıdır.

### 3. Web Scraping
#### Web Scraping İşlem Gereksinimleri:
- Hedef sitelerden alınacak veriler: **Etkinlik adı, açıklama, tarih, konum bilgileri**.
- Veriler, **JSON** veya **CSV** formatında saklanmalıdır.

#### Otomatik Job Planlama:
- Belirlenen frekansta çalıştırılacak bir **cron job** veya **scheduled task** ayarlanmalıdır.
- Job başarısızlık durumlarında sistem, uyarı verecek bir **loglama mekanizması** barındırmalıdır.
- Yeni scraping hedeflerinin eklenmesi için job dinamik bir şekilde güncellenebilir olmalıdır.

### 4. Ölçülebilir Hedefler
- Kullanıcıların uygulamada harcadığı süreyi artırmak.
- %95 oranında doğru etkinlik önerisi sağlamak.
- Sistemin en az %99 uptime ile çalışmasını sağlamak.

---

## Kullanıcı Türleri ve Yetkiler
(Not: Uygulamada yetkiye bağlı sayfalar olacaksa bu yetkilendirme mekanizmasının tarifi.)

---

## Teknik Kapsam ve Ön Analiz
(Not: Teknik analizlerin detayları belirtilecek.)

---

## İşlevsel ve Görsel Analiz
(Not: Uygulamanın içerisinde bulunacak modüllerin tarifi ve örnek arayüz görüntüleri.)

---

## Süreç Analizi
(Not: Projenin iş akışlarını belirten diyagramlar.)

---

## Entegrasyonlar
(Not: Projenin veri alışverişi yapacağı sistemlerin tanımı ve açıklamaları.)

---

## Proje Planı
(Not: Uygulama gereksinimlerinin tahmini geliştirme planı.)

---

## Risk ve Varsayımlar
(Not: Projenin hangi koşullarda başarısız olacağının veya başarılı olması için gereken koşulların tarifi.)
