# Pixel World War — Dünya Piksel Fetih Haritası

Tüm dünya ülkelerinin `3060 × 1530` (4.68 milyon) piksele bölündüğü, Google girişi, 20 saniyelik boyama bekleme süresi ve fabrika ekonomisine sahip çok oyunculu piksel savaş oyunu.

## 1. GitHub'a Yükleme ve GitHub Pages'te Yayınlama

1. GitHub'da yeni bir repository oluşturun (ör. `pixel-world-war`).
2. Bu klasördeki dosyaları reponuza yükleyin:
   ```bash
   git init
   git add .
   git commit -m "Initial Pixel World War release"
   git branch -M main
   git remote add origin https://github.com/KULLANICI_ADIN/pixel-world-war.git
   git push -u origin main
   ```
3. GitHub reponuzda **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`** seçin.
4. Siteniz `https://KULLANICI_ADIN.github.io/pixel-world-war/` adresinde yayına girecektir.

## 2. Tek Sunucuda 100.000+ Eşzamanlı Oyuncu Kurulumu

`server/server.js` dosyası, yüksek eşzamanlılık için **uWebSockets.js** ve **6-byte ikili (binary) piksel paketleri** kullanır; güncellemeleri her 250ms'de bir toplu (batch) yayınlar.

Sunucuyu başlatmak için (Linux VPS, en az 8+ vCPU, 16GB+ RAM önerilir):
```bash
# 100k+ açık soket için Linux dosya limiti ve ağ ayarları
ulimit -n 250000
sudo sysctl -w net.core.somaxconn=65535

cd server
npm install
node server.js
```

## 3. Gerçek Google Girişi ve Ödeme Entegrasyonu
- **Google OAuth:** Google Cloud Console'dan aldığınız `Client ID`'yi `index.html` içine ekleyerek sunucudaki `auth` mesajına bağlayın.
- **Gerçek Para / Fabrika Satışı:** `server/server.js` içindeki `/api/webhook/payment` ucuna Stripe veya iyzico imza doğrulamasını ekleyin.
