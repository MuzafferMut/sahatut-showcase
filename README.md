# ⚽ SahaTUT — Halı Saha Rezervasyon & Tesis Yönetim Platformu

![Status](https://img.shields.io/badge/Durum-Yay%C4%B1na%20Haz%C4%B1rlanan%20Ticari%20%C3%9Cr%C3%BCn-16a34a?style=for-the-badge)
![Source](https://img.shields.io/badge/Kaynak%20Kod-Private%20(Gizli)-334155?style=for-the-badge)
![Backend](https://img.shields.io/badge/Java%2025%20%7C%20Spring%20Boot-Backend%20Merkezli%20Mimari-2563eb?style=for-the-badge)

**SahaTUT**, halı saha işletmeleri ile oyuncuları tek çatı altında buluşturan; saha keşfi, online slot rezervasyonu ve tesis operasyon yönetimini dijitalleştiren web platformudur.

> 🔒 **Gizlilik Notu:** Halihazırda hayata geçirmek üzere geliştirmeye devam ettiğim ticari bir ürün olduğu için kaynak kodları, veritabanı şeması ve iç iş kuralları kapalı tutulmaktadır. Mülakatlarda mimari ve yerel canlı demo üzerinden detaylı sunum yapılabilir.

---

> [!CAUTION]
> # 🔴 BURAYA 1. VİDEO EKLENECEK (Kullanıcı Girişi & Online Rezervasyon Akışı)
> ![BURAYA 1. VIDEO](https://img.shields.io/badge/BURAYA_KULLANICI_ONLINE_REZERVASYON_MP4_EKLENECEK-dc2626?style=for-the-badge)
>
> **Nasıl eklersin?** GitHub'da repoda yeni bir Issue açma kutusuna `github-ready/sahatut-demo-1.mp4` (`6.55 MB`) dosyasını sürükleyip bırak (Issue'yu göndermene gerek yok). Oluşan `https://github.com/user-attachments/assets/...` linkini kopyalayıp bu kutunun yerine yapıştır.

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

## 🎬 Demo Videosu (Tesis Paneli Akışı)

> [!CAUTION]
> # 🔴 BURAYA 2. VİDEO EKLENECEK (Tesis Paneli & Manuel Rezervasyon Oluşturma)
> ![BURAYA 2. VIDEO](https://img.shields.io/badge/BURAYA_TESIS_SAHIBI_MANUEL_REZERVASYON_MP4_EKLENECEK-dc2626?style=for-the-badge)
>
> **Nasıl eklersin?** GitHub'da Issue açma kutusuna `github-ready/sahatut-demo-2.mp4` (`5.65 MB`) dosyasını sürükleyip bırak ve oluşan `https://github.com/user-attachments/assets/...` linkini bu kutunun yerine yapıştır.

---

## 📸 Ekran Görüntüleri

> [!NOTE]
> Public vitrin repona yüklerken `github-ready/screenshots/` klasörünü bu `README.md` ile aynı dizine kopyalaman yeterlidir; aşağıdaki tüm görseller otomatik olarak görüntülenecektir.

### 1. Oyuncu Deneyimi, E-Posta & Hesap Güvenliği

| Otomatik Rezervasyon Onay E-Postası | Üye Profili & Canlı Destek Talepleri |
| :---: | :---: |
| ![Rezervasyon Onay Maili](screenshots/01-rezervasyon-onay-maili.png) | ![Üye Destek Talepleri](screenshots/02-uye-destek-talepleri.png) |
| Online rezervasyon sonrası saat, saha, kapora ve sahada ödenecek kalan tutar kırılımını ileten HTML bilgilendirme e-postası. | Oyuncu istatistikleri, yaklaşan maç özeti ve platform ekibiyle anlık mesajlaşma sunan destek talep merkezi. |

<details>
<summary><b>🔐 Aktif Oturumlar & Cihaz Güvenliği Ekranını Gör</b></summary>
<br>

![Aktif Oturumlar ve Cihaz Yönetimi](screenshots/03-uye-aktif-oturumlar.png)
*Kullanıcının hesabına bağlı cihazları, IP ve son aktiflik bilgisini görmesini ve tek tıkla uzaktan oturum kapatmasını sağlayan güvenlik ekranı.*

</details>

---

### 2. Tesis Admin Paneli (İşletme Yönetimi)

| Canlı Rezervasyon Takvimi & Detay Yönetimi | Tesis Profili & Vitrin Galerisi |
| :---: | :---: |
| ![Admin Rezervasyon Detayı](screenshots/04-admin-rezervasyon-detay.png) | ![Admin Tesis Yönetimi](screenshots/05-admin-tesis-yonetimi.png) |
| Canlı (`SSE`) senkronlu haftalık takvim üzerinde online/manuel rezervasyon detayı, rehbere/kara listeye ekleme, taşıma ve düzenleme aksiyonları. | Tesis genel bilgileri, sunulan hizmetler ve kapak fotoğrafı belirlenebilen çoklu görsel yönetimi. |

| Sahalar Genel Görünümü | Saha & 24 Saat Esnek Slot Özelleştirme |
| :---: | :---: |
| ![Sahalar Genel Görünüm](screenshots/06-admin-sahalar-genel.png) | ![Saha Düzenleme ve Saatler](screenshots/07-admin-saha-duzenle.png) |
| Tesisteki tüm sahaların (açık/kapalı, boyut, kapasite, taban ücret) tek ekranda yönetimi. | Tam/yarım saat formatı seçimi, saatlik müsaitlik açma/kapatma ve özel fiyat kuralları. |

| Denetim Geçmişi (Son İşlemler) | Personel Yönetimi & PIN Güvenliği |
| :---: | :---: |
| ![Son İşlemler](screenshots/08-admin-son-islemler.png) | ![Personel Yönetimi](screenshots/09-admin-personel-yonetimi.png) |
| Rezervasyon, saha ve fiyat değişikliklerini aktör ve zaman bilgisiyle takip eden filtrelenebilir işlem günlüğü. | Aynı tesis içinde yönetici/personel ayrımı ve `BCrypt` ile şifrelenmiş PIN tabanlı hızlı personel geçişi. |

---

### 3. SahaTUT HQ (Platform Yönetim Merkezi)

| HQ Platform Kokpiti |
| :---: |
| ![HQ Platform Kokpiti](screenshots/10-hq-platform-kokpiti.png) |
| Tüm tesis ve saha ağının, günlük online rezervasyonların, platform toplam tesis bakiyesinin, öncelikli destek taleplerinin ve canlı denetim kayıtlarının izlendiği merkezi yönetim ekranı. |
