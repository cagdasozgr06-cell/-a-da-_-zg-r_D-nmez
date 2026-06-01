[README.md](https://github.com/user-attachments/files/28468702/README.md)
\# Evrişimli Sinir Ağları (CNN) ile Görüntü Sınıflandırma Projesi



\## 1. Problem Tanımı

Bu projede, bilgisayarlı görü (computer vision) teknikleri kullanılarak görüntüler üzerinden otomatik sınıflandırma yapılması hedeflenmiştir. Manuel görüntü inceleme süreçleri zaman alıcı ve insan hatasına açık olduğundan, derin öğrenme tabanlı bu model ile yüksek doğrulukta ve hızlı bir sınıflandırma sistemi geliştirilmiştir.



\## 2. Kullanılan Veri Seti

\- \*\*Veri Seti Kaynağı:\*\* Projede kullanılan veri seti yerel dizinden yüklenmiş olup, eğitim (train) ve doğrulama (validation) olmak üzere ikiye ayrılmıştır.

\- \*\*Veri Miktarı:\*\* Eğitim setinde 2936 görsel, doğrulama setinde ise 734 görsel bulunmaktadır.

\- \*\*Veri Çoğaltma (Data Augmentation):\*\* Modelin aşırı öğrenmesini (overfitting) engellemek amacıyla görüntülere rastgele döndürme (rotation), kaydırma (shift), kırpma (shear), yakınlaştırma (zoom) ve yatay çevirme (horizontal flip) işlemleri uygulanmıştır.



\## 3. Kullanılan Model ve Yöntem

Projede transfer öğrenmesi (Transfer Learning) yaklaşımı benimsenmiştir.

\- \*\*Ana Model (Backbone):\*\* ImageNet verileriyle önceden eğitilmiş \*\*EfficientNetB0\*\* mimarisi kullanılmıştır. Modelin temel ağırlıkları dondurulmuştur.

\- \*\*Özel Katmanlar:\*\* EfficientNetB0 çıkışına aşırı öğrenmeyi azaltmak için `GlobalAveragePooling2D` eklenmiştir. Ardından 1024 nöronlu, ReLU aktivasyon fonksiyonuna sahip bir `Dense` katmanı ve son olarak sınıflandırmayı yapan çıkış katmanı yerleştirilmiştir.

\- \*\*Derleme Parametreleri:\*\* Model, `Adam` optimizasyon algoritması ve kayıp fonksiyonu (loss) kullanılarak derlenmiştir. Eğitim 5 epoch (adım) boyunca sürdürülmüştür.



\## 4. Nasıl Çalıştırılır?

Projeyi yerel bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyebilirsiniz:



1\. Gerekli kütüphaneleri yükleyin:

&#x20;  ```bash

&#x20;  pip install -r requirements.txt

