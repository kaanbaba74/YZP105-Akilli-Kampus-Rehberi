# Görev 2 – Görsel Sınıflandırma ve Model Değerlendirme

Hedef sınıfım: **K (Kütüphane)**

## Doğru ve yanlış tahminler
| Örnek | Gerçek | Tahmin | Güven | Sonuç | %80 eşiği |
|---|---|---|---|---|---|
| 1 | K | K | %93 | Doğru | Otomatik kabul |
| 2 | L | K | %84 | **Yanlış** | Otomatik kabul |
| 3 | O | O | %92 | Doğru | Otomatik kabul |
| 4 | K | L | %55 | **Yanlış** | İnsan kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik kabul |
| 6 | O | K | %52 | **Yanlış** | İnsan kontrolü |

## Accuracy
Accuracy = doğru tahmin / toplam = 3 / 6 = 0,50 = **%50**

## Precision (K)
1. K olarak tahmin edilenler: örnek 1, 2, 6 (3 adet)
2. TP (tahmin K, gerçek K): örnek 1, TP = 1
3. FP (tahmin K, gerçek K değil): örnek 2 ve 6, FP = 2
4. Precision = TP / (TP + FP) = 1 / (1 + 2) = 1/3 ≈ **%33,3**

Örnek 4 (gerçek K, tahmin L) bir FN'dir; Precision'ı değil Recall'ı etkiler. Ek bilgi: Recall (K) = 1 / (1 + 1) = %50.

## İnsan kontrolü
Güveni %80'in altında olan **örnek 4 (%55)** ve **örnek 6 (%52)** insan kontrolüne gönderilir. Otomatik kabul edilen 4 tahminden 3'ü doğrudur (%75); yani 1 hata denetimden kaçar.

## Yüksek güvenli yanlış tahmin
**Örnek 2:** gerçek L, tahmin K, güven %84. Eşiği geçtiği için otomatik kabul edilir ve Laboratuvar tabelası Kütüphane sanılır.

## Yüksek güven neden doğruluk garantisi değildir?
- Güven skoru, modelin kendi iç hesabıdır; gerçek dünyayla yapılmış bir doğrulama değildir.
- Modeller kötü kalibre olabilir: %84 güven, o tahminlerin %84'ünün doğru olacağı anlamına gelmeyebilir.
- Benzer görünen tabelalar, kötü ışık, açı veya kapanma modeli emin biçimde yanıltabilir.
- Model eğitim verisini ezberlemiş (aşırı öğrenme) olabilir.
- Eğitim verisinde az görülen koşullarda model yine yüksek skor üretebilir.

Not: 6 örnek çok küçük bir test kümesidir; bu oranlar modelin genel başarısı hakkında kesin yargı vermez.

## Yapay zekânın hesaplamalarının kontrolü
### Yapay zekâ çıktısı (değiştirilmeden)
Verilen istek:
```
Bir tabela tanıma modelinin test sonuçları (gerçek sınıf, tahmin, güven):
1) K, K, %93
2) L, K, %84
3) O, O, %92
4) K, L, %55
5) L, L, %95
6) O, K, %52
Doğru ve yanlış tahminleri belirle, Accuracy hesapla, K sınıfı için Precision hesapla (adımları göster). Güven skoru %80 ve üzeri otomatik kabul ediliyorsa hangi örnekler insan kontrolüne gider? Yüksek güvenle yanlış yapılan örnek hangisi?
```
Alınan yanıt:
````markdown
**1. Doğru ve yanlış tahminler**

| Örnek | Gerçek | Tahmin | Güven | Sonuç |
|---|---|---|---|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | Yanlış |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | Yanlış |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | Yanlış |

**2. Accuracy**

Accuracy = Doğru tahmin sayısı / Toplam örnek sayısı = 3 / 6 = 0,50 = **%50**

**3. K sınıfı için Precision**

- Modelin K dediği örnekler: 1, 2 ve 6 (toplam 3).
- TP (K dedi, gerçekten K): örnek 1, yani TP = 1.
- FP (K dedi, ama K değil): örnek 2 (gerçekte L) ve örnek 6 (gerçekte O), yani FP = 2.

Precision (K) = TP / (TP + FP) = 1 / (1 + 2) = 1/3 ≈ **%33,3**

Örnek 4 gerçekte K olduğu halde L tahmin edilmiş. Bu bir FN'dir ve Precision hesabına girmez.

**4. İnsan kontrolüne gidecek örnekler**

Güveni %80'in altında olanlar **örnek 4 (%55)** ve **örnek 6 (%52)**. Diğerleri (1, 2, 3, 5) otomatik kabul edilir.

**5. Yüksek güvenle yanlış yapılan örnek**

**Örnek 2**: gerçek sınıf L, tahmin K, güven %84. Eşiği geçtiği için yanlış olduğu halde otomatik kabul edilir. Bu, yüksek güven skorunun tahminin doğru olduğunu garanti etmediğini gösterir.
````

### Kontrol sonucu (benim değerlendirmem)
Sayımlar ve formüller yeniden kontrol edildi: 3/6 = %50, 1/3 ≈ %33,3, insan kontrolü 4 ve 6, hatalı yüksek güven örneği 2. **Hesaplama hatası bulunmadı.**
