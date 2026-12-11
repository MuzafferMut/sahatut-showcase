# ⚽ SahaTUT — Pitch Reservation & Facility Management Platform

![Java 25](https://img.shields.io/badge/Java-25-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-Backend--First-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Status](https://img.shields.io/badge/Status-Pre--Launch-16A34A?style=flat-square) ![Source](https://img.shields.io/badge/Source-Private-334155?style=flat-square)

> 🇬🇧 **English** | 🇹🇷 [Türkçe açıklama için aşağı kaydırın](#-türkçe)

**SahaTUT** is a web platform connecting football pitch operators and players in one place—digitalizing pitch discovery, online slot reservations, and end-to-end facility operations.

> 🔒 **Privacy Notice:** Because SahaTUT is an actively developed commercial product preparing for launch, its source code, database schema, and internal business rules are kept private. Architecture walkthroughs and live local demos can be presented in detail during interviews.

---

<a id="demo-videos"></a>

## 🎬 Demo Video (Player Login & Online Booking Flow)

https://github.com/user-attachments/assets/8631e49e-bf58-433e-a928-70a443b1a242

---

## 🎯 Problem Solved & Field-Driven Development

Football pitch bookings are still largely handled over phone calls and manual notebooks or spreadsheets, leading to double bookings, forgotten deposits, and unutilized time slots.

SahaTUT was not designed purely on paper—it evolved through **on-site visits to facilities, direct discussions with facility owners and players, and continuous adaptation based on real-world feedback**.

---

## 🏗️ Architecture & Evolution

When I first started the project, I built the backend in PHP; however, as the scope grew, tangled code paths, security risks, and maintainability bottlenecks pushed me to rebuild from scratch. Following deeper research, I transitioned the system into a **backend-first, frontend-independent** architecture:

* **Backend-Centered Design (`Java 25` + `Spring Boot`):** All business logic, security checks, authorization, and data consistency are enforced strictly on the backend.
* **Decoupled Frontend Layer:** The frontend acts purely as a visualization client over backend processes, allowing future mobile apps or third-party integrations without altering core backend workflows.

---

## 🧩 Platform Capabilities & 3-Tier Architecture

| Portal | Target Audience | Key Capabilities |
| :--- | :--- | :--- |
| **1. Player Portal** | Players looking for pitches | Location/date/amenity filtering, interactive map discovery, instant hourly slot booking, active session/device control, live support, and automated confirmation notifications |
| **2. Facility Admin Panel** | Facility owners & staff | Live (`SSE`) reservation calendar, manual bookings & rescheduling, hourly/half-hour flexible slots & custom pricing, staff profile/PIN control, customer directory/blacklist, and audit logs |
| **3. Central HQ Panel** | Platform operators | Multi-facility & pitch network oversight, aggregate facility balance/ledger tracking, support ticket handling, and platform-wide audit monitoring |

### Technical Highlights (Summary)
* **Tech Stack:** Java 25, Spring Boot, Spring Data JPA, RESTful API, HTML5/CSS3, JavaScript, Alpine.js, Tailwind CSS, Bootstrap, Leaflet Maps.
* **Real-Time Updates (`SSE`):** Server-Sent Events push new reservations, cancellations, and support messages instantly without page reloads.
* **Conflict-Free Booking:** State validation logic preventing overlapping reservations on the same pitch and time slot.
* **Security & Role Isolation:** `JWT`-based active device/session tracking with remote logout, `BCrypt`-hashed facility staff PIN switching, and role-based access control (`RBAC`).
* **Auditable Activity Log:** Every booking, pitch, pricing, and staff action is recorded with actor and timestamp metadata.

---

## 🎬 Demo Video (Facility Admin & Manual Reservation Flow)

https://github.com/user-attachments/assets/787ee2fa-728f-4287-a70b-7cafc3f63b86

---

<a id="screenshots"></a>

## 📸 Screenshots / Ekran Görüntüleri

### 1. Player Experience, Notifications & Account Security / Oyuncu Deneyimi, Bildirimler & Hesap Güvenliği

| Reservation Confirmation Email (Sample) / Rezervasyon Onay E-Postası (Örnek) | Support Ticket System (User Page Sample) / Destek Talebi Sistemi (Kullanıcı Sayfası) |
| :---: | :---: |
| ![Reservation Confirmation Email](screenshots/01-rezervasyon-onay-maili.png) | ![Member Support Tickets](screenshots/02-uye-destek-talepleri.png) |
| **EN:** Bookings, cancellations, and updates trigger **interactive Email and SMS** notifications automatically (sample confirmation email above).<br><br>**TR:** Kullanıcıya rezervasyon, iptal ve süreç bilgilendirmeleri otomatik olarak **interaktif E-Posta ve SMS** ile iletilir (örnek onay e-postası). | **EN:** Built-in **support ticket module** enabling users and facilities to message the platform team directly (sample user view).<br><br>**TR:** Projede kullanıcıların ve tesislerin platform ekibiyle doğrudan iletişim kurabildiği **destek talebi modülü** bulunur (örnek kullanıcı sayfası). |

| Active Sessions & Device Security / Aktif Oturumlar & Cihaz Güvenliği |
| :---: |
| ![Active Sessions and Device Management](screenshots/03-uye-aktif-oturumlar.png) |
| **EN:** Account security module letting users inspect all linked devices/sessions and remotely terminate any unrecognized session with one click.<br><br>**TR:** Kullanıcıların hesaplarına bağlı tüm cihaz ve oturumları izleyebilmesi ve şüpheli durumlarda tek tıkla uzaktan oturum kapatabilmesi için geliştirilmiş hesap güvenliği modülüdür. |

---

### 2. Facility Admin Panel (Operations) / Tesis Admin Paneli (İşletme Yönetimi)

| Sample Reservation Detail / Örnek Rezervasyon Detay Ekranı | Facility Management / Tesis Yönetim Ekranı |
| :---: | :---: |
| ![Admin Reservation Detail](screenshots/04-admin-rezervasyon-detay.png) | ![Admin Facility Management](screenshots/05-admin-tesis-yonetimi.png) |
| **EN:** Sample reservation detail created on the facility calendar—inspect customer info, move pitch/slot, update status, or manage directory/blacklist.<br><br>**TR:** Tesis rezervasyon ekranında oluşturulmuş örnek rezervasyon detayı; müşteri bilgisi görme, taşıma, durum güncelleme ve rehber/kara liste işlemleri yapılır. | **EN:** End-to-end management of the facility profile, amenities, location data, and showcase cover/gallery images.<br><br>**TR:** Tesisin genel profilini, sunduğu imkanları, konum bilgilerini ve vitrin/kapak fotoğraflarını baştan sona detaylı yönettiği ekrandır. |

| Pitch Management / Saha Yönetim Ekranı | Detailed Pitch Settings / Saha Detaylı Ayarlar Ekranı |
| :---: | :---: |
| ![Pitches Overview](screenshots/06-admin-sahalar-genel.png) | ![Pitch Editing and Hourly Rules](screenshots/07-admin-saha-duzenle.png) |
| **EN:** Centralized management of all pitches at the facility—adding pitches and configuring type, surface, dimensions, capacity, and base pricing.<br><br>**TR:** Tesisteki tüm sahaların tek merkezden yönetildiği ekrandır; yeni saha ekleme, zemin, ölçü, kapasite ve taban ücret gibi ayarlar buradan kontrol edilir. | **EN:** Granular per-pitch settings for hourly/half-hour slots, maintenance blocks, and time-based custom pricing rules.<br><br>**TR:** Sahanın saatlik/yarım saatlik çalışma düzenini, müsaitlik kapatma işlemlerini ve saat dilimine özel fiyat kurallarını detaylı yapılandırma ekranıdır. |

| Facility History & Activity / Son İşlemler Ekranı | Staff Profiles Management / Personel Profilleri Ekranı |
| :---: | :---: |
| ![Recent Activity Log](screenshots/08-admin-son-islemler.png) | ![Staff Profiles Management](screenshots/09-admin-personel-yonetimi.png) |
| **EN:** Audit history allowing operators to review past bookings, edits, cancellations, pitch updates, and price changes with timestamps.<br><br>**TR:** Tesisin geçmişe dönük tüm rezervasyon, taşıma, iptal, saha ve fiyat değişikliklerini zaman damgasıyla izleyebildiği son işlemler ekranıdır. | **EN:** Built for multi-staff facilities to **track which staff member performed each operation**, control permissions, and manage staff profiles.<br><br>**TR:** Birden fazla çalışanın panel kullandığı tesislerde **hangi personelin hangi işlemi yaptığını takip edebilmek** ve personel profillerini düzenlemek için oluşturulmuştur. |

---

### 3. SahaTUT HQ (Central Platform) / SahaTUT HQ (Merkezi Yönetim)

| SahaTUT HQ Panel (Sample) / HQ Paneli (Örnek Ekran) |
| :---: |
| ![HQ Platform Kokpiti](screenshots/10-hq-platform-kokpiti.png) |
| **EN:** **SahaTUT HQ** is the top-level control tier coordinating the entire facility and pitch network—handling business approvals, balance/ledger tracking, support tickets, and platform-wide audit oversight *(sample HQ screen above)*.<br><br>**TR:** **SahaTUT HQ**, platform genelindeki tüm tesis ve saha ağının tek merkezden yönetildiği üst yönetim katmanıdır; işletme onayları, cari/bakiye takibi, destek talepleri ve sistem geneli operasyon denetimi HQ üzerinden yürütülür *(HQ panelden örnek ekran)*. |

---

## 🇹🇷 Türkçe

**SahaTUT**, halı saha işletmeleri ile oyuncuları tek çatı altında buluşturan; saha keşfi, online slot rezervasyonu ve tesis operasyon yönetimini dijitalleştiren web platformudur.

> 🔒 **Gizlilik Notu:** Halihazırda hayata geçirmek üzere geliştirmeye devam ettiğim ticari bir ürün olduğu için kaynak kodları, veritabanı şeması ve iç iş kuralları kapalı tutulmaktadır. Mülakatlarda mimari ve yerel canlı demo üzerinden detaylı sunum yapılabilir.
>
> [🎬 Demo Videolarına Git](#demo-videos) · [📸 Ekran Görüntülerine Git](#screenshots)

### 🎯 Çözdüğü Problem & Saha Odaklı Gelişim

Halı saha rezervasyonları çoğunlukla telefon trafiği ve manuel defter/Excel takibiyle yürütülüyor; bu da çakışan saatlere, unutulan kaporaya ve boş kalan saatlerin değerlendirilememesine yol açıyor.

SahaTUT masa başında hayal edilmiş bir proje değil; **tesisleri yerinde gözlemleyerek, tesis sahipleri ve oyuncularla birebir görüşüp gelen geri bildirimlere göre esnetilerek** şekillendirilmiş canlı bir ürün çalışmasıdır.

### 🏗️ Mimari & Gelişim Süreci

Projeye ilk başladığımda backend tarafında PHP ile ilerlemiştim; ancak kapsam büyüdükçe kodların iç içe geçmesi, güvenlik riskleri ve yönetilebilirlik sorunları nedeniyle yapıyı sıfırdan ele almaya karar verdim. Araştırmalarım sonucunda sistemi **backend merkezli ve frontend'den tamamen bağımsız** modern bir mimariye taşıdım:

* **Backend Merkezli Yapı (`Java 25` + `Spring Boot`):** İş kuralları, güvenlik kontrolleri, yetkilendirme ve veri tutarlılığı tamamen backend katmanında yönetilir.
* **Bağımsız Frontend Katmanı:** Frontend yalnızca backend süreçlerini görselleştirir. Bu ayrım sayesinde sistem ileride mobil uygulama veya farklı platformlara backend yapısını bozmadan kolayca entegre edilebilir.

### 🧩 Platform İmkanları & 3 Katmanlı Yapı

| Portal | Kime Hitap Eder? | Öne Çıkan İmkanlar |
| :--- | :--- | :--- |
| **1. Oyuncu Portalı** | Halı saha arayan kullanıcılar | Konum/tarih/özellik filtreleme, harita üzerinde tesis inceleme, anlık saatlik slot rezervasyonu, aktif cihaz/oturum yönetimi, canlı destek ve otomatik onay bildirimleri |
| **2. Tesis Admin Paneli** | Tesis sahipleri & personel | Canlı (`SSE`) rezervasyon takvimi, manuel rezervasyon/taşıma, saatlik/yarım saatlik esnek slot & fiyat ayarları, personel profil/PIN yönetimi, tesis rehberi/kara liste ve denetim geçmişi |
| **3. Merkez HQ Paneli** | Platform yönetimi | Çoklu tesis ve saha ağı izleme, toplam tesis bakiye/cari takibi, destek talepleri yönetimi ve platform geneli denetim kayıtları |

#### Öne Çıkan Teknik Detaylar (Özet)
* **Teknoloji Yığını:** Java 25, Spring Boot, Spring Data JPA, RESTful API, HTML5/CSS3, JavaScript, Alpine.js, Tailwind CSS, Bootstrap, Leaflet Harita.
* **Gerçek Zamanlı Bildirim (`SSE`):** Server-Sent Events ile yeni rezervasyon, iptal ve destek mesajlarının sayfa yenilemeden anlık iletilmesi.
* **Çakışma Korumalı Rezervasyon:** Aynı saha ve saat diliminde çift rezervasyonu engelleyen durum doğrulama mantığı.
* **Güvenlik & Yetki İzolasyonu:** `JWT` tabanlı aktif cihaz/oturum takibi ve uzaktan oturum kapatma, `BCrypt` şifreli tesis personel PIN sistemi ve rol bazlı (`RBAC`) erişim kontrolü.
* **İzlenebilir Denetim Günlüğü:** Yapılan her rezervasyon, saha, fiyat ve personel işleminin aktör ve zaman damgasıyla kaydedilmesi.
