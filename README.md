# Makina_Ogrenmesi_CNN_Siniflandirma
Yumurta Sınıflandırma Projesi: Sağlam ve Kırık Tespiti
Proje Özeti

Bu proje, Bilgisayar Görmesi (Computer Vision) ve Derin Öğrenme (Deep Learning) teknikleri kullanılarak, yumurtaların üretim veya paketleme aşamasında kalite kontrolünü otomatize etmek amacıyla geliştirilmiştir. Proje kapsamında yumurtalar "Sağlam" ve "Kırık" olmak üzere iki sınıfa ayrılmaktadır.

Özgün bir veri seti oluşturulmuş, veri temizleme işlemleri yapılmış ve performans analizi için üç farklı model mimarisi (Transfer Learning, Temel CNN, Optimize Edilmiş CNN) tasarlanarak karşılaştırılmıştır.
Veri Seti (Dataset)

    Toplama Yöntemi: Veriler mobil cihaz kamerasıyla farklı açılardan çekilmiş, ardından HEIC formatından JPG formatına dönüştürülerek temizlenmiştir.

    Sınıflar:

        saglam (Hasarsız, bütün yumurtalar)

        kirik (Çatlak, kırık veya hasarlı yumurtalar)

    Ön İşleme:

        Tüm görüntüler 224x224 piksel boyutuna getirilmiştir (VGG16 standardı).

        Piksel değerleri 0-255 aralığından 0-1 aralığına normalize edilmiştir.

        Model 3 aşamasında, modelin genelleme yeteneğini artırmak için Veri Artırma (Data Augmentation) teknikleri uygulanmıştır.

Kurulum ve Gereksinimler

Bu proje Google Colab bulut tabanlı geliştirme ortamında hazırlanmıştır ve T4 GPU donanım hızlandırıcısı kullanılarak eğitilmiştir.
Gerekli Kütüphaneler

Projenin çalışması için aşağıdaki temel Python kütüphaneleri kullanılmıştır:

    tensorflow & keras (Model mimarisi ve eğitim)

    numpy (Matematiksel işlemler)

    matplotlib (Eğitim grafiklerinin çizimi)

    pillow (Görüntü işleme ve format dönüşümü)

Çalıştırma Adımları (Google Colab)

    Bu repodaki .ipynb uzantılı dosyaları ve veri_seti.zip dosyasını Google Drive'ınıza yükleyin.

    Dosyaları Google Colab ile açın.

    Dosyanın başındaki Google Drive bağlantı kodunu (drive.mount) çalıştırın.

    Hücreleri sırasıyla çalıştırarak eğitimi başlatın.

Geliştirilen Modeller ve Yöntemler
1. Model 1: Transfer Learning (VGG16)

Veri setinin sınırlı sayıda olması nedeniyle, literatürde başarısı kanıtlanmış ve ImageNet üzerinde eğitilmiş VGG16 mimarisi kullanılmıştır.

    Yöntem: VGG16'nın evrişim katmanları dondurulmuş (freeze), sınıflandırma katmanları projeye özgü olarak yeniden tasarlanmıştır.

    Sonuç: Işık ve yansıma sorunlarını aşmak için preprocess_input kullanılmış ve çok yüksek bir referans başarımı elde edilmiştir.

2. Model 2: Temel CNN (Baseline) Tasarımı

Herhangi bir hazır ağırlık kullanılmadan, sıfırdan (from scratch) basit bir Evrişimli Sinir Ağı (CNN) kurulmuştur.

    Mimari: 3 ardışık evrişim bloğu (32 -> 64 -> 128 filtre).

    Kısıtlamalar: Veri artırma (Augmentation) uygulanmamıştır.

    Amaç: Modelin saf öğrenme kapasitesini ölçmek ve bir taban (baseline) puanı oluşturmaktır.

3. Model 3: Geliştirilmiş CNN ve Optimizasyon (Final Model)

Model 2'nin performansını artırmak ve VGG16'ya yaklaşmak amacıyla kapsamlı bir optimizasyon süreci izlenmiştir.

    Veri Artırma (Data Augmentation): Eğitim setine döndürme, kaydırma ve aynalama eklenerek veri çeşitliliği sanal olarak artırıldı.

    Mimari Derinleştirme: Filtre sayıları artırılarak (32-64-128-256) 4. bir evrişim bloğu eklendi. Bu sayede modelin ince çatlakları öğrenmesi sağlandı.

    Batch Size & Epoch: Batch size 32'den 64'e çıkarıldı, epoch sayısı 10'dan 20'ye yükseltildi.

    Hiperparametre Ayarı: Öğrenme oranı (Learning Rate) optimize edildi.

Performans Karşılaştırması

Üç modelin test seti üzerindeki nihai başarımları aşağıdaki gibidir:
Model	Yöntem	Veri Artırma	Test Başarısı (Accuracy)
Model 1	Transfer Learning (VGG16)	Hayır	%98.50 (Örnek)
Model 2	Temel CNN (Baseline)	Hayır	%72.00 (Örnek)
Model 3	Geliştirilmiş CNN (Optimize)	Evet	%89.50 (Örnek)
