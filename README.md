<div align="center">

# 🏎️ MindDrift

**Üretken Yapay Zeka ile Çalışan 3D Tahmin Oyunu**

Klasik arcade sürüş mekaniklerini modern üretken yapay zeka ile birleştiren, web tabanlı etkileşimli bir simülasyon.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

</div>

---

## 📖 Hakkında

MindDrift, kullanıcının aklından bir nesne tutması ve 3D bir dünyada araba sürerek yapay zekanın sorularını cevaplaması üzerine kurulu bir tahmin oyunudur. Kullanıcı, pist üzerindeki karar bölgelerinden geçerek arabayı yönlendirir ve her soruya **Evet / Hayır / Kısmen** şeklinde cevap verir.

Oyunun sonunda yapay zeka, verilen cevapları analiz ederek nesneyi tahmin eder ve tahmin ettiği nesneyi **anlık olarak Three.js koduyla yazıp** 3D bir sahne hâlinde render eder.

---

## ✨ Özellikler

- **Sürüş ile cevaplama** — Soruları klavyeyle değil, arabayı yönlendirerek cevaplarsınız.
- **Canlı 3D üretim** — Yapay zeka, tahmin ettiği nesnenin Three.js kodunu çalışma anında üretir ve sahneyi render eder.
- **Uyarlanabilir sorular** — Tahmin yanlışsa, yapay zeka mevcut cevaplara göre 5 yeni soru üretir.
- **Önbellekleme (cache)** — Doğru bilinen tahminler veritabanına kaydedilir; aynı cevap kümesi tekrar gelirse sonuç anında önbellekten döner.
- **Fizik motoru** — Araç kontrolleri ve çevre, gerçekçi bir sürüş hissi için fizik tabanlı çalışır.

---

## 🎮 Kontroller

| Tuş | Anlamı |
| --- | --- |
| `A` / `←` | HAYIR (sola yönlen) |
| `D` / `→` | EVET (sağa yönlen) |
| Ortada kal | KISMEN |

---

## ⚙️ Nasıl Çalışır?

1. Oyun başladığında backend, sabit 15 soruluk seti döner (`/start-game`).
2. Kullanıcı pisti sürerek her soruyu cevaplar; cevaplar toplanır.
3. 15 cevap tamamlanınca tahmin istenir (`/predict`):
   - Önce önbellek kontrol edilir.
   - Önbellekte yoksa Gemini modeli hem nesneyi tahmin eder hem de onu çizen Three.js kodunu üretir.
4. Tahmin yanlışsa, mevcut cevaplara dayalı 5 ek soru üretilir (`/continue-game`).
5. Tahmin doğruysa kayıt kalıcı olarak önbelleğe işlenir (`/confirm-success`).

---

## 🧱 Teknoloji Yığını

**Frontend**
- Vanilla JavaScript (ES Modules, import map — build adımı yok)
- [Three.js](https://threejs.org/) — 3D render
- [cannon-es](https://github.com/pmndrs/cannon-es) — fizik motoru
- HTML & CSS

**Backend**
- [FastAPI](https://fastapi.tiangolo.com/) + [Uvicorn](https://www.uvicorn.org/)
- [Google Generative AI](https://ai.google.dev/) — `gemini-2.5-flash`
- python-dotenv — ortam değişkenleri
- Tahminler için yerel veritabanı tabanlı önbellek

---

## 📁 Proje Yapısı

```
MindDrift/
├── backend/
│   ├── main.py              # FastAPI uygulaması ve endpoint'ler
│   ├── ai_manager.py        # Gemini ile tahmin ve 3D kod üretimi
│   ├── db_manager.py        # Önbellek / veritabanı işlemleri
│   ├── questions_data.py    # Sabit 15 soru
│   ├── generated_pages/     # Üretilen 3D sahneler (HTML)
│   └── requirements.txt
└── frontend/
    ├── index.html
    ├── style.css
    └── js/
        ├── main.js          # Oyun döngüsü ve UI
        ├── scene.js         # 3D sahne, ışıklandırma, çevre
        ├── car_controls.js  # Araç kontrolleri
        ├── api_client.js    # Backend ile iletişim
        └── audio_manager.js # Ses ve müzik
```

---

## 🚀 Kurulum

### Gereksinimler
- Python 3.10+
- Bir [Google Gemini API anahtarı](https://aistudio.google.com/app/apikey)

### 1. Depoyu klonlayın

```bash
git clone https://github.com/numanarif0/MindDrift.git
cd MindDrift
```

### 2. Backend

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

`backend` klasöründe bir `.env` dosyası oluşturun:

```env
GEMINI_API_KEY=buraya_api_anahtarinizi_yazin
```

Sunucuyu başlatın:

```bash
uvicorn main:app --reload
```

Backend varsayılan olarak `http://localhost:8000` üzerinde çalışır.

### 3. Frontend

Frontend statik ES modülleri kullandığı için bir HTTP sunucusu üzerinden sunulmalıdır (dosyayı doğrudan açmak çalışmaz):

```bash
cd frontend
python -m http.server 5500
```

Ardından tarayıcıdan `http://localhost:5500` adresine gidin. (VS Code kullanıyorsanız **Live Server** eklentisi de uygundur.)

> **Not:** Backend `http://localhost:8000` üzerinde çalışıyor olmalıdır; aksi halde tahmin ve sahne üretimi çalışmaz.

---

## 📬 İletişim

- **E-posta:** numanarifdeniz@gmail.com
- **GitHub:** [github.com/numanarif0](https://github.com/numanarif0)
- **LinkedIn:** [linkedin.com/in/numanarifdeniz](https://linkedin.com/in/numanarifdeniz)
