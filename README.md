# Heart Disease Prediction – A1

## Proje Bilgileri

- **Üniversite:** Sakarya Üniversitesi
- **Bölüm:** Bilgisayar Mühendisliği
- **Ders:** BSM 429 – Veri Madenciliği
- **Proje:** Hastalık Tahmini ve Teşhis
- **Varyant:** a1 – Teşhis Önceliği

## Grup Üyeleri

| Ad Soyad | Öğrenci Numarası |
|---|---|
| Gulnur Naghiyeva | B231210584 |
| Enes Canpolaten | G231210050 |
| Yildiray Ali Kara | B231210048 |

## Projenin Amacı

Hastaların klinik ölçümlerinden yararlanarak kalp hastalığı varlığını tahmin eden, açıklanabilir ve duyarlılık öncelikli makine öğrenmesi modelleri geliştirmek.

Modelin temel amacı, hastalığı bulunan kişilerin gözden kaçırılmasını azaltırken gereksiz tetkik sayısını kontrol altında tutmak ve ileri kardiyolojik değerlendirme kararlarını desteklemektir.

## Veri Seti

Çalışmada UCI Machine Learning Repository tarafından yayımlanan Heart Disease veri setinin dört farklı merkeze ait işlenmiş veri dosyaları kullanılmaktadır.

| Veri Toplama Merkezi | Kayıt Sayısı |
|---|---:|
| Cleveland | 303 |
| Hungarian | 294 |
| Switzerland | 123 |
| Long Beach VA | 200 |
| **Toplam** | **920** |

| Özellik | Açıklama |
|---|---|
| Veri seti | UCI Heart Disease |
| Ham kayıt sayısı | 920 |
| Orijinal sütun sayısı | 14 |
| Orijinal öznitelik sayısı | 13 |
| Hedef değişken | num |
| Hastalık yok | 0 |
| Hastalık var | 1–4 |

Merkez bazlı analizler için `center` sütunu eklenmiştir. A1 varyantı kapsamında hedef değişken ikili sınıflandırmaya uygun olarak dönüştürülecektir.

**Kaynak:** [UCI Heart Disease Dataset](https://archive.ics.uci.edu/dataset/45/heart+disease)

## Proje Kapsamı

1. İş problemi ve başarı ölçütü
2. Veri anlayışı ve keşifsel veri analizi (EDA)
3. Veri temizleme ve ön işleme
4. OLAP / Pivot analizi
5. Sınıflandırma
6. Model değerlendirmesi
7. Kümeleme
8. Anomali tespiti ve uygunluk değerlendirmesi
9. Etik ve mahremiyet
10. Raporlama ve sunum

## A1 Varyantı – Teşhis Önceliği

Yanlış negatif tahminlerin maliyeti, yanlış pozitif tahminlere göre daha yüksek kabul edilmiştir. Bu nedenle temel başarı ölçütü duyarlılık (Recall) olarak belirlenmiştir.

Aşağıdaki yöntemler ortak eğitim/test ayrımı kullanılarak taban çizgisiyle birlikte karşılaştırılacaktır:

- Karar eşiğini kaydırma (Threshold Moving)
- Sınıf ağırlığı verme (Class Weight)
- Maliyet duyarlı öğrenme (Cost-Sensitive Learning)

En az beş farklı karar eşiği için duyarlılık, kesinlik, yakalanan hasta, kaçırılan hasta ve gereksiz tetkik sayıları değerlendirilecektir.

## Değerlendirme Ölçütleri

- Recall
- Precision
- F1-Score
- Accuracy
- ROC-AUC
- Confusion Matrix
- K-Fold Cross Validation

Ön işleme, model eğitimi ve karar eşiği seçimi süreçlerinde veri sızıntısının önlenmesi esas alınacaktır.

## Proje Dosya Yapısı

```text
heart-disease-prediction-a1/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── notebooks/
├── outputs/
│   ├── figures/
│   └── tables/
├── powerbi/
├── presentation/
├── reports/
├── .gitignore
└── README.md
```

| Klasör | İçerik |
|---|---|
| data/raw | Orijinal veri seti |
| data/processed | Temizlenmiş veri ve veri ayrımları |
| docs | Kaynak belgeler ve proje dokümantasyonu |
| notebooks | Analiz ve modelleme defterleri |
| outputs/figures | Analiz grafikleri |
| outputs/tables | Analiz ve değerlendirme tabloları |
| powerbi | Power BI raporu |
| presentation | Proje sunumu |
| reports | Proje raporu |

## Kullanılacak Teknolojiler

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Microsoft Power BI
- Git & GitHub

