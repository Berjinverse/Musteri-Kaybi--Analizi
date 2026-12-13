# 📉 Müşteri Kaybı (Customer Churn) Analizi ve Tahmini

Bir telekom şirketinin müşteri verisini inceleyip **hangi müşterilerin ayrılma riski taşıdığını** tahmin eden, uçtan uca bir makine öğrenmesi projesi.
Proje; veri temizleme, keşifçi veri analizi, modelleme, model karşılaştırma ve canlı tahmin adımlarını içerir.

![Model Karşılaştırması](images/08_model_karsilastirma.png)

## 🎯 İş Problemi ve Amaç

Yeni müşteri kazanmak, mevcut müşteriyi elde tutmaktan genellikle çok daha maliyetlidir. Bu projenin amaçları:

- Müşteri kaybını en çok etkileyen faktörleri **veriyle** ortaya koymak,
- Ayrılma ihtimali yüksek müşterileri önceden tespit eden bir **sınıflandırma modeli** kurmak,
- Şirketin müşteri kaybını azaltmak için uygulayabileceği **somut öneriler** üretmek.

## 📊 Veri Seti Hakkında

- **Kaynak:** [IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d/blob/master/data/Telco-Customer-Churn.csv) (açık kaynak)
- **Boyut:** 7.043 müşteri, 21 sütun
- **Hedef değişken:** `Churn` (Yes/No → 1/0). Müşterilerin yaklaşık **%26.5'i ayrılmış** (dengesiz veri).
- **Özellik grupları:** Demografik bilgiler, aldığı hizmetler (internet, telefon, güvenlik vb.), sözleşme türü, ödeme yöntemi, aylık/toplam ücret ve abonelik süresi (`tenure`).
- **Veri temizleme:**
  - `customerID` kaldırıldı (tahmin için bilgi taşımıyor).
  - `TotalCharges` sayısala çevrildi. 11 boş değer, `tenure = 0` olan yeni müşterilere ait olduğu için 0 ile dolduruldu.
  - Tekrar eden kayıt bulunmadı.

Notebook veriyi doğrudan URL'den okur, ayrıca dosya indirmenize gerek yoktur.

## 🛠️ Kullanılan Teknolojiler ve Yöntemler

| Alan | Araçlar |
|---|---|
| Dil | Python 3.9+ |
| Veri işleme | pandas, numpy |
| Görselleştirme | matplotlib, seaborn |
| Modelleme | scikit-learn |
| Yöntemler | One-Hot Encoding, StandardScaler, `Pipeline` + `ColumnTransformer`, stratified train/test split, `class_weight="balanced"` |
| Modeller | Lojistik Regresyon, Karar Ağacı, Random Forest |
| Metrikler | Accuracy, Precision, Recall, F1-Score, ROC-AUC, Confusion Matrix |

## 🔍 Keşifçi Veri Analizi Bulguları

### 1. Sözleşme türü
![Sözleşme Türü](images/02_sozlesme_turu.png)

Aylık sözleşmelilerde ayrılma oranı **%42.7**, 1 yıllıkta **%11.3**, 2 yıllıkta **%2.8**.

### 2. Abonelik süresi (tenure)
![Abonelik Süresi](images/03_abonelik_suresi.png)

Ayrılmalar ağırlıklı olarak ilk aylarda yaşanıyor. İlk 12 ayda ayrılma oranı yaklaşık **%47**, 48 aydan uzun süredir müşteri olanlarda yaklaşık **%9.5**.

### 3. Aylık ücret
![Aylık Ücret](images/04_aylik_ucret.png)

Ayrılan müşterilerin medyan aylık ücreti (~$79.7), kalanlardan (~$64.4) daha yüksek.

### 4. İnternet hizmeti
![İnternet Hizmeti](images/05_internet_hizmeti.png)

Fiber optik kullanıcılarında ayrılma oranı **%41.9**, DSL'de **%19.0**, internet hizmeti almayanlarda **%7.4**.

### 5. Ödeme yöntemi
![Ödeme Yöntemi](images/06_odeme_yontemi.png)

Elektronik çek kullananlarda ayrılma oranı yaklaşık **%45**, otomatik ödeme kullananlarda **%15-17**.

## 🤖 Model Performans Karşılaştırması

Test seti (%20, stratified) üzerindeki sonuçlar:

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Lojistik Regresyon | 0.740 | 0.505 | 0.777 | 0.612 | 0.840 |
| Karar Ağacı | 0.719 | 0.481 | 0.785 | 0.597 | 0.823 |
| **Random Forest** | **0.762** | **0.535** | 0.769 | **0.631** | **0.842** |

