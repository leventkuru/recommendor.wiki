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
# Mimari Tasarım ve Teknoloji Stack

## **1. Mimari Tasarım**

### **1.1. Frontend Katmanı**
- **Teknoloji:** React.js
- **Hosting:** Vercel
- **Görevleri:**
  - Kullanıcı arayüzü oluşturmak.
  - Etkinlik arama, filtreleme ve öneri sonuçlarını görüntüleme.
  - Chatbot (Rasa) ile kullanıcı etkileşimini sağlama.
  - Backend API'ler üzerinden ElasticSearch, PostgreSQL ve NoSQL verilerine erişim.

---

### **1.2. Backend Katmanı**
- **Teknoloji:** .NET Core veya .NET 7
- **Görevleri:**
  - API servislerini oluşturmak ve yönetmek.
  - ElasticSearch, PostgreSQL ve NoSQL veritabanı entegrasyonlarını gerçekleştirmek.
  - Veri işleme, kullanıcı oturumları ve yetkilendirme işlemlerini gerçekleştirmek.
  - Rasa botuyla entegrasyon sağlamak (örneğin, soru-cevap oturumları için).
- **Önemli API'ler:**
  - **Arama API:** ElasticSearch üzerinden metin tabanlı etkinlik ve lokasyon aramaları.
  - **Veritabanı API:** PostgreSQL ve NoSQL veritabanları ile CRUD işlemleri.
  - **Bildirim API:** Kullanıcılara gerçek zamanlı bildirimler sağlamak.

---

### **1.3. Veritabanı Katmanı**

#### **1.3.1. ElasticSearch**
- **Görev:** Arama motoru işlevleri.
- **Kullanım:**
  - Etkinlik ve lokasyon verilerini tam metin arama ve semantik arama için indekslemek.
  - Kullanıcı sorgularına göre sıralama ve filtreleme sonuçları sağlamak.

#### **1.3.2. NoSQL Veritabanı**
- **Teknoloji:** MongoDB
- **Görev:**
  - Dinamik ve esnek yapılar için JSON tabanlı verilerin saklanması.
  - Web scraping verilerini hızlıca kaydetmek ve erişmek.

#### **1.3.3. PostgreSQL**
- **Görev:**
  - İlişkisel veriler için güvenilir veri yönetimi.
  - Kullanıcı bilgileri, etkinlik kategorileri, lokasyon ilişkileri gibi yapılandırılmış verilerin saklanması.

---

### **1.4. Chatbot Katmanı**
- **Teknoloji:** Rasa
- **Görev:**
  - Kullanıcılar ile doğal dilde etkileşim sağlamak.
  - Sıkça sorulan sorular, etkinlik önerileri veya kullanıcı rehberliği sunmak.
- **Entegrasyon:**
  - Backend API üzerinden kullanıcı sorgularını ElasticSearch ve veritabanlarına yönlendirmek.
  - Frontend (React) üzerinde bir widget olarak çalıştırılmak.

---

### **1.5. Hosting ve Dağıtım**
- **Vercel:** React tabanlı web uygulamasını host etmek.
- **Docker:** Backend (.NET) ve Rasa Chatbot’u containerize etmek.
- **Kubernetes:** Tüm container'ları yönetmek ve ölçeklendirmek.
- **CI/CD:** GitHub Actions veya Azure DevOps ile otomatik kod dağıtımı ve test süreçlerini sağlamak.

### **1.6. Recommendation System Etc.**
### **1.7. Mobil uygulama**
---

## **2. Örnek Mimari Akış**

1. **Kullanıcı İstekleri:**
   - React arayüzü üzerinden kullanıcı etkinlik veya lokasyon arama isteği başlatır.
2. **Backend İşlemleri:**
   - .NET API, ElasticSearch veya veritabanına sorgu gönderir.
   - Gerekirse Rasa botundan ek bağlam alır.
3. **Veritabanı Entegrasyonu:**
   - PostgreSQL (ilişkisel veriler) ve MongoDB (dinamik veriler) üzerinden veri getirilir.
   - ElasticSearch indekslerinden arama sonuçları döner.
4. **Sonuç Gösterimi:**
   - React frontend'i, sonuçları kullanıcıya dinamik olarak sunar.
5. **Bildirimler:**
   - Backend, kullanıcılara öneriler veya hatırlatıcılar için bildirim gönderir.

---

## **3. Teknoloji Stack (Detaylandırılmış)**

| **Katman**       | **Teknoloji**                   | **Görev**                                   |
|-------------------|---------------------------------|---------------------------------------------|
| **Frontend**      | React.js                       | Kullanıcı arayüzü                           |
| **Frontend Hosting** | Vercel                      | Statik ve dinamik dosya barındırma          |
| **Backend**       | .NET Core / .NET 7             | API yönetimi, veri işleme                   |
| **Search Engine** | ElasticSearch                  | Tam metin arama ve semantik arama           |
| **NoSQL DB**      | MongoDB                        | Dinamik JSON verilerin saklanması           |
| **SQL DB**        | PostgreSQL                     | İlişkisel verilerin yönetimi                |
| **Chatbot**       | Rasa                           | Kullanıcılarla doğal dil etkileşimi         |
| **Containerization** | Docker + Kubernetes        | Backend ve chatbot yönetimi                 |
| **CI/CD**         | GitHub Actions / Azure DevOps  | Otomatik test ve dağıtım süreçleri          |

---

## **4. Potansiyel Zorluklar ve Çözümler**

1. **ElasticSearch Performansı:**
   - Yoğun veri sorgularında optimize edilmiş indeksleme ve shard yapısı kullanın.
   - Önbellekleme (Redis) ile sık kullanılan sorguları hızlandırın.

2. **Veritabanı Entegrasyonu:**
   - PostgreSQL ve MongoDB arasında doğru kullanım dengesini kurun (ör. yapılandırılmış veriler PostgreSQL, JSON ve esnek veriler MongoDB’de saklanabilir).
   - Veritabanları arasında veri senkronizasyonu ihtiyacını minimal tutun.

3. **Chatbot Entegrasyonu:**
   - Rasa’nın API bağlantılarını backend ile iyi yapılandırın.
   - Bot’un yanıtlarını kullanıcının bağlamına göre ElasticSearch veya veritabanlarına yönlendirin.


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
