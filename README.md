# Yol Masrafı

Türkiye'de iki yer arasındaki sürüş mesafesini, yaklaşık süreyi ve yakıt masrafını hesaplayan Türkçe, statik web uygulaması.

## Kullanım

1. Başlangıç ve varış yerini girin (ör. “Kadıköy, İstanbul” ve “İzmir”).
2. Aracın 100 km'deki yakıt tüketimini ve güncel litre fiyatını yazın.
3. Yakıt türünü ve tek yön / gidiş-dönüş seçeneğini belirleyip rotayı hesaplayın.

Uygulama konum adlarını Nominatim ile koordinata çevirir; sürüş rotası, mesafe ve yaklaşık süreyi OSRM üzerinden alır. Harita Leaflet ve OpenStreetMap kullanır. Maliyet hesabı tarayıcıda yapılır. Sunucu, API anahtarı veya derleme adımı gerekmez.

## Veri ve gizlilik

Rota sorgusunda girilen başlangıç ve varış yerleri Nominatim'e, koordinatlar OSRM'ye gönderilir. Harita döşemeleri OpenStreetMap'ten yüklenir. Yakıt tercihi, tüketim, fiyat ve yolculuk türü tarayıcıda saklanabilir; yer adları saklanmaz. Ayrıntılar için [Gizlilik ve veri kullanımı](privacy.html) sayfasına bakın.

Yakıt fiyatı değişken olduğu için otomatik olarak sabit bir değere bağlanmaz; kullanıcı güncel litre fiyatını girer. Sonuçlar tahminidir ve gerçek rota, trafik, tüketim ve fiyatlarla değişebilir.

## Proje yapısı

- `index.html`: rota hesaplama uygulaması
- `privacy.html`: gizlilik açıklaması
