# Event Planner System
**PROJE ÖN ANALİZ DOKÜMANI**

---

## Alper, Aras, Levent
2025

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

## Hedef Kitlesi
- Etkinlik planlamak isteyip kararsız kalan kişiler
- Etkinlik şirketleri
- Yerel ve yabancı turistler

---

# Proje Gereksinimleri

## **1. Veri Toplama**
Bu aşama, sistemin işlevselliği için gerekli olan tüm verilerin toplanması ve hazırlanmasını kapsar.

### **1.1. Mevcut Süreç (Web Scraping)**
- İlk aşamada **web scraping** yöntemleriyle etkinlik ve lokasyon verileri toplanacaktır.
- **Scraping Hedefleri:**
  - **Kaynak Siteler:** Biletix, BuGece, İBB etkinlik sayfası vb.
  - **Toplanacak Veriler:** 
    - Etkinlik adı, açıklama, tarih, saat, lokasyon.
    - Etkinlik türleri ve kategorileri.
    - Lokasyon detayları (adres, şehir, varsa iletişim bilgileri).
  - **Çıktılar:** Veriler ilişkisel bir veritabanında veya WebScraping sonucu gelebilecek dinamik sonuçlar için NOSql'de işlenebilir şekilde saklanacaktır. Burada eğer vektörize edilmesi gerekse preprocessing işlemleri de yapılabilir. 

### **1.2. Gelecek Süreç (API Entegrasyonu)**
- Hedef, **güvenilir API sağlayıcıları** ile doğrudan entegrasyon kurmaktır.
- API entegrasyonu, scraping yöntemine alternatif olarak kullanılacak ve daha güncel/verimli veri akışı sağlayacaktır.
- **Gelecek Potansiyel Kaynaklar:**
  - Google Places API
  - Resmi belediye etkinlik portalları
  - Etkinlik organizasyon şirketlerinin API’leri

---

## **2. Modelin Üretilmesi**
- Bu bölümde, kullanıcı ihtiyaçlarını karşılayan öneri sisteminin modellenmesi planlanmaktadır.
- Detaylar bu aşamada belirlenecektir.

---

## **3. Yönetim Paneli (Konfigürasyon Arayüzü)**
Bu kısım, sistem yöneticilerinin uygulamayı kontrol etmesini ve özelleştirmesini sağlar.

### **3.1. Özellikler**
- **Veri Yönetimi:**
  - Toplanan scraping verilerinin görüntülenmesi ve düzenlenmesi.
  - API entegrasyon ayarlarının yapılandırılması.
  - Veritabanına (veya geçici dosya sistemine) veri yükleme/düzenleme.
- **Sistem Ayarları:**
  - Öneri modeli parametrelerinin ayarlanması.
  - Bildirim gönderim kurallarının tanımlanması.
  - Lokasyon kategorilerinin ve etkinlik türlerinin özelleştirilmesi.
- **Kullanıcı Rolleri ve Yetkilendirme:**
  - Yönetici ve standart kullanıcı rolleri oluşturma.
  - Yetkilere bağlı erişim sınırlamaları.

---

## **4. Kullanıcı Etkileşimli Modüller (Müşteri Hali)**
Bu aşama, son kullanıcıların sistemle doğrudan etkileşime geçeceği arayüzleri kapsar.

### **4.1. Kullanıcı Arayüzü**
- **Etkinlik Arama ve Öneriler:**
  - Kullanıcılar, etkinlik türünü serbest metin veya kategori seçimiyle aratabilir.
  - Sistem, uygun etkinlikleri ve lokasyonları listeleyebilir.
- **Harita ve Yorum Görüntüleme:**
  - Önerilen lokasyonların harita üzerinde gösterilmesi.
  - Google Maps API kullanılarak lokasyon yorum ve puanlarının gösterimi.
- **Kişiselleştirme ve Favoriler:**
  - Kullanıcıların favori etkinliklerini ve lokasyonlarını kaydetmesi.
  - Kişiselleştirilmiş önerilerin sunulması.

### **4.2. Gerçek Zamanlı Bildirimler**
- Yeni etkinlikler, popüler mekanlar ve özel fırsatlar için kullanıcıya bildirim gönderilmesi.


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
