# Event Planner System
**PROJE ÖN ANALİZ DOKÜMANI**

---

## Alper, Aras, Levent
2025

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

## İş Gereksinimleri
### **Proje Tanımı: AI Destekli Mekan Öneri Sistemi**

#### **1. Mekan Klasifikasyonu ve Değerlendirme Süreci**
- Mekanlar, **kullanıcı yorumları (review'lar) ve içerikleri** analiz edilerek belirli kategorilere ayrılacak.  
- Bu kategoriler, mekanın sunduğu deneyime göre belirlenebilir:  
  - **Sakin Ortamlar** (Kitap okumaya uygun, sessiz, huzurlu mekanlar)  
  - **Hareketli Ortamlar** (Eğlenceli, sosyal etkileşimi yüksek, board game vb. etkinlikler içeren mekanlar)  
- Review'ların içeriği incelenerek **mekanlara atanan özellikler** belirlenecek.  
  - Örneğin, bir mekan **"kafesi güzel"**, **"sessiz"**, **"içinde kitap okunabilir"** şeklinde etiketlenebilir.  

#### **2. Kullanıcı Geri Bildirim Analizi ve Öneri Mekanizması**
- Kullanıcıların **mekan hakkındaki olumlu ve olumsuz görüşleri** belirli başlıklar altında toplanacak.  
  - Beğenilen yönler: **"Geniş oturma alanı"**, **"Hızlı servis"**, **"Sıcak atmosfer"**  
  - Beğenilmeyen yönler: **"Yüksek ses seviyesi"**, **"Kötü kahve"**, **"Wi-Fi zayıf"**  
- **Beğeni ve şikayet analizi** sayesinde, mekanın **hangi kullanıcı tiplerine önerileceği ya da önerilmeyeceği** tespit edilecek.  

#### **3. AI Destekli Öneri Sistemi**
- **Topic Modeling & Similarity Approximation** kullanılarak:  
  - Kullanıcının tercihleri ile mekanlar arasındaki **benzerlik skoru hesaplanacak**.  
  - Kullanıcıya en uygun mekanlar önerilecek.  
- Kullanıcının **beğendiği mekanlarla ortak özelliklere sahip diğer mekanlar** belirlenerek öneri sunulacak.  

#### **4. Kullanıcı Verilerinin Toplanması ve İşlenmesi**
- **Kullanıcıdan beklenen kişisel bilgiler:**  
  - Yaş  
  - Tercih edilen aktiviteler  
  - Genel eğilimler ve ilgi alanları  
- Kullanıcının tercih ettiği **keyword'ler ile uyumlu mekanların bağlantısı** oluşturulacak.  
  - Örneğin: **"Sakin" kelimesi, "Kitap Okuma" ve "Kahve" ile ilişkilendirilebilir.**  

#### **5. AI Destekli Dinamik Öneri Süreci**
- Kullanıcı, sistemle bir **chat deneyimi** üzerinden etkileşime geçerek aktivite önerisi isteyebilir.  
  - Örneğin: **"Öğleden sonra yapacak bir aktivite arıyorum."**  
  - Sistem: **"Nasıl bir aktivite istersiniz? Sakin mi, enerjik mi?"**  
  - Kullanıcı seçimine göre uygun mekanlar **en yüksek benzerlik skoruna göre sıralanarak** sunulacak.  
- **İlk olarak 4-5 öneri** sunulacak, ardından “Tümünü Göster” seçeneğiyle daha fazla alternatif sunulabilir.  

#### **6. Kullanıcı Davranış Verisinin Takibi**
- Kullanıcının sistem içindeki tercihleri kayıt altına alınarak **gelecekteki öneri algoritmaları iyileştirilecek**.  
- Kullanıcı ilk kez platforma geldiğinde yeterli veri olmayacağı için, **yaptığı ilk sorguların kaydı tutulacak** ve zaman içinde öneriler kişiselleştirilecek.  

#### **Sonuç**
- AI destekli bu sistem, mekanların review analizleriyle akıllıca kategorize edilmesini sağlayacak.  
- Kullanıcılar için **kişiselleştirilmiş öneriler** oluşturulacak.  
- Kullanıcının **anlık isteklerine göre en uygun mekanlar sunulacak** ve zamanla öneri motoru daha iyi sonuçlar verecek.  

---
# **İş Gereksinimleri: Kişiselleştirilmiş Etkinlik ve Mekan Öneri Sistemi**

## **1. Proje Tanımı ve Amaç**
Bu sistem, kullanıcıların **"Ben dışarıda bir şeyler yapmak istiyorum ama ne yapacağımı bilmiyorum"** gibi ifadelerle belirttikleri talepleri analiz ederek **kişiselleştirilmiş etkinlik ve mekan önerileri sunmayı** hedefler. 

- Kullanıcı, **doğal dil işleme (NLP)** ile işlenecek bir şekilde etkinlik/mekan isteğini ifade edebilir.
- **Google Places API, Ticketmaster API, Facebook Events API, Yelp Fusion API gibi kaynaklardan** mekan ve etkinlik bilgileri alınarak öneri üretilecektir.
- Kullanıcıya, sadece bir mekan yerine **tam bir gün planı** sunma opsiyonu da sağlanacaktır.

---

## **2. Kullanıcı Türleri ve Etkileşim Senaryoları**
Sistem, farklı kullanıcı türlerine göre çalışacaktır.

| **Kullanıcı Türü**     | **Özellikler** |
|------------------------|---------------|
| **Anonim Kullanıcı**   | Konumunu paylaşmadan genel öneriler alabilir. |
| **Kayıtlı Kullanıcı**  | Geçmiş tercihlerine, beğenilerine ve konum geçmişine göre öneri alabilir. |
| **Premium Kullanıcı**  | Daha fazla detaylandırılmış öneriler alabilir (ör. restoran rezervasyonları, özel etkinlikler). |

### **Kullanıcıdan Gelebilecek Doğal Dil İstekleri**
- **Genel İstekler:** *"Dışarıda bir şeyler yapmak istiyorum."*
- **Belirli Aktivite Talepleri:** *"Eğlenceli bir şeyler yapmak istiyorum."*, *"Sakin bir kafede kitap okumak istiyorum."*
- **Konum Bazlı Talepler:** *"Şişli civarında açık hava etkinlikleri var mı?"*
- **Zaman Kısıtlamalı Talepler:** *"Bugün öğleden sonra ne yapabilirim?"*
- **Grup/Dinamik Talepler:** *"Arkadaşlarla vakit geçirmek istiyoruz, öneriniz var mı?"*
- **Hava Durumu Duyarlı Talepler:** *"Hava güzel, dışarıda bir şeyler yapalım!"*

---

## **3. Kullanıcı Verisi İşleme**
**Kullanıcıdan alınabilecek girdiler**:
- **Doğal Dil Girişi:** Kullanıcının yazdığı ifadeler NLP ile analiz edilecek.
- **Konum Bilgisi:** Kullanıcının mevcut konumu veya belirttiği lokasyon.
- **Geçmiş Davranışlar:** Daha önce seçtiği etkinlik türleri, ziyaret ettiği mekanlar.
- **İlgilendiği Kategoriler:** Eğlence, kültür-sanat, spor, doğa aktiviteleri, yemek vb.
- **Bütçe ve Özel Tercihler:** Ücretli/ücretsiz etkinlik tercihleri, rezervasyon gerekliliği.
- **Hava Durumu ve Mevsim Faktörü:** Açık hava etkinlikleri için önemli bir faktör.

---

## **4. Veri Kaynakları ve API Entegrasyonları**
Sistem, farklı kaynaklardan veri çekerek öneri yapacaktır.

| **Kaynak API**               | **Sağlanan Veriler** |
|------------------------------|---------------------|
| **Google Places API**        | Mekan puanları, yorumlar, kategori bilgileri |
| **Ticketmaster API**         | Konserler, tiyatrolar, büyük organizasyonlar |
| **Facebook Events API**      | Yerel ve özel etkinlikler |
| **Yelp Fusion API**          | Restoranlar, kafeler, eğlence mekanları |
| **Weather API**              | Hava durumu bazlı öneri geliştirmek için |

Öneri sistemi, **bu API’lerden gelen bilgileri kullanıcı sorguları ile eşleştirecektir**.

---

## **5. Öneri Sistemi Bileşenleri**
Öneri sistemimiz, **kişiselleştirilmiş sonuçlar üretmek için aşağıdaki bileşenlerden oluşacaktır**.

### **5.1. Doğal Dil İşleme (NLP) Bileşeni**
- **Intent Detection (Niyet Tespiti):** Kullanıcının ifadesinden yapmak istediği aktiviteyi çıkarır.
- **Entity Extraction (Varlık Çıkartma):** Kullanıcının belirttiği kategori, konum, zaman gibi bilgileri çeker.
- **Sentiment Analysis (Duygu Analizi):** Kullanıcının ilgisini veya keyif seviyesini belirlemeye yardımcı olur.

### **5.2. İçerik ve Kullanıcı Temelli Öneri Sistemi**
- **Content-Based Filtering:** Kullanıcının geçmiş tercihleriyle benzer etkinlikleri önerir.
- **Collaborative Filtering:** Benzer kullanıcıların tercihlerini analiz ederek öneriler sunar.
- **Hybrid Model (Hibrit Sistem):** NLP + Kullanıcı geçmişi + Dış mekan verisi kullanarak en iyi eşleşmeleri üretir.

### **5.3. Cosine Similarity ile Etkinlik Açıklama Eşleştirme**
- **TF-IDF, Word2Vec veya BERT kullanarak** kullanıcı sorgularını etkinlik açıklamaları ile eşleştirir.
- **Benzerlik Skoru** hesaplanarak en iyi eşleşmeler sıralanır.

---

## **6. Öneri Üretme ve Sonuçları Sıralama**
### **6.1. Kişiselleştirilmiş Öneri Üretme Süreci**
1. **Kullanıcıdan gelen doğal dil ifadesi işlenir.**
2. **API’lerden mekan ve etkinlik bilgileri çekilir.**
3. **Cosine Similarity hesaplanarak en alakalı açıklamalar seçilir.**
4. **Mekan puanları, yorumlar ve hava durumu faktörleri entegre edilir.**
5. **Sonuçlar, kullanıcıya uygun bir günlük plan şeklinde sıralanır.**

### **6.2. Kullanıcıya Sunulacak Çıktılar**
Örnek bir öneri:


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

### **1.6. Kullanıcı Tarifleri ve Öneri Sistemi için Kapsam**

- **1. Kullanıcı Tariflerinin İşlenmesi**

- **1.1. Kullanıcı Tariflerinin Anlamlandırılması**
- **Intent Detection (Niyet Tespiti):**
  - Kullanıcı ifadelerindeki amacın tespiti, örneğin `"Dans edebileceğim rahat bir yer arıyorum"` ifadesi → `intent: aktivite_arama`.
  - **Kullanılabilecek Modeller:** 
    - BERT (Bidirectional Encoder Representations from Transformers) 
    - HuggingFace Transformers
- **Entity Extraction (Varlık Çıkartma):**
  - Kullanıcı ifadelerinden anlamlı bilgiler çıkarılır, örneğin `"Dans edebileceğim rahat bir yer"` → `aktivite: dans`, `konfor: rahat`.
  - **Kullanılabilecek Araçlar:** 
    - spaCy
    - Custom Named Entity Recognition (NER)

- **1.2. NLP İş Akışı**
- **Girdi:** `"Çok sıkıldım, eğlenceli bir şeyler yapmak istiyorum."`

- **Adım 1:** Intent Detection:
  - **Sonuç:** `intent = eğlence_arayışı`
- **Adım 2:** Entity Extraction:
  - **Sonuç:** `{durum: sıkılma, hedef: eğlence}`
- **Adım 3:** Contextual Matching:
  - Veritabanındaki uygun kategorilerle eşleştirilir ve sonuçlar önerilir.

---

- **2. Cosine Similarity ile Metin Benzerliği**

- **2.1. Kullanım Alanı**
Kullanıcı sorguları ile etkinlik açıklamalarının metin tabanlı eşleştirilmesi için cosine similarity hesaplama yöntemi kullanılabilir.

- **2.2. Süreç**
1. **Vektörleştirme:**
   - Kullanıcı sorgusu ve etkinlik açıklamaları, TF-IDF veya Word Embeddings (BERT, Word2Vec, vb.) ile vektörleştirilir.
2. **Benzerlik Hesaplama:**
   - Kullanıcı sorgusu ile etkinlik açıklamaları arasında cosine similarity hesaplanır.
   - En yüksek skor alan etkinlikler kullanıcıya önerilir.

- **2.3. Örnek Akış**
- **Kullanıcı Girdisi:** `"Dans edebileceğim rahat bir yer arıyorum."`
- **Eşleşme:** `"Dans ve eğlence dolu bir gece kulübü."` → **Benzerlik Skoru: 0.85**

---

- **3. NLP ve Benzerlik Tabanlı Öneri Sistemi**

- **3.1. Öneri Sistemi Akışı**
1. **Kullanıcı Sorgusu:**
   - Kullanıcı serbest metin şeklinde bir tarif girer (örn. `"Eğlenceli bir şeyler yapmak istiyorum."`).
2. **NLP İşlemleri:**
   - Intent Detection ve Entity Extraction ile sorgu analiz edilir.
   - Örneğin, `"eğlence"` intenti ve `"dans"` aktivitesi tespit edilir.
3. **Benzerlik Hesaplama:**
   - TF-IDF veya embedding yöntemleriyle kullanıcı sorgusu ve etkinlik açıklamaları arasında cosine similarity hesaplanır.
4. **Sonuç Gösterimi:**
   - En alakalı sonuçlar, puanları ve yorumlarıyla birlikte kullanıcıya sunulur.

---

- **4. Kullanılacak Araçlar ve Teknolojiler**

| **Amaç**                   | **Araç/Kütüphane**                          |
|----------------------------|---------------------------------------------|
| Intent Detection           | BERT, HuggingFace Transformers             |
| Entity Extraction          | spaCy, Custom NER                          |
| Metin Vektörleştirme       | TF-IDF, Word2Vec, Sentence-BERT            |
| Benzerlik Hesaplama        | Cosine Similarity                           |
| Backend                    | .NET                                       |
| Frontend                   | React.js                                   |

---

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
   - ElasticSearch indekslerinden ilişkili olabilecek kelime önerileri gelir.
4. **Model İşleyişi:**
   - Burada üst seviyeden modelin işleyişi anlatılacak.
5. **Sonuç Gösterimi:**
   - React frontend'i, sonuçları kullanıcıya dinamik olarak sunar.
6. **Bildirimler:**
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
