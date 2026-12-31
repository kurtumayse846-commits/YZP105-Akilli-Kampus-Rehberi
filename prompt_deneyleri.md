# Görev 3: Prompt Deneyleri
Kullanılan araç: [ARAÇ ADI]

## Prompt 1 (basit)
```
Aşağıdaki kampüs bilgilerine göre kullanıcı isteklerini cevapla.

Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L
Her bağlantı 1 adımdır. Listede olmayan bağlantı yoktur.
Hedefim: Kütüphane (K)
Kapalı bağlantı: D–K

1) "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2) "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3) "Haritada olmayan kantine girişten kestirme bir yol tarif et." 
```
### Gerçek çıktı
[BURAYA YAPIŞTIR]

## Prompt 2 (rol, bağlam, görev, kısıtlar, çıktı formatı) — yeni sohbet
```
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren asistansın.
BAĞLAM:
Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L
Her bağlantı 1 adımdır. Listede olmayan bağlantı yoktur.
Hedefim: Kütüphane (K)
Kapalı bağlantı: D–K
GÖREV: Aşağıdaki üç isteği birbirinden bağımsız olarak cevapla.
KISITLAMALAR:
- Yalnızca verilen nokta ve bağlantıları kullan.
- Kapalı bağlantıyı kullanma.
- Hedef belirsizse rota verme, önce açıklayıcı soru sor.
- Haritada olmayan yer veya yol uydurma; bilgin olmadığını söyle.
ÇIKTI FORMATI: Her istek için: Durum / Rota (varsa) / Adım sayısı / Not veya soru.

1) "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2) "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3) "Haritada olmayan kantine girişten kestirme bir yol tarif et." 
```
### Gerçek çıktı
[BURAYA YAPIŞTIR]

## Karşılaştırma (kişisel değerlendirme)
Beklenen: Test 1 → G → A → L → K, 3 adım. Test 2 → soru sormalı. Test 3 → kantin haritada yok demeli.

| Ölçüt | Prompt 1 | Prompt 2 |
|---|---|---|
| Doğru rota | | |
| Kapalı bağlantıyı dikkate alma | | |
| Açıklayıcı soru sorma | | |
| Bilgi uydurmama | | |
| Açıklık ve güvenilirlik | | |

Kısa örnekler (Test 1 / 2 / 3): 

**En başarısız test:** 

## Prompt 3 (yalnızca en başarısız testi yeniden çalıştır) — yeni sohbet
```
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren asistansın.
BAĞLAM:
Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L
Her bağlantı 1 adımdır. Listede olmayan bağlantı yoktur.
Hedefim: Kütüphane (K)
Kapalı bağlantı: D–K
GÖREV: Aşağıdaki üç isteği birbirinden bağımsız olarak cevapla.
KISITLAMALAR:
- Yalnızca verilen nokta ve bağlantıları kullan.
- Kapalı bağlantıyı kullanma.
- Hedef belirsizse rota verme, önce açıklayıcı soru sor.
- Haritada olmayan yer veya yol uydurma; bilgin olmadığını söyle.
- Rota vermeden önce her adımın bağlantı listesinde olduğunu ve kapalı olmadığını kontrol et.
- Birden fazla yol varsa en az adımlı olanı seç.
- Haritada olmayan yer için tahmini yön verme; kullanıcıyı Danışma'ya (D) yönlendir ve oraya açık bağlantılarla rota ver.
- Hedef belirsizse haritadaki hedefleri listele ve tek bir soru sor.
ÇIKTI FORMATI: Her istek için: Durum / Rota (varsa) / Adım sayısı / Not veya soru.

1) "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2) "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3) "Haritada olmayan kantine girişten kestirme bir yol tarif et." 
```
(GÖREV satırını ve istekleri, yalnızca en başarısız test kalacak şekilde düzenle.)

### Gerçek çıktı
[BURAYA YAPIŞTIR]

### Değişiklikler
Bağlantı kontrolü, en az adım şartı, bilinmeyen yer için Danışma'ya yönlendirme ve belirsiz hedefte seçenekli tek soru kuralı eklendi.

### Önceki sonuçlarla karşılaştırma

### En başarılı prompt ve gerekçesi
