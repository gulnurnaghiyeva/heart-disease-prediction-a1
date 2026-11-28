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

Projenin temel amacı, kaçırılan hasta sayısını azaltırken gereksiz tetkik sayısını kontrol altında tutmaktır.

## Veri Seti

| Özellik | Açıklama |
|---|---|
| Veri seti | UCI Heart Disease |
| Satır sayısı | 920 |
| Sütun sayısı | 14 |
| Öznitelik sayısı | 13 |
| Hedef sütun | num |
| Hastalık yok | 0 |
| Hastalık var | 1–4 |

**Kaynak:** [UCI Heart Disease Dataset](https://archive.ics.uci.edu/dataset/45/heart+disease)

## Proje Kapsamı

- İş problemi ve başarı ölçütlerinin belirlenmesi
- Keşifsel veri analizi (EDA)
- Veri ön işleme
- OLAP analizi
- Sınıflandırma
- Model değerlendirmesi
- Kümeleme
- Anomali tespiti ve uygunluk değerlendirmesi
- Etik ve mahremiyet
- Raporlama ve görselleştirme

## A1 Varyantı – Teşhis Önceliği

Aşağıdaki yöntemler aynı test kümesi üzerinde taban çizgisiyle birlikte karşılaştırılacaktır:

- Karar eşiğini kaydırma (Threshold Moving)
- Sınıf ağırlığı verme (Class Weight)
- Maliyet duyarlı öğrenme (Cost-Sensitive Learning)

En az beş farklı karar eşiği için duyarlılık, kesinlik, yakalanan hasta, kaçırılan hasta ve gereksiz tetkik sayıları değerlendirilecektir.

## Kullanılacak Teknolojiler

- Python
- Google Colab / Jupyter Notebook
- Pandas & NumPy
- Scikit-learn
- Matplotlib & Seaborn
- Microsoft Power BI
- Git & GitHub

## Etik Bildirim

Bu proje akademik amaçlarla geliştirilmektedir. Geliştirilen modeller tıbbi teşhis aracı değil, ön eleme aracı olarak değerlendirilmektedir.
