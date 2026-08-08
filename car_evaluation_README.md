# Car Evaluation - Decision Tree Classification

## Türkçe

### Proje Hakkında

Bu projede **Car Evaluation** veri seti kullanılarak araçların kabul
edilebilirlik sınıflarını tahmin eden bir **Decision Tree (Karar Ağacı)
sınıflandırma modeli** geliştirilmiştir. Amaç; veri analizi, ön işleme,
train-test ayrımı, encoding, model eğitimi, değerlendirme ve
hiperparametre optimizasyonunu uygulamalı olarak öğrenmektir.

### Veri Seti

Veri seti **1728 gözlem ve 7 sütundan** oluşmaktadır: `buying`, `maint`,
`doors`, `persons`, `lug_boot`, `safety` ve hedef değişken `class`.

Hedef sınıflar: `unacc`, `acc`, `good`, `vgood`.

Eksik veya tekrarlanan veri bulunmamıştır. `unacc` sınıfının diğer
sınıflardan çok daha fazla olması nedeniyle veri setinin sınıf dağılımı
dengesizdir.

### Veri Ön İşleme

Kategorik özellikler **OrdinalEncoder** ile sayısal değerlere
dönüştürülmüştür. Eğitim verisinde öğrenilen encoding düzeni test
verisine de aynı şekilde uygulanmıştır. Veri **%80 eğitim / %20 test**
olarak ayrılmıştır.

### İlk Decision Tree Modeli

İlk model `criterion="gini"`, `max_depth=3`, `random_state=0` ile
oluşturulmuştur. Test accuracy yaklaşık **%80.35** olmuştur. Ancak
`good` ve `vgood` sınıflarında başarılı tahmin yapılamamış ve macro
F1-score yaklaşık **0.37** çıkmıştır. Bu sonuç, dengesiz verilerde
yalnızca accuracy değerine bakmanın yeterli olmadığını göstermiştir.

### GridSearchCV ile Optimizasyon

Modeli geliştirmek için `criterion`, `max_depth`, `min_samples_split`,
`min_samples_leaf` ve `class_weight` hiperparametreleri GridSearchCV ile
denenmiştir. Veri dengesiz olduğu için seçim metriği olarak
**`f1_macro`** kullanılmıştır.

En iyi parametreler:

``` text
class_weight      = None
criterion         = entropy
max_depth         = None
min_samples_leaf  = 1
min_samples_split = 2
```

### En İyi Model Sonuçları

Optimize edilen model: - **Accuracy:** %99.13 - **Macro F1-score:**
%97 - **Doğru tahmin:** 343 / 346 - **Yanlış tahmin:** 3 / 346

### Overfitting Kontrolü

``` text
Train Accuracy = 1.00
Test Accuracy  = 0.9913
```

Eğitim ve test performansı arasındaki fark oldukça düşük olduğu için
belirgin bir overfitting işareti gözlenmemiştir.

### Sonuç

GridSearchCV ile yapılan hiperparametre optimizasyonu, başlangıçtaki
Decision Tree modeline göre hem genel başarıyı hem de sınıflar
arasındaki dengeli tahmin performansını önemli ölçüde artırmıştır.
Çalışmada **EDA, train-test split, Ordinal Encoding, Decision Tree,
Confusion Matrix, Accuracy, Precision, Recall, F1-score, GridSearchCV ve
overfitting kontrolü** uygulanmıştır.

------------------------------------------------------------------------

## English

### About the Project

This project develops a **Decision Tree classification model** using the
**Car Evaluation** dataset to predict vehicle acceptability classes. The
goal is to practice data analysis, preprocessing, train-test splitting,
encoding, model training, evaluation, and hyperparameter optimization.

### Dataset

The dataset contains **1,728 observations and 7 columns**: `buying`,
`maint`, `doors`, `persons`, `lug_boot`, `safety`, and the target
variable `class`.

Target classes: `unacc`, `acc`, `good`, `vgood`.

No missing or duplicated values were found. The dataset is imbalanced
because the `unacc` class is considerably more frequent than the other
classes.

### Data Preprocessing

Categorical features were converted to numerical values using
**OrdinalEncoder**. The encoding structure learned from the training
data was applied consistently to the test data. The dataset was split
into **80% training / 20% testing**.

### Initial Decision Tree Model

The initial model used `criterion="gini"`, `max_depth=3`, and
`random_state=0`. It achieved approximately **80.35% test accuracy**,
but failed to correctly predict the `good` and `vgood` classes. Its
macro F1-score was approximately **0.37**, showing why accuracy alone
can be misleading for imbalanced datasets.

### Optimization with GridSearchCV

The hyperparameters `criterion`, `max_depth`, `min_samples_split`,
`min_samples_leaf`, and `class_weight` were tested using GridSearchCV.
Because the dataset is imbalanced, **`f1_macro`** was used as the
scoring metric.

Best parameters:

``` text
class_weight      = None
criterion         = entropy
max_depth         = None
min_samples_leaf  = 1
min_samples_split = 2
```

### Best Model Results

The optimized model achieved: - **Accuracy:** 99.13% - **Macro
F1-score:** 97% - **Correct predictions:** 343 / 346 - **Incorrect
predictions:** 3 / 346

### Overfitting Check

``` text
Train Accuracy = 1.00
Test Accuracy  = 0.9913
```

The difference between training and testing performance is very small,
so no significant sign of overfitting was observed.

### Conclusion

Hyperparameter optimization with GridSearchCV significantly improved
both the overall performance and balanced class-level performance of the
initial Decision Tree model. This project covers **EDA, train-test
splitting, Ordinal Encoding, Decision Trees, Confusion Matrix, Accuracy,
Precision, Recall, F1-score, GridSearchCV, and overfitting evaluation**.
