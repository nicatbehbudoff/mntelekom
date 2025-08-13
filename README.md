# Hızlı Mağaza (Ücretsiz)

Bu basit siteyi **GitHub Pages** veya **Netlify** ile tamamen ücretsiz yayınlayabilirsiniz.

## 1) Düzenle
- `index.html` dosyasını açın.
- En üstteki **AYARLAR** bölümünde:
  - `SHOP_NAME` → mağaza adınız
  - `SHOP_PHONE` → WhatsApp numaranız (ör: 99450XXXXXXX, artı işareti olmadan)
  - `INSTAGRAM` → Instagram linkiniz
- `PRODUCTS` listesine ürün adlarını, fiyatı, açıklama ve görsel yolunu yazın.
- Görselleri `images/` klasörüne ekleyin ve ürünlerde `image: "images/dosya.png"` olarak kullanın.

## 2) Yayınla (GitHub Pages)
1. https://github.com adresine girip yeni bir repo oluşturun (ör: **my-shop**).
2. Bu klasörün içindeki dosyaları repo’ya yükleyin.
3. Repo ayarlarından **Pages** bölümüne girip “Deploy from a branch” → `main` ve `/ (root)` seçin.
4. Kaydedin; size bir `https://kullaniciadi.github.io/my-shop/` adresi verilecek.

## 3) Yayınla (Netlify)
1. https://app.netlify.com → “New site from Git”.
2. GitHub hesabınızı bağlayın, repo’yu seçin.
3. Build komutu boş, Publish directory `/` olacak.
4. Site birkaç saniyede yayınlanır.

## 4) Sipariş Akışı
- Müşteri ürün kartındaki **WhatsApp** butonuna tıklar.
- Size ürün adı ve fiyatıyla ön yazı gelir. Adres/teslimat/kargo bilgisini WhatsApp üzerinden alabilirsiniz.

## 5) İpucu
- Fiyatı “AZN” bırakın.
- Ürün sayısını artırmak için `PRODUCTS` dizisine yeni entry ekleyin.
- Kategori ihtiyacınız olursa aynı sayfada filtre eklenebilir.

Sorun yaşarsanız dosyaları tekrar yükleyin veya bana yazın.
