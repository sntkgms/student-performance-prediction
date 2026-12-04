# Veri Madenciliği ile Öğrencilerin Akademik Başarılarının Tahmin Edilmesi

## Proje Bilgileri

- Üniversite: Kayseri Üniversitesi
- Bölüm: Bilgisayar Mühendisliği
- Ders: Veri Madenciliği
- Öğrenci: Sena Tekgümüş
- Proje türü: Bireysel proje
- Yöntem: Regresyon

## Projenin Amacı

Bu projede öğrencilerin ders çalışma süresi, derse katılımı, motivasyonu ve diğer akademik özellikleri kullanılarak sınav puanlarının tahmin edilmesi amaçlanmıştır. Üç farklı regresyon algoritması aynı veri seti üzerinde eğitilmiş ve performansları karşılaştırılmıştır.

## Veri Seti

- Veri seti: Student Performance Factors
- Kayıt sayısı: 6607
- Değişken sayısı: 20
- Hedef değişken: Exam_Score
- Eğitim ve test oranı: %80 / %20

Veri setinin kaynağı: [Kaggle – Student Performance Factors](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors)

## Model Sonuçları

| Model | MAE | RMSE | Test R² |
|---|---:|---:|---:|
| Linear Regression | 0.4524 | 1.8044 | 0.7696 |
| Random Forest Regression | 1.0792 | 2.1560 | 0.6712 |
| KNN Regression | 1.5054 | 2.5246 | 0.5491 |

En başarılı model Linear Regression olarak belirlenmiştir. Ayrıntılı analizler, çapraz doğrulama sonuçları ve model değerlendirmeleri proje raporunda açıklanmıştır.

## Proje Yapısı

- `veri/`: Orijinal veri seti, eğitim ve test verileri.
- `grafikler/`: Veri analizi ve model karşılaştırma grafikleri.
- `modeller/`: Eğitilen modeller ve ön işleme bileşeni.
- `sonuclar/`: Performans sonuçları ve tahmin dosyaları.
- `requirements.txt`: Gerekli Python kütüphaneleri.

## Kurulum ve Çalıştırma

Proje Python 3.13.5, Visual Studio Code ve Jupyter Notebook kullanılarak geliştirilmiştir.

Gerekli kütüphaneleri yüklemek için proje klasöründe aşağıdaki komutu çalıştırın:

    python -m pip install -r requirements.txt

Notebook dosyalarını aşağıdaki sırayla açarak Run All seçeneğiyle çalıştırın:

1. `01_Veri_Analizi.ipynb`
2. `02_Veri_On_Isleme.ipynb`
3. `03_Regresyon.ipynb`
4. `04_Genel_Degerlendirme.ipynb`

Grafikler, model dosyaları ve sonuç tabloları kodların çalıştırılmasıyla otomatik olarak oluşturulmaktadır.