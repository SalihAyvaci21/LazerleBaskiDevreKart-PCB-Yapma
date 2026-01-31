# Lazer ve KiCad ile PCB Baskı Devre Nasıl Alınır?

Bu yazıda, **KiCad** kullanarak PCB tasarımı yapmayı ve bu tasarımı **lazer kazıma** yöntemiyle fiziksel bir baskı devreye dönüştürmeyi adım adım anlatıyorum. Süreç; tasarımdan lazer ayarlarına, kazımadan son kontrole kadar pratik ipuçlarıyla ele alınacak.

---

## 📌 İçindekiler

1. Genel Bakış ve Amaç
    
2. Gerekli Malzemeler ve Araçlar
    
3. Devrenin Kurulması ve KiCad ile Tasarım
    
4. KiCad’den Lazer İçin Çıktı Alma
    
5. Lazer Yazılımı ve Ayarları
    
6. Lazer ile PCB Kazıma ve Asitleme
    
7. Temizlik, Delme ve Lehimlemeye Hazırlık
    
8. Sık Yapılan Hatalar ve İpuçları
    
9. Sonuç ve Öneriler
    

---

## 1️⃣ Genel Bakış ve Amaç

Bu yöntemi özellikle **hızlı prototipleme**, **tek katmanlı PCB’ler** ve **atölye ortamında düşük maliyetli üretim** için tercih ediyorum. Kimyasal asit ile klasik ütü yöntemi yerine, lazer ile kazıma yapılması hem daha temiz hem de tekrarlanabilir sonuçlar veriyor.

![PCB Son Hali](Images/PCB_Son_Hali.gif)

---

## 2️⃣ Gerekli Malzemeler ve Araçlar

### Donanım

- Lazer kazıma makinesi (CO₂ veya diyot lazer) → _Bu projede CO₂ lazer kullandım_
    
- Bakır kaplı plaket (bakır plaka)
    
- Mat siyah sprey boya **(opsiyonel ama önerilir)**
    
- Mini matkap / PCB delme ucu → _Dremel kullandım_
    

### Yazılım

- **KiCad (v8 / v9)**
    
- **LaserCAD**
    

---

## 3️⃣ Devrenin Kurulması ve KiCad ile Tasarım

PCB tasarımına geçmeden önce, devreyi **breadboard üzerinde kurup çalıştığından emin olmak** büyük önem taşıyor. Bu sayede baskı devre aşamasında hatalı tasarımların önüne geçilmiş oluyor.

![Breadboard Çalışan Devre](Images/Breadboard_Devre.gif)

Çalışan devreyi referans alarak şematik çizimini yapıyoruz. ISIS/ARES kavramına aşina olanlar için bu aşama oldukça tanıdık olacaktır. Ben bu projede **KiCad** kullandım.

![KiCad Şematik](Images/Kicad_Schematic.png)

Ardından PCB Editor (ARES karşılığı) bölümüne geçerek yerleşimi ve yönlendirmeleri tamamlıyoruz.

![KiCad PCB](Images/Kicad_PCB.png)

⚠️ **Önemli Not:**  
PCB’nin alt yüzeyine kazıma yapılacağı için tasarımı **B.Cu (Bottom Copper)** katmanında çizmek ya da çıktı alırken **Mirror** işlemi uygulamak gerekiyor.

Ayrıca ilk denememde **0.2 mm yol kalınlığı** kullandım ancak 2–3 lehimleme işleminden sonra yolların kalkmaya başladığını gözlemledim. Bu nedenle:

- Yol kalınlığı: **1 mm**
    
- Clearance (yol boşluğu): **0.6 mm**
    

olarak güncelledim ve çok daha sağlam, kullanışlı bir PCB elde ettim.

---

## 4️⃣ KiCad’den Lazer İçin Çıktı Alma

### Adım Adım PDF Çıktı

1. PCB Editor → `File > Plot`
    
2. Format: **PDF**
    
3. Katmanlar:
    
    - `B.Cu (Negative)`
        
    - veya `F.Cu (Mirror + Negative)`
        

![Plot Ayarları](Images/Plot_Alma.png)

Ardından PDF dosyasını PNG formatına dönüştürüyoruz. Bu işlemi çevrimiçi araçlarla veya küçük bir Python scripti ile yapabilirsiniz.

Ben **Inkscape** kullanarak hem boyutlandırma yapıyor hem de PCB etrafındaki boşlukları net bir şekilde ayarlayıp PNG çıktısı alıyorum.

![PNG Görüntüsü](Images/PNG_Goruntusu.png)

