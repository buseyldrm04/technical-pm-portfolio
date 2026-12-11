# Stakeholder Analysis & RACI Matrix — TaskFlow

## 1. Paydaş Kayıt Listesi (Stakeholder Register)

| Paydaş / Rol | Kategori | Projedeki Beklentisi | Güç / İlgi Düzeyi | İletişim Sıklığı |
| :--- | :--- | :--- | :--- | :--- |
| **Ürün ve Teknoloji Direktörü** (Proje Sponsoru) | İç Paydaş (Yönetim) | Projenin 8 haftalık bütçe ve takvim içinde canlıya alınması | Yüksek Güç / Yüksek İlgi | Haftalık Yönetici Özeti |
| **Busenur Yıldırım** (Technical Project Manager) | İç Paydaş (Proje Ekibi) | Sprintlerin planlanması, engellerin kaldırılması ve kapsam kontrolü | Yüksek Güç / Yüksek İlgi | Günlük (Daily Stand-up) |
| **Backend & Frontend Geliştiriciler** | İç Paydaş (Geliştirme) | Net yazılmış User Story'ler ve değişmeyen sprint kapsamı | Orta Güç / Yüksek İlgi | Günlük (Daily Stand-up) |
| **QA / Test Mühendisi** | İç Paydaş (Kalite) | Kabul kriterlerinin (Acceptance Criteria) net olması ve yeterli test süresi | Orta Güç / Yüksek İlgi | Günlük & Sprint Sonu |
| **Pilot Ekip Liderleri ve Son Kullanıcılar** | İç/Dış Kullanıcı | Hızlı, sade arayüz ve görev takibinde zaman tasarrufu | Düşük Güç / Yüksek İlgi | 2 Haftada Bir (Sprint Review) |

---

## 2. RACI Sorumluluk Matrisi

* **R (Responsible):** Görevi uygulayan / hazırlayan
* **A (Accountable):** Nihai onay veren ve sonuçtan tek sorumlu olan kişi
* **C (Consulted):** Süreçte görüşü ve teknik uzmanlığı alınan kişi
* **I (Informed):** Süreç çıktısı hakkında bilgilendirilen kişi

| Proje Aktivitesi / Teslimat | Sponsor | Technical PM | Geliştirme Ekibi | QA Uzmanı | Pilot Kullanıcılar |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Project Charter ve Kapsam Onayı** | **A** | **R** | C | I | I |
| **Product Backlog ve User Story Yazımı** | I | **A / R** | C | C | C |
| **Sistem Mimarisi ve Veritabanı Tasarımı** | I | **A** | **R** | C | I |
| **Sprint Planlama ve Görev Dağılımı** | I | **A** | **R** | **R** | I |
| **Yazılım Geliştirme ve Kod İnceleme (PR)** | I | I | **A / R** | C | I |
| **Test Senaryoları ve QA Doğrulaması** | I | **A** | C | **R** | I |
| **Kullanıcı Kabul Testi (UAT) Onayı** | **A** | **R** | I | C | **R** |
| **Canlı Ortama Geçiş (Release v1.0)** | **A** | **R** | **R** | C | I |

---

## 3. İletişim Planı Özeti
* **Daily Stand-up (Her gün, 15 dk):** PM, Geliştiriciler ve QA katılımıyla dünkü işler, bugünkü plan ve engeller konuşulur.
* **Sprint Review / Demo (2 haftada bir, 45 dk):** Tamamlanan özellikler Sponsor ve Pilot Kullanıcılara canlı gösterilir.
* **Haftalık Durum Raporu (Her Cuma):** Bütçe, takvim, tamamlanan görev oranı ve açık riskler Sponsora e-posta ile iletilir.