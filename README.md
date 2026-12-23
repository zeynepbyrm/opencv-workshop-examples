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
Görseli gri tonlamada okur. Görseli bulamazsa bir test görseli üretir. Kenar bulmadan önce bulanıklaştırma yapılır. Kenar bulmadan önce neden bulanıklaştırma yapıldığını, Sobel ile yönlü türev (dikey/yatay kenar) hesabını ve Canny eşik değerlerinin sonucu nasıl değiştirdiğini 3 ayrı karşılaştırma penceresinde gösterir.
## _12_ders.py
Özellikle yandan ışık veya gölge düşen yazılı kağıt gibi sahnelerde kameradan (veya yedek videodan) alınan görüntüyü siyah-beyaza çevirirken sabit eşik, Otsu ve adaptif eşikleme yöntemlerini 2x2 pencerede canlı olarak karşılaştırır.
## _13_ders.py
`sorunlu_maske()` ile `380x300` boyutunda, içinde 5 siyah delik ve dikey bir çatlak, dışında ise 60 küçük beyaz gürültü lekesi bulunan beyaz bir dikdörtgen maske üretir. Maskede morfolojik işlemlerin etkisini 6 panelli (2x3) tek pencerede karşılaştırır.
## _14_ders.py
HSV aralığıyla hedef rengi ayırır (kırmızı gibi `H alt > H ust` sarmal aralıkları iki `inRange` birleştirerek destekler), elips çekirdekle `MORPH_OPEN` + `MORPH_CLOSE` uygular ve 4 panelde (kamera, ham maske, temiz maske, maskelenmiş görüntü) parça/delik sayısını gösterir.
## _15_ders.py
Siyah-beyaz bir maske içindeki beyaz bölgeleri tek tek nesne olarak ayırmayı, küçük gürültü noktalarını alan filtresiyle elemeyi ve kalan her nesnenin konumunu, boyutunu ve merkez noktasını çıkarmayı gösterir.
## _16_ders.py
Hareketli nesneleri kareler boyunca aynı kimlik numarasıyla (ID) takip eder, arkalarında yörünge izi çizer ve y=260 hizasındaki sarı sayım çizgisini aşağı ya da yukarı geçenleri yönüne göre bir kez sayar. MerkezIzleyici sınıfıyla eski ve yeni kutu merkezleri arasındaki mesafeye göre (en fazla 90 piksel) nesneleri eşleştirir ve kısa süre kaybolan nesnelerin kimliğini 15 kare korur; kaynak verilmezse yapay araç sahnesi üretir, sağ altta tespit maskesini gösterir ve q tuşuyla kapanırken toplam kimlik ile geçiş sayılarını terminale yazdırır.
## _17_ders.py
CustomTkinter ve OpenCV ile video veya kameradan canlı görüntü işleyen koyu temalı bir masaüstü arayüzü çalıştırır. Eşik, parlaklık, kontrast ve kare hızı kaydırıcılarla anlık ayarlanır; fareyle sol tıklayıp sağ tıkla kapatarak görüntü üzerinde yeşil ve kırmızı çokgen bölgeler (ROI) çizilir ve merkezleri bu bölgelerin içine düşen nesneler ayrı ayrı renklenip 20 karede bir rapor kutusuna yazılır. Ayrıca işlenmiş kareden PNG ekran görüntüsü veya MP4 video kaydı alır.
## _18_ders.py
Canlı kamera, seçilen resim veya yapay plaka sahnesi üzerinde yüzleri (Haar Cascade) ve plaka adaylarını (kenar, morfolojik kapama ve en-boy/doluluk oranı) bulup bulanıklaştırma, pikselleştirme ya da düz kapatma yöntemleriyle gizler; y ile yöntem değişir, i tespit kutularını açıp kapatır, s çıktıyı ciktilar klasörüne PNG olarak kaydeder.
## _19_ders.py
Su rengini alt bölgedeki HSV ortalaması ve standart sapmasından öğrenip ufuk çizgisi üstünü ve parlamaları eleyerek su üstündeki hedefleri tespit eder; 1, 2 ve 3 tuşlarıyla renk, MOG2 hareket ve ikisinin kesişimi arasında geçiş yapar, o ile su rengini yeniden öğrenir, u/j ile ufuk çizgisini kaydırır ve kaynak verilmezse yapay deniz sahnesinde çalışır.
## _20_ders.py
Su üstü hedef tespitini MerkezIzleyici takibi, yatay sapmaya göre yön komutu (SOLA DON, SAGA DON, ILERI GIT), kamera görüş açısından tahmini mesafe ve hız hesabı ile çokgen yasak bölge ihlal alarmıyla birleştirir; sonuçları HUD üzerinde gösterir ve her 10 karede bir ciktilar/telemetri.json dosyasına kaydeder.
## _21_ders.py
YOLOv8 (yolov8s.pt) ile kamera, video veya resim üzerinde trafik sınıflarını (yaya, bisiklet, otomobil, motosiklet, otobüs, kamyon, trafik lambası, dur tabelası) tespit eder; resim modunda farklı güven eşiklerini ve yolov8n.pt ile yolov8s.pt hızlarını kıyaslar, canlı modda +/- ile güven eşiğini ve t ile sınıf filtresini değiştirir.
## _22_ders.py
YOLOv8 ve ByteTrack (model.track) ile araçları (otomobil, motosiklet, otobüs, kamyon) kimlik numaraları ve yörünge izleriyle takip eder; sol ve sağ şerit poligonlarındaki anlık/toplam araç sayısıyla yoğunluk durumunu (AKICI, ORTA, YOGUN) hesaplar, a/z ile kare atlama sayısını ayarlar ve verileri ciktilar/trafik_analizi.json dosyasına yazar.
