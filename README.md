# 🛡️ Siber Ajan Eğitimi

HTML, CSS ve JavaScript ile yazılmış, **siber güvenlik temalı interaktif bir web oyunu**. Hacker temalı (koyu arka plan, yeşil neon renkler, Matrix yağmuru) arayüzüyle oyuncuya temel siber güvenlik becerilerini eğlenceli şekilde öğretir.

> Tek dosyadan oluşur, harici kütüphane veya kurulum gerektirmez.

## 🎮 Oyun Nasıl Oynanır?

Oyuncu **Çaylak** olarak başlar, 3 görevi sırayla tamamlayarak **Uzman** ve ardından **Ajan** rütbesine ulaşır. Üst kısımda oyuncu adı, puan ve rütbe canlı olarak görünür.

| # | Görev | Ne yapılır? | Puan |
|---|-------|-------------|------|
| 1 | **Kırılmaz Şifre** | Yeni bir şifre oluşturulur. Güç barı ve kontrol listesi (en az 8 karakter, büyük harf, küçük harf, rakam, özel karakter) anlık güncellenir. Şifre güçlendikçe tahmini kırılma süresi 1 saniyeden 100 yıla çıkar. | +100 |
| 2 | **Oltalama E-Posta Avı** | 3 e-posta incelenir (2 sahte, 1 gerçek okul duyurusu). Gönderici adresi, yazım hataları ve bağlantının gerçek adresi kontrol edilip "Güvenli" veya "Tuzak" seçilir. Doğru cevapta nedenini açıklayan bilgi kutusu çıkar, yanlışta ipucu verilir ve tekrar denenir. | her e-posta için +100 |
| 3 | **Sezar Şifreleme Çözücü** | Alfabede 1 harf ileri kaydırılmış gizli mesaj, "Alfabe kaydırma cetveli" yardımıyla çözülür. | +150 |

Tüm görevler bitince konfeti efektiyle birlikte oyuncunun adına özel **Resmi Siber Ajan Sertifikası** ve toplam puan gösterilir (en yüksek puan: **550**).

### Rütbeler

- **Çaylak:** başlangıç
- **Uzman:** 2. görev tamamlanınca
- **Ajan:** 3. görev tamamlanınca

## 🚀 Çalıştırma

Kurulum gerekmez:

1. Bu depoyu indir veya klonla:
   ```bash
   git clone https://github.com/KULLANICI_ADIN/siber-ajan.git
   ```
2. `index.html` dosyasını tarayıcında aç.

### GitHub Pages ile yayınlama

1. Depoda **Settings → Pages** bölümüne git.
2. **Source** olarak `main` dalını ve `/ (root)` klasörünü seç.
3. Birkaç dakika sonra oyun `https://KULLANICI_ADIN.github.io/siber-ajan/` adresinde yayında olur.

## 📁 Proje Yapısı

```
siber-ajan/
├── index.html   # HTML, CSS ve JavaScript (tüm oyun)
└── README.md
```

## 🛠️ Kullanılan Teknolojiler

- HTML5
- CSS3 (CSS değişkenleri, flexbox, animasyonlar)
- Vanilla JavaScript
- Canvas API (Matrix yağmuru ve konfeti efekti)

## 🔧 Özelleştirme

`index.html` içinde kolayca değiştirilebilecek bölümler:

- **E-postalar:** `mails` dizisine yeni örnekler eklenebilir.
- **Sezar kelimesi:** `WORD` sabiti değiştirilerek farklı bir gizli mesaj verilebilir.
- **Puanlar:** `addScore(...)` çağrılarındaki değerler değiştirilebilir.
- **Renkler:** `:root` içindeki CSS değişkenleri tema renklerini belirler.

## 📄 Lisans

İstediğin lisansı seçebilirsin (ör. MIT). Depoya bir `LICENSE` dosyası ekleyerek belirt.
