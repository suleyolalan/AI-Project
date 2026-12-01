# Kedi Tespit Modeli (YOLO11 ile Özel Model Eğitimi)

Stajımda kendi veri setimi hazırlayıp sıfırdan bir nesne tespit modeli eğittiğim proje. Model, fotoğraflardaki kedileri bulup sayıyor.

> Bu repoda yalnızca projenin açıklaması var. Kod; eğitilmiş model dosyasına, veri setine ve kendi bilgisayarıma özel dosya yollarına bağlı olduğu için başka bir bilgisayarda doğrudan çalışmıyor.

**Kullandıklarım:** Python, Roboflow, OpenCV, Ultralytics YOLO11n, Streamlit

## İzlediğim yol
1. **Veri seti:** 134 kedi fotoğrafını Roboflow'da tek tek etiketledim (tek sınıf: `CatDetection`) ve YOLO formatında dışa aktardım. Görselleri train/valid/test olarak 94 / 27 / 13 şeklinde ayırdım.

   ![Roboflow'da etiketleme](ekran-goruntuleri/roboflow-etiketleme.png)

2. **Veri çoğaltma (augmentation):** Veri az olduğu için her teknik için ayrı bir OpenCV scripti yazdım:
   - Gaussian blur (15x15)
   - Parlaklık (+50)
   - Kontrast (x1.5)
   - Gri tonlama
   - %2 tuz-biber gürültüsü
   - Yatay çevirme
   - 30° döndürme

   Örnek: yatay çevirme (solda orijinal, sağda çevrilmiş) ve parlaklık artırma (solda orijinal, sağda +50 parlaklık)

   ![Yatay çevirme](ekran-goruntuleri/augmentation-flip.webp)
   ![Parlaklık artırma](ekran-goruntuleri/augmentation-brightness.webp)

3. **Eğitim:** Önceden eğitilmiş `yolo11n.pt` modelini kendi veri setimle 50 epoch boyunca, 640 piksel görsel boyutuyla eğittim (transfer learning).
4. **Test ve arayüz:** Eğitilen modeli önce tek tek görsellerde denedim. Ardından Streamlit ile kullanıcının fotoğraf yükleyip "Tespit Yap" butonuna bastığında kedilerin kutu içine alındığı ve sayıldığı basit bir web arayüzü yaptım.

## Sonuç
50 epoch sonunda doğrulama setinde:

| Metrik | Değer |
|--------|-------|
| Precision | 0.83 |
| Recall | 0.68 |
| mAP@50 | 0.78 |
| mAP@50-95 | 0.49 |

Az sayıda görselle bile kabul edilebilir bir başarı elde ettim. Recall değerinin precision'dan düşük olması, modelin bulduğu kedilerde genellikle haklı olduğunu ama bazı kedileri (özellikle kısmen görünen veya küçük olanları) kaçırdığını gösteriyor. Daha fazla ve daha çeşitli veriyle bunun iyileşeceğini düşünüyorum.

Bu model daha sonra [Kedi-Tespit-Web](https://github.com/suleyolalan/Kedi-Tespit-Web) projesinde kullanıldı.
