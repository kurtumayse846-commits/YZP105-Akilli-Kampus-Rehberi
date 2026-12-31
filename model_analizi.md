# Görev 2: Model Analizi

| Örnek | Gerçek | Tahmin | Güven | Sonuç | %80 kuralı |
|---|---|---|---|---|---|
| 1 | K | K | %93 | Doğru | Otomatik kabul |
| 2 | L | K | %84 | Yanlış | Otomatik kabul |
| 3 | O | O | %92 | Doğru | Otomatik kabul |
| 4 | K | L | %55 | Yanlış | İnsan kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik kabul |
| 6 | O | K | %52 | Yanlış | İnsan kontrolü |

## Accuracy
Doğru tahmin / toplam = 3 / 6 = **%50**

## Precision (hedef sınıf: K)
Precision(K) = TP / (TP + FP)

- K tahmin edilen örnekler: 1, 2, 6
- TP = 1 (Örnek 1)
- FP = 2 (Örnek 2 ve 6)
- Precision = 1 / (1 + 2) = 1/3 ≈ **%33,33**

## İnsan kontrolü
Güven skoru %80'in altında olan **Örnek 4 ve 6** insan kontrolüne gönderilir.

## Yüksek güvenle yanlış tahmin
**Örnek 2:** Gerçek sınıf L iken %84 güvenle K tahmin edilmiş ve otomatik kabul edilmiştir. Otomatik kabul edilen 4 tahminin 1'i yanlıştır.

## Yüksek güven neden doğruluk garantisi değildir?
Güven skoru, modelin kendi tahminine verdiği değerdir; gerçeğin doğrulanması değildir. Model iyi kalibre edilmemiş olabilir. Benzer görünen tabelalar, kötü ışık, bulanıklık, açı veya eğitim verisindeki eksiklik ve dengesizlik yüksek güvenli hatalara yol açabilir. Ayrıca 6 örneklik test, genel başarı hakkında kesin yargı için çok küçüktür.
