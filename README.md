# Biletin Bende — Yaz Festivali & Konser Rehberi (Konsept Arayüz)

**Biletin Bende**, temel **HTML5** ve **CSS3** becerilerini pekiştirmek amacıyla sıfırdan kurgulanmış **hayali (konsept)** bir konser ve yaz festivali rehberi arayüzüdür. 

> **Not:** Bu proje gerçek bir biletleme platformu değildir; eğitim ve arayüz geliştirme (frontend) pratiği amacıyla statik olarak tasarlanmıştır.

##  Tasarım & Öne Çıkan Bölümler
* **Üst Menü & Karşılama Alanı (Hero):** Canlı turkuaz (`#06b6d4`), sıcak pembe (`#ec4899`) ve limon sarısı (`#facc15`) renk paletiyle oluşturulmuş yaz festivali teması.
* **Yaklaşan Etkinlik Kartları:** Muğla/Fethiye, Mersin/Yenişehir ve İzmir/Bornova duraklarını içeren Flexbox tabanlı kart yapısı.
* **Sahne Alacak Sanatçılar:** Şehirlere göre gruplanmış sanatçı kadroları ve dairesel portre yerleşimleri (`object-fit: cover`).
* **Sahne Programı Tablosu:** Tarih, saat ve sahne bilgilerini listeleyen düzenli HTML tablosu.
* **Festival Rehberi & Ön Rezervasyon Formu:** Kullanıcı dostu bilgi kutuları ve HTML form elemanları (`input`, `select`, `label`).

##  Kullanılan Teknolojiler
* **HTML5** (Semantik sayfa yapısı, tablolar ve formlar)
* **CSS3** (Flexbox yerleşimi, `:root` renk değişkenleri, responsive kart düzeni)

##  Gelecek Planları (Geliştirme Aşaması)
* [ ] JavaScript ile dinamik bilet adedi ve toplam tutar hesaplama
* [ ] Şehre ve sanatçıya göre etkinlik filtreleme
* [ ] Form gönderimi sonrası interaktif rezervasyon onay ekranı
