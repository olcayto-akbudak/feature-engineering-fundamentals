# Feature Engineering Fundamentals

Tablo verilerinde eksik değer doldurma, one-hot encoding ve ölçekleme adımlarını tek fonksiyonda toplayan Python çalışması.

## Depodaki dosyalar

| Dosya | Durum |
| --- | --- |
| `feature_engineering.py` | Yeniden kullanılabilir `fe_pipeline` fonksiyonu |
| `titanic.csv` | Örnek veri |
| `customer_churn.csv` | Örnek veri |
| `feature_engineering_fundamentals.ipynb` | Kısa bir taslak metin; geçerli bir Jupyter Notebook dosyası değildir |
| `archive (1).zip` | Arşiv dosyası |
| `requirements.txt` | Python paketleri |

## `fe_pipeline` ne yapar?

1. Sayısal sütunlardaki eksik değerleri medyanla doldurur.
2. Kategorik sütunlardaki eksik değerleri en sık görülen değerle doldurur.
3. Kategorik sütunlara one-hot encoding uygular ve her sütunun ilk kategorisini çıkarır.
4. Sayısal sütunları `StandardScaler` veya `MinMaxScaler` ile ölçekler.

Kategorik ve sayısal sütunları siz belirlersiniz. Fonksiyon verdiğiniz DataFrame'i değiştirmez, yeni bir DataFrame döndürür.

## Kullanım

```bash
pip install -r requirements.txt
```

```python
import pandas as pd
from feature_engineering import fe_pipeline

df = pd.read_csv("titanic.csv")
sonuc = fe_pipeline(
    df,
    categorical_cols=["Sex", "Embarked"],
    numerical_cols=["Age", "Fare"],
    scaler_type="standard",
)
```

MinMax ölçekleme için `scaler_type="minmax"` kullanabilirsiniz. Kod, `"standard"` dışındaki bütün değerlerde `MinMaxScaler` uygular.

## Sınırlar

- **Veri sızıntısı riski:** Fonksiyon eğitim/test ayrımı yapmaz; doldurma ve ölçekleme değerlerini verilen bütün veriden öğrenir. Model değerlendirirken önce veriyi ayırın, dönüşümleri yalnızca eğitim verisinden öğrenip test verisine uygulayın. Bunun için `sklearn.pipeline.Pipeline` ve `ColumnTransformer` kullanılabilir.
- Label Encoding, KNN Imputer, model eğitimi ve model karşılaştırması bu depoda yoktur.
- Bu adımların model başarısına etkisini gösteren bir ölçüm yoktur.
- Veri dosyalarının kaynağı ve kullanım koşulları depoda belirtilmemiştir. Kullanmadan veya paylaşmadan önce bunları doğrulayın.

## Geliştirme fikirleri

- Dönüşümleri `sklearn.pipeline.Pipeline` ve `ColumnTransformer` ile yeniden kurmak
- Eğitim/test ayrımını koruyan, yeniden üretilebilir bir karşılaştırma eklemek
- Taslağın yerine çalışan bir Jupyter Notebook eklemek