![Confusion Matrix](images/07_confusion_matrix.png)

**Neden Recall kritik?** Ayrılacak bir müşteriyi kaçırmak (yanlış negatif) müşteriyi kaybetmek demektir. Kalacak bir müşteriye gereksiz kampanya sunmak ise genelde daha ucuz bir hatadır. Bu yüzden Recall'u yüksek tutuyoruz, F1-Score ile de Precision dengesini izliyoruz.

> Not: Küçük farklar `random_state`, kütüphane sürümü veya veri değişikliğiyle farklılaşabilir.

### En önemli özellikler (Random Forest)
![Özellik Önemi](images/09_ozellik_onemi.png)

Modelin kararında en çok `tenure`, `TotalCharges`, 2 yıllık sözleşme, fiber optik internet ve `MonthlyCharges` etkili.

### Canlı tahmin örneği

| Profil | Tahmin | Ayrılma Olasılığı |
|---|---|---|
| Yeni müşteri, aylık sözleşme, fiber, elektronik çek | Ayrılır | %90.4 |
| 60 aylık müşteri, 2 yıllık sözleşme, otomatik ödeme | Kalır | %8.5 |
| 18 aylık müşteri, 1 yıllık sözleşme, internetsiz | Kalır | %6.2 |

## 💡 Öne Çıkan Çıkarımlar ve İş Önerileri

1. **Uzun sözleşmeyi teşvik edin.** Aylık sözleşmeli müşterileri 1-2 yıllık paketlere geçirmek için indirim veya hediye hizmet sunun.
2. **İlk 12 ayı yönetin.** Karşılama kampanyası, 3. ve 6. ay memnuniyet aramaları ve erken dönem destek ile yeni müşterileri elde tutun.
3. **Fiber müşterilerini inceleyin.** Hizmet kalitesi, fiyat/değer algısı ve rakip tekliflerini araştırın; bu grupta ayrılma oranı çok yüksek.
4. **Otomatik ödemeyi yaygınlaştırın.** Elektronik çek kullananları otomatik ödemeye geçirmek için küçük teşvikler verin.
5. **Güvenlik ve teknik destek paketlerini öne çıkarın.** Bu hizmetlere sahip müşteriler daha az ayrılıyor. (Bu bir ilişkidir, kesin neden-sonuç değildir; kampanyayı küçük bir A/B testiyle doğrulayın.)
6. **Modeli bir erken uyarı sistemi olarak kullanın.** Ayrılma olasılığı yüksek müşterilere öncelikli ve kişiselleştirilmiş teklif sunun.

## 📁 Klasör Yapısı

```
musteri-kaybi-analizi/
├── notebooks/
│   └── musteri_kaybi_analizi.ipynb
├── images/
│   ├── 01_hedef_dagilimi.png
│   ├── 02_sozlesme_turu.png
│   ├── ...
│   └── 09_ozellik_onemi.png
├── README.md
├── requirements.txt
└── .gitignore
```

## 🚀 Kurulum ve Çalıştırma Adımları

### Seçenek 1: Google Colab (en kolay)
1. Notebook dosyasını Colab'a yükleyin veya GitHub bağlantısıyla açın.
2. **Çalışma zamanı → Tümünü çalıştır** deyin. Ek kurulum gerekmez.

### Seçenek 2: Yerel bilgisayar
```bash
# 1) Depoyu klonlayın
git clone https://github.com/<kullanici-adi>/musteri-kaybi-analizi.git
cd musteri-kaybi-analizi

# 2) (Önerilir) Sanal ortam oluşturun
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3) Kütüphaneleri kurun
pip install -r requirements.txt

# 4) Jupyter'i başlatın ve notebook'u açın
jupyter notebook notebooks/musteri_kaybi_analizi.ipynb
```

Grafikler çalıştırma sırasında otomatik olarak `images/` klasörüne kaydedilir.

## 🔭 Geliştirme Fikirleri

- Hiperparametre optimizasyonu (`GridSearchCV`) ve çapraz doğrulama
- Karar eşiği (threshold) ayarı ile Recall/Precision dengesini iş maliyetine göre belirleme
- SMOTE gibi dengeleme yöntemleri, XGBoost / LightGBM denemesi
- Modeli `joblib` ile kaydedip Streamlit ile basit bir demo arayüzü yapma
