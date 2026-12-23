# opencv-workshop-examples
## _1_ders.py
`cv2.imread` ile `"resim"` yolundan görüntü okumayı dener. Dosya bulunamazsa `np.zeros` ile 300x400 boyutunda, 3 kanallı (BGR) siyah bir görüntü oluşturur. Üzerine içi dolu turuncu bir dikdörtgen ve mavi bir çember çizer, görüntü boyutlarını terminale yazdırır ve sonucu pencerede gösterir.
## _2_ders.py
1.derste yaptığımız görüntü okuma ve bulunamazsa farklı bir görüntü oluşturma işini fonksiyon içinde yapar. Ayrı bir fonksiyonla kameradan görüntü okur. Kameradan gelen kareleri ölçeklendirir. Görüntüyü yatay eksende çevirip ayna görüntüsü oluşturur. 
## _3_ders.py
Görüntüden ROI(ilgi alanı) seçer ve yalnızca bu bölgeyi bulanıklaştırır. Resmi döndürür ve boşlukları doldurur. Bir fonksiyonla görüntüyü yakınlaştırır. Yaptığı işlemleri 4 ayrı karede tek seferde gösterir.
## _4_ders.py
NumPy ve OpenCV'de piksel toplama farkını terminalde gösterir. Kamera veya videodan canlı görüntü alıp üzerine yarı saydam filigran ekler. Saydamlığı ve parlaklığı ayarlar, kareyi  klasöre kaydeder ve `q` ile çıkar.
## _5_ders.py
Kamera veya videodan görüntü alıp kenarları yeşil renkte çıkararak orijinal karenin üzerine ekler. Sağ üste kırmızı `REC` göstergesi koyar ve 10 saniye boyunca `ciktilar/islenmis_video.mp4` olarak kaydeder (`q` ile erken bitirilebilir). Kayıt bitince dosya boyutunu MB cinsinden terminale yazar.
## _6_ders.py
Karanlık, düşük kontrastlı, normal ve parlak 4 adet gri tonlamalı örnek görüntü oluşturur. Her görüntünün histogram grafiğini çizer ve pozlama durumunu yorumlar. Hepsini tek pencerede gösterir.
## _7_ders.py
Kontrast artırma için histogram germe, histogram eşitleme ve CLAHE yöntemlerini düzgün ışıklı ve dengesiz ışıklı iki gri görüntüde histogramlarıyla birlikte karşılaştırır. Ayrıca renkli görüntüde doğrudan BGR kanallarını eşitlemenin renkleri bozduğunu, LAB uzayında yalnızca parlaklık (`L`) kanalına CLAHE uygulamanın renkleri koruduğunu yan yana gösterir.
## _8_ders.py
Kamera veya videodan canlı görüntü alıp gri tonlamaya çevirir. Kontrast yöntemini anlık değiştirir. Sol tarafta işlenmiş kareyi ve pozlama bilgilerini, sağ tarafta canlı histogram grafiğini yan yana gösterir (`q` veya pencereyi kapatarak çıkılır).
## _9_ders.py
Gri tonlamalı bir görüntüye iki farklı gürültü ekler; ardından ortalama, Gauss ve medyan filtrelerini uygulayıp PSNR (dB) puanına göre karşılaştırır ve sonuçları iki ayrı panelde yan yana gösterir.
## _10_ders.py
Kameradan (veya kamera açılmazsa yedek videodan) alınan görüntülere gerçek zamanlı gürültü temizleme filtreleri uygular ve orijinal görüntü, filtrelenmiş görüntü ile silinen farkı tek pencerede yan yana karşılaştırır.
## _11_ders.py
