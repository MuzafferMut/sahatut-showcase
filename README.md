# ⚽ SahaTUT — Halı Saha Rezervasyon & Tesis Yönetim Platformu

![Java 25](https://img.shields.io/badge/Java-25-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-Backend_Merkezli-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Durum](https://img.shields.io/badge/Durum-Yay%C4%B1na_Haz%C4%B1rlan%C4%B1yor-16A34A?style=flat-square) ![Kaynak Kod](https://img.shields.io/badge/Kaynak_Kod-Private-334155?style=flat-square)

**SahaTUT**, halı saha işletmeleri ile oyuncuları tek çatı altında buluşturan; saha keşfi, online slot rezervasyonu ve tesis operasyon yönetimini dijitalleştiren web platformudur.

> 🔒 **Gizlilik Notu:** Halihazırda hayata geçirmek üzere geliştirmeye devam ettiğim ticari bir ürün olduğu için kaynak kodları, veritabanı şeması ve iç iş kuralları kapalı tutulmaktadır. Mülakatlarda mimari ve yerel canlı demo üzerinden detaylı sunum yapılabilir.

---

## 🎬 Demo Videosu (Oyuncu Girişi & Online Rezervasyon Akışı)

https://github.com/user-attachments/assets/8631e49e-bf58-433e-a928-70a443b1a242

---

## 🎯 Çözdüğü Problem & Saha Odaklı Gelişim

Halı saha rezervasyonları çoğunlukla telefon trafiği ve manuel defter/Excel takibiyle yürütülüyor; bu da çakışan saatlere, unutulan kaporaya ve boş kalan saatlerin değerlendirilememesine yol açıyor.

SahaTUT masa başında hayal edilmiş bir proje değil; **tesisleri yerinde gözlemleyerek, tesis sahipleri ve oyuncularla birebir görüşüp gelen geri bildirimlere göre esnetilerek** şekillendirilmiş canlı bir ürün çalışmasıdır.

---

## 🏗️ Mimari & Gelişim Süreci

Projeye ilk başladığımda backend tarafında PHP ile ilerlemiştim; ancak kapsam büyüdükçe kodların iç içe geçmesi, güvenlik riskleri ve yönetilebilirlik sorunları nedeniyle yapıyı sıfırdan ele almaya karar verdim. Araştırmalarım sonucunda sistemi **backend merkezli ve frontend'den tamamen bağımsız** modern bir mimariye taşıdım:

* **Backend Merkezli Yapı (`Java 25` + `Spring Boot`):** İş kuralları, güvenlik kontrolleri, yetkilendirme ve veri tutarlılığı tamamen backend katmanında yönetilir.
* **Bağımsız Frontend Katmanı:** Frontend yalnızca backend süreçlerini görselleştirir. Bu ayrım sayesinde sistem ileride mobil uygulama veya farklı platformlara backend yapısını bozmadan kolayca entegre edilebilir.

---

## 🧩 Platform İmkanları & 3 Katmanlı Yapı

| Portal | Kime Hitap Eder? | Öne Çıkan İmkanlar |
| :--- | :--- | :--- |
| **1. Oyuncu Portalı** | Halı saha arayan kullanıcılar | Konum/tarih/özellik filtreleme, harita üzerinde tesis inceleme, anlık saatlik slot rezervasyonu, aktif cihaz/oturum yönetimi, canlı destek ve otomatik onay e-postaları |
| **2. Tesis Admin Paneli** | Tesis sahipleri & personel | Canlı (`SSE`) rezervasyon takvimi, manuel rezervasyon/taşıma, saatlik/yarım saatlik esnek slot & fiyat ayarları, personel PIN yönetimi, tesis rehberi/kara liste ve denetim geçmişi |
| **3. Merkez HQ Paneli** | Platform yönetimi | Çoklu tesis ve saha ağı izleme, toplam tesis bakiye/cari takibi, destek talepleri yönetimi ve platform geneli denetim kayıtları |

### Öne Çıkan Teknik Detaylar (Özet)
* **Teknoloji Yığını:** Java 25, Spring Boot, Spring Data JPA, RESTful API, HTML5/CSS3, JavaScript, Alpine.js, Tailwind CSS, Bootstrap, Leaflet Harita.
* **Gerçek Zamanlı Bildirim (`SSE`):** Server-Sent Events ile yeni rezervasyon, iptal ve destek mesajlarının sayfa yenilemeden anlık iletilmesi.
* **Çakışma Korumalı Rezervasyon:** Aynı saha ve saat diliminde çift rezervasyonu engelleyen durum doğrulama mantığı.
* **Güvenlik & Yetki İzolasyonu:** `JWT` tabanlı aktif cihaz/oturum takibi ve uzaktan oturum kapatma, `BCrypt` şifreli tesis personel PIN sistemi ve rol bazlı (`RBAC`) erişim kontrolü.
* **İzlenebilir Denetim Günlüğü:** Yapılan her rezervasyon, saha, fiyat ve personel işleminin aktör ve zaman damgasıyla kaydedilmesi.

---

## 🎬 Demo Videosu (Tesis Paneli & Manuel Rezervasyon Akışı)

https://github.com/user-attachments/assets/787ee2fa-728f-4287-a70b-7cafc3f63b86

---

## 📸 Ekran Görüntüleri

### 1. Oyuncu Deneyimi, İnteraktif Bildirimler & Destek Sistemi

| 1. Rezervasyon Onay E-Postası Örneği | 2. Destek Talebi Sistemi (Kullanıcı Sayfası Örneği) |
| :---: | :---: |
| ![Rezervasyon Onay Maili](screenshots/01-rezervasyon-onay-maili.png) | ![Üye Destek Talepleri](screenshots/02-uye-destek-talepleri.png) |
| Kullanıcıya rezervasyon, iptal ve süreç bilgilendirmeleri otomatik olarak **interaktif E-Posta ve SMS** ile iletilir. Bu görsel, tarih, saat, saha ve ödeme kırılımını sunan örnek bir onay e-postasıdır. | Projede kullanıcıların ve tesislerin platform ekibiyle doğrudan iletişim kurabildiği dahili bir **destek talebi modülü** yer alır. Bu ekran, taleplerin açılıp takip edildiği örnek kullanıcı sayfasıdır. |

<details>
<summary><b>🔐 Ek Güvenlik Modülü: Aktif Oturumlar & Cihaz Yönetimi</b></summary>
<br>

![Aktif Oturumlar ve Cihaz Yönetimi](screenshots/03-uye-aktif-oturumlar.png)
*Kullanıcıların hesaplarına bağlı tüm cihaz ve oturumları izleyebilmesi, şüpheli durumlarda ise tek tıkla uzaktan oturum kapatabilmesi için geliştirilmiş hesap güvenliği modülüdür.*

</details>

---

### 2. Tesis Admin Paneli (İşletme & Operasyon Yönetimi)

| 3. Örnek Rezervasyon Detay Ekranı | 4. Tesis Yönetim Ekranı |
| :---: | :---: |
| ![Admin Rezervasyon Detayı](screenshots/04-admin-rezervasyon-detay.png) | ![Admin Tesis Yönetimi](screenshots/05-admin-tesis-yonetimi.png) |
| Tesis rezervasyon takviminde oluşturulmuş örnek bir rezervasyon detay ekranıdır. Yetkili buradan müşteri bilgilerine ulaşabilir, rezervasyonu başka saate/sahaya taşıyabilir, durum güncelleyebilir veya müşteriyi rehbere/kara listeye ekleyebilir. | Tesisin tüm kurumsal ve vitrin yönetimini detaylı şekilde yaptığı ekrandır. İşletme genel bilgileri, sunulan hizmetler, konum verileri ve oyunculara gösterilecek çoklu galeri/kapak fotoğrafları buradan yönetilir. |

| 5. Saha Yönetim Ekranı | 6. Saha Detaylı Ayarlar Ekranı |
| :---: | :---: |
| ![Sahalar Genel Görünüm](screenshots/06-admin-sahalar-genel.png) | ![Saha Düzenleme ve Saatler](screenshots/07-admin-saha-duzenle.png) |
| Tesis bünyesindeki tüm sahaların tek merkezden detaylı olarak yönetildiği ekrandır. Yeni saha ekleme, açık/kapalı saha tipi, zemin, ölçü, kapasite ve taban fiyat gibi temel yapılandırmalar buradan kontrol edilir. | Sahanın çalışma kurallarının ve fiyat politikasının saatlik hassasiyetle düzenlendiği detaylı ayar ekranıdır. Tam/yarım saat formatı, saatlik müsaitlik kapatma/bakım ve özel saat ücreti tanımlama gibi tüm detaylı yönetim burada yapılır. |

| 7. Tesis Geçmişi & Son İşlemler Ekranı | 8. Personel Profilleri Yönetim Ekranı |
| :---: | :---: |
| ![Son İşlemler](screenshots/08-admin-son-islemler.png) | ![Personel Yönetimi](screenshots/09-admin-personel-yonetimi.png) |
| Tesisin geriye dönük tüm operasyon geçmişini görüntüleyebildiği denetim ekranıdır. Oluşturulan, taşınan veya iptal edilen rezervasyonlar ile saha ve fiyat değişiklikleri zaman bilgisiyle şeffaf şekilde izlenir. | Birden fazla çalışanın ortak panel kullandığı tesislerde **hangi personelin hangi işlemi yaptığını takip edebilmek**, rol/yetki sınırlarını belirlemek ve personel profillerini düzenlemek için oluşturulmuş yönetim ekranıdır. |

---

### 3. SahaTUT HQ (Merkezi Platform Yönetimi)

| SahaTUT HQ Paneli (Örnek Ekran) |
| :---: |
| ![HQ Platform Kokpiti](screenshots/10-hq-platform-kokpiti.png) |
| **SahaTUT HQ**, platform genelindeki tüm tesis ve saha ağının tek merkezden yönetildiği üst yönetim katmanıdır. İşletme onayları, toplam tesis cari/bakiye takibi, kullanıcı ve tesis destek taleplerinin çözümü ile platform geneli operasyon denetimi HQ üzerinden yürütülür *(yukarıdaki görsel HQ panelden örnek bir ekrandır)*. |
