\# Proje Süreç Günlüğü



\## 1. Giriş: Proje Konusu ve Veri Setinin Belirlenmesi

\- \*\*Tarih:\*\* 18.05.2026

\- \*\*Ne Yaptım?:\*\* Dönem sonu yapay zeka projem için bilgisayarlı görü (computer vision) alanında bir görüntü classification (sınıflandırma) problemi üzerinde çalışmaya karar verdim. Projede kullanılacak veri setini yerel dizine indirerek `train` (eğitim) ve `val` (doğrulama) klasörleri altında organize ettim.

\- \*\*Hangi AI Aracını / Kaynağı Kullandım?:\*\* Veri setinin bilgisayardaki klasör yapısını (eğitim ve doğrulama oranlarına göre) hızlıca bölmek amacıyla ChatGPT'den bir Python betiği (script) desteği aldım.

\- \*\*Karşılaştığım Sorun ve Nasıl Çözdüm?:\*\* Görsellerin ham boyutlarının birbirinden farklı olduğunu fark ettim. Bu sorunu çözmek için sonraki aşamalarda model girişine uygun olacak şekilde sabit bir boyutlandırma yapmaya karar verdim.

\- \*\*Bir Sonraing Adım:\*\* Veri ön işleme ve veri çoğaltma (data augmentation) kodlarını yazmak.



\## 2. Giriş: Veri Ön İşleme ve Data Augmentation

\- \*\*Tarih:\*\* 19.05.2026

\- \*\*Ne Yaptım?:\*\* Keras kütüphanesinin `ImageDataGenerator` sınıfını kullanarak görüntüleri modele hazır hale getirdim. Modelin ezberlemesini (overfitting) önlemek amacıyla görüntülere rastgele döndürme, kaydırma, kırpma ve yakınlaştırma gibi veri çoğaltma (augmentation) tekniklerini uyguladım.

\- \*\*Hangi AI Aracını / Kaynağı Kullandım?:\*\* Keras dökümantasyonundaki `ImageDataGenerator` parametrelerini ve en ideal veri artırma oranlarını belirlemek için Claude 3.5 Sonnet mimarisinden yararlandım.

\- \*\*Karşılaştığım Sorun ve Nasıl Çözdüm?:\*\* Kod ilk çalıştığında görseller okunurken piksel değerlerinin normalize edilmediğini fark ettim. `ImageDataGenerator` içerisine `rescale=1./255` parametresini ekleyerek pikselleri 0-1 arasına sıkıştırdım. Kod çıktısında eğitim için 2936, doğrulama için 734 görsel başarıyla yüklendi.

\- \*\*Bir Sonraki Adım:\*\* Transfer öğrenmesi mimarisini seçmek ve derin öğrenme modelini kurmak.



\## 3. Giriş: Model Mimarisinin Kurulması ve Transfer Öğrenmesi

\- \*\*Tarih:\*\* 20.05.2026

\- \*\*Ne Yaptım?:\*\* Sıfırdan bir CNN modeli eğitmek yerine, ImageNet veri setiyle önceden eğitilmiş güçlü bir mimari olan `EfficientNetB0` modelini taban (backbone) olarak kullanmaya karar verdim (Transfer Learning). Bu modelin temel ağırlıklarını dondurdum ve üzerine kendi problemime özel sınıflandırma katmanlarını ekledim.

\- \*\*Hangi AI Aracını / Kaynağı Kullandım?:\*\* Keras Applications kütüphanesindeki `EfficientNetB0` mimarisinin giriş ve çıkış parametrelerini ayarlarken TensorFlow geliştirici kılavuzundan faydalanım.

\- \*\*Karşılaştığım Sorun ve Nasıl Çözdüm?:\*\* Kodu yerel Windows bilgisayarımda çalıştırdığımda \*"WARNING:tensorflow:TensorFlow GPU support is not available on native Windows for TensorFlow >= 2.11"\* uyarısını aldım. Bilgisayarımda NVIDIA GPU bulunmasına rağmen TensorFlow'un yeni sürümleri Windows'ta doğrudan GPU desteklemediği için eğitimi CPU üzerinde (işlemciyle) çalıştırmak zorunda kaldım.

\- \*\*Bir Sonraki Adım:\*\* Modeli derlemek ve eğitimi başlatmak.



\## 4. Giriş: Modelin Derlenmesi ve Eğitilmesi

\- \*\*Tarih:\*\* 21.05.2026

\- \*\*Ne Yaptım?:\*\* Hazırladığım transfer öğrenmesi modelini `Adam` optimizasyon algoritması ve probleme uygun kayıp (loss) fonksiyonu ile derledim. Modeli `fit` fonksiyonunu kullanarak 5 epoch (dönem) boyunca eğitime aldım.

\- \*\*Hangi AI Aracını / Kaynağı Kullandım?:\*\* Eğitim adımlarının (steps\_per\_epoch) veri boyutuna göre otomatik ayarlanması konusunda StackOverflow platformundaki hazır örnekleri inceledim.

\- \*\*Karşılaştığım Sorun ve Nasıl Çözdüm?:\*\* Eğitim CPU üzerinde çalıştığı için her bir epoch'un tamamlanması çok uzun sürüyordu. Zaman kısıtından ve donanım yetersizliğinden dolayı ilk aşamada epoch sayısını 5 ile sınırlandırarak modelin temel bir başarı seviyesine ulaşmasını sağladım.

\- \*\*Bir Sonraki Adım:\*\* Eğitim sonuçlarını analiz etmek ve görselleştirmek.



\## 5. Giriş: Sonuçların Görselleştirilmesi ve Raporlama

\- \*\*Tarih:\*\* 23.05.2026

\- \*\*Ne Yaptım?:\*\* Eğitim sürecinde elde edilen doğruluğu (accuracy) ve kaybı (loss) hem eğitim hem de doğrulama setleri için `matplotlib.pyplot` kütüphanesi kullanarak grafik haline getirdim. Bu grafikleri `egitim\_sonuclari.png` adıyla yerel dizine kaydettim. Projenin teslimi için README ve süreç günlüğü dosyalarını tamamladım.

\- \*\*Hangi AI Aracını / Kaynağı Kullandım?:\*\* Matplotlib ile yan yana iki ayrı grafik (Loss ve Accuracy) çizdirebilmek için gerekli `subplot` kod düzenini ChatGPT yardımıyla optimize ettim.

\- \*\*Karşılaştığım Sorun ve Nasıl Çözdüm?:\*\* Çizdirilen grafiklerin eksen isimleri ve başlıkları ilk başta birbirine girmişti; `plt.figure(figsize=(12, 5))` komutuyla görsel boyutunu genişleterek bu çakışmayı çözdüm.

\- \*\*Bir Sonraki Adım:\*\* Projeyi GitHub'a yükleyip GUZEM üzerinden teslim linkini göndermek.