---

## 5️⃣ Lazer Yazılımı ve Ayarları

### Örnek Lazer Ayarları (CO₂)

|Parametre|Değer|
|---|---|
|Güç|%70|
|Hız|250 mm/dk|

Lazer kesim hizmeti için **MakerAVM**’yi tercih ettim. Aynı gün içinde elden teslim aldım.

👉 Fiyat almak için:  
[https://makeravm.com/3d-baski-ve-lazer-kesim-aninda-fiyat-al/](https://makeravm.com/3d-baski-ve-lazer-kesim-aninda-fiyat-al/)

![Lazer Görüntüsü](Images/Lazer_Goruntusu.gif)

---

## 6️⃣ Lazer ile PCB Kazıma ve Asitleme

Bakır plakayı tamamen **mat siyah sprey boya** ile boyuyoruz. Boya kuruduktan sonra lazer kazıma işlemini başlatıyoruz.

![Lazer Çıktısı](Images/Lazer_Cıktısı.jpeg)

Kazıma tamamlandıktan sonra PCB’yi asit çözeltisine alıyoruz. Ben **1:1 oranında Tuz Ruhu ve Hidrojen Peroksit** karışımı kullandım.

⚠️ **GÜVENLİK UYARISI:**  
Bu karışım son derece tehlikelidir. Açık alanda veya iyi havalandırılan bir ortamda çalışılmalı, eldiven ve gözlük mutlaka kullanılmalıdır.

![Asitte Eritme](Images/Erime_Goruntusu.gif)

---

## 7️⃣ Temizlik, Delme ve Lehimlemeye Hazırlık

- Kalan boya ve oksitler temizlenir (_Ben zımpara kullandım_)
    
- Multimetre ile kısa devre kontrolü yapılır
    
- Delme işlemi (0.8–1 mm uç) → _0.8 mm uç ve Dremel kullandım_
    

![Zımpara Öncesi ve Sonrası](Images/Zimpara_Goruntusu.jpeg)

---

## 8️⃣ Sık Yapılan Hatalar ve İpuçları

❌ Mirror veya Negative almadan PDF çıkarmak  
❌ Çok ince yol ve clearance kullanmak  
❌ Lazer gücünü fazla açıp bakırı yakmak  
❌ PNG dosyasının LaserCAD’de açılmaması

➡️ **İpucu:** Dosya adında Türkçe karakter olmamasına dikkat edin. Sorun devam ederse PDF→PNG dönüştürme aracını değiştirin.

✅ İlk denemelerde küçük PCB ile test yap  
✅ Track genişliğini minimum 0.4–0.5 mm tut

---

## 9️⃣ Sonuç ve Öneriler

Bu yöntemle **hızlı, temiz ve tekrarlanabilir** PCB prototipleri üretmek mümkün. Seri üretim için uygun olmasa da AR-GE ve hobi projeleri için oldukça verimli bir yöntem.


---

## Hardware

Bu klasör içerisinde, deneme amaçlı kullandığım **LDR + NE555 tabanlı baskı devre** dosyaları bulunmaktadır.  
Bu devre ile ışık seviyesine bağlı olarak **bir servo motor (SG90) sürülebilir**.

Dosyalar şu şekilde kullanılabilir:

- **LDR ne555 acılan pencere.kicad_pro**  
  → Proje dosyasıdır, KiCad’i açar.

- **LDR ne555 acılan pencere.kicad_sch**  
  → Devrenin şematik (schematic) dosyasını açar.

- **LDR ne555 acılan pencere.kicad_pcb**  
  → PCB tasarım dosyasını açar.

- **LDR ne555 acılan pencere-F_Cu.pdf**  
  → PCB için aldığım PDF çıktı dosyasıdır.

- **LDR ne555 acılan pencere-F_Cu.png**  
  → Lazer kazıma/kesim işlemi için kullandığım PNG görüntüsüdür.

Bu tasarım **deneysel ve eğitim amaçlıdır**. İsteyenler devreyi inceleyebilir, değiştirebilir ve kendi projelerinde test amaçlı kullanabilir.

---

**Yazar:** Salih Tekin Ayvacı  
Elektrik – Elektronik Mühendisi

📩 Sorularınız için:  
📱 WhatsApp: 0530 733 30 13  
🔗 GitHub: [https://github.com/SalihAyvaci21](https://github.com/SalihAyvaci21)  
🔗 LinkedIn: [https://www.linkedin.com/in/salih-tekin-ayvaci/](https://www.linkedin.com/in/salih-tekin-ayvaci/)