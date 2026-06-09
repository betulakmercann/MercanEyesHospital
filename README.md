# Mercan Göz Hastanesi Web Sitesi

2025 yılında, web sitesi geliştirme konusunda henüz deneyimim yokken tasarladığım ilk web sitesi projesi.

Göz hastanesi için hazırlanmış statik web arayüzü (HTML/CSS/JS) ve randevu yönetimi için FastAPI + MySQL backend.

## İçerik

- `home.html` — Ana sayfa
- `randevu.html` — Randevu formu
- `app/` — FastAPI backend ve API route'ları
- `VTBETUL.sql` — Veritabanı şeması ve örnek veriler

## Kurulum

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

MySQL'de `project1` veritabanını oluşturup `VTBETUL.sql` dosyasını içe aktarın (veya `app/database.py` üzerinden tabloları oluşturun).

```bash
uvicorn main:app --reload
```

`home.html` dosyasını tarayıcıda açarak siteyi görüntüleyebilirsiniz.
