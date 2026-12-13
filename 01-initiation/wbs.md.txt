# Work Breakdown Structure (WBS) — TaskFlow v1.0 (MVP)

Bu belge, **TaskFlow v1.0** projesinin Project Charter kapsamında belirlenen **8 haftalık (40 iş günü)** teslimat planını yönetilebilir iş paketlerine ayırmaktadır.

---

## 1. Hiyerarşik WBS Ağacı

    TaskFlow v1.0 (MVP) — [Toplam: 40 İş Günü]
    ├── 1.0 Proje Başlatma ve Planlama [4 Gün]
    │   ├── 1.1 Project Charter ve Kapsam Tanımı
    │   ├── 1.2 Paydaş Analizi ve RACI Matrisi
    │   └── 1.3 WBS ve Sprint Yol Haritası
    ├── 2.0 Analiz ve Sistem Tasarımı [6 Gün]
    │   ├── 2.1 Fonksiyonel Gereksinimler ve Product Backlog (User Stories)
    │   ├── 2.2 Sistem Mimarisi, Veritabanı Şeması ve REST API Sözleşmesi
    │   └── 2.3 Arayüz Tel Kafesleri (UI/UX Wireframes)
    ├── 3.0 Yazılım Geliştirme (Core MVP) [18 Gün]
    │   ├── 3.1 Kullanıcı Kaydı, Giriş ve Rol Bazlı Yetkilendirme (RBAC)
    │   ├── 3.2 Proje ve Görev (Task) CRUD Modülü
    │   ├── 3.3 Sürükle-Bırak Kanban Görev Panosu
    │   └── 3.4 Yönetici Özet ve Gecikme Raporlama Ekranı
    ├── 4.0 Kalite Güvence (QA) ve Test [8 Gün]
    │   ├── 4.1 Test Planı ve UAT Test Senaryolarının Hazırlanması
    │   ├── 4.2 Fonksiyonel, Entegrasyon ve REST API Testleri
    │   └── 4.3 Kullanıcı Kabul Testi (UAT) ve Hata Giderme (Bug Fix)
    └── 5.0 Canlıya Geçiş ve Kapanış [4 Gün]
        ├── 5.1 Docker Konteynerizasyon ve CI/CD Pipeline Kurulumu
        ├── 5.2 Canlı Ortama Alım (Production Release v1.0) ve Sürüm Notları
        └── 5.3 Sprint Retrospective ve Proje Kapanış Raporu

---

## 2. İş Paketleri ve Teslimat Tablosu (WBS Dictionary Özeti)

| WBS Kodu | Faz / İş Paketi | Somut Teslimat (Deliverable) | Sorumlu Rol | Tahmini Süre |
| :--- | :--- | :--- | :--- | :---: |
| **1.1** | Project Charter ve Kapsam Tanımı | Onaylı `project-charter.md` belgesi | Technical PM | 1 Gün |
| **1.2** | Paydaş Analizi ve RACI Matrisi | Paydaş kaydı ve RACI tablosu (`stakeholder-raci.md`) | Technical PM | 1 Gün |
| **1.3** | WBS ve Sprint Yol Haritası | İş kırılım yapısı ve GitHub Kanban panosu | Technical PM | 2 Gün |
| **2.1** | Gereksinim ve User Story Yazımı | Kabul kriterleri eklenmiş Product Backlog | Technical PM | 2 Gün |
| **2.2** | Veritabanı ve API Tasarımı | ER diyagramı, SQL tabloları ve OpenAPI/Swagger taslağı | Backend Geliştirici | 2 Gün |
| **2.3** | Arayüz Tel Kafesleri (Wireframes) | Login, Kanban panosu ve rapor ekranı taslakları | Frontend Geliştirici | 2 Gün |
| **3.1** | Kimlik Doğrulama ve Rol Yönetimi | JWT tabanlı giriş ve Admin/PM/Üye yetki kontrolleri | Backend Geliştirici | 4 Gün |
| **3.2** | Proje ve Görev (Task) Yönetimi | Görev oluşturma, atama, önceliklendirme ve filtreleme ekranları | Full-Stack Ekip | 6 Gün |
| **3.3** | Sürükle-Bırak Kanban Panosu | 5 sütunlu etkileşimli görev panosu ve durum güncelleme | Frontend Geliştirici | 5 Gün |
| **3.4** | Yönetici Özet Rapor Ekranı | Geciken ve tamamlanan görevleri gösteren dashboard | Full-Stack Ekip | 3 Gün |
| **4.1** | Test Senaryolarının Hazırlanması | UAT test senaryoları ve hata raporu şablonu | QA Uzmanı | 3 Gün |
| **4.2** | Fonksiyonel ve API Testleri | Postman API test koleksiyonu ve test yürütme sonuçları | QA Uzmanı | 3 Gün |
| **4.3** | UAT ve Hata Giderme | Kritik hatası sıfırlanmış UAT onay tutanağı | QA & Geliştirme Ekibi | 2 Gün |
| **5.1** | Docker ve CI/CD Kurulumu | Çalışan `Dockerfile`, `docker-compose.yml` ve otomatik test akışı | DevOps / Backend | 2 Gün |
| **5.2** | Canlıya Alım ve Sürüm Notları | Canlı sunucuda çalışan v1.0 sürümü ve `release-notes.md` | Technical PM & Ekip | 1 Gün |
| **5.3** | Retrospective ve Kapanış | Ders çıkarımları ve proje kapanış raporu | Technical PM | 1 Gün |
| — | **TOPLAM** | **TaskFlow v1.0 MVP Tam Teslimat** | **Tüm Ekip** | **40 İş Günü** |