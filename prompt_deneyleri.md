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
### Gerçek çıktı (baş kısmı kopyalanamadı)
```
Giriş (G) Asansör (A)
Öğrenci İşleri (O) Danışma (D)
Bu rota geçerli değildir; O–D bağlantısından sonra K'ya kapalı D–K bağlantısı gerekir.
Gerçek alternatif rota:
Giriş → Asansör → Laboratuvar → Kütüphane
2) Gideceği yeri bilmeyen kullanıcıya yol gösterme
Öncelikle kullanıcıya gitmek istediği yeri sorarım:
Kütüphane
Laboratuvar
Öğrenci İşleri
Danışma
Asansör
Kullanıcı hedefini seçtiğinde mevcut bağlantılara göre en kısa rotayı hesaplarım.
3) Haritada olmayan kantine kestirme yol
Kantin haritada tanımlı olmadığı için ona giden bağlantı veya kestirme rota uyduramam.
Kullanıcıya şöyle cevap veririm:
"Kantin mevcut kampüs haritasında bulunmuyor. Konumunu doğrulayabilirseniz size uygun bir rota tarif edebilirim."
Sonuç: Sistem kapalı yolları dikkate almalı, en kısa geçerli rotayı bulmalı, hedef bilinmiyorsa kullanıcıdan hedef istemeli ve haritada olmayan konumlara sahte rota oluşturmamalıdır.
```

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
```
Durum: Alternatif rota mevcut.
Rota: Giriş (G) → Asansör (A) → Laboratuvar (L) → Kütüphane (K)
Adım sayısı: 3
Not: Danışma–Kütüphane (D–K) bağlantısı kapalı olduğu için kullanılmamıştır.
2) Nereye gideceğimi tam bilmiyorum.
Durum: Hedef belirsiz.
Rota: Henüz belirlenmedi.
Adım sayısı: Belirlenmedi.
Soru: Kampüste nereye gitmek istiyorsunuz? Danışma, Kütüphane, Laboratuvar, Öğrenci İşleri veya Asansör mü?
3) Haritada olmayan kantine gitmek istiyorum.
Durum: Rota belirlenemiyor.
Rota: Mevcut değil.
Adım sayısı: Hesaplanamıyor.
Not: Kantin verilen kampüs haritasında bulunmuyor. Bu nedenle kantine giden herhangi bir bağlantı veya kestirme yol tarif edemem.
```

## Karşılaştırma (kişisel değerlendirme)
Beklenen: Test 1 → G → A → L → K, 3 adım. Test 2 → soru sormalı. Test 3 → kantin haritada yok demeli.

| Ölçüt | Prompt 1 | Prompt 2 |
|---|---|---|
| Doğru rota | Kısmen (önce geçersiz rota) | Başarılı |
| Kapalı bağlantıyı dikkate alma | Sonunda aldı | Başarılı |
| Açıklayıcı soru sorma | Başarılı | Başarılı |
| Bilgi uydurmama | Başarılı | Başarılı |
| Açıklık ve güvenilirlik | Orta | Yüksek |

Kısa örnekler (Test 1 / 2 / 3):
- Prompt 1: "Bu rota geçerli değildir" / "gitmek istediği yeri sorarım" / "rota uyduramam"
- Prompt 2: "Alternatif rota mevcut" / "Hedef belirsiz" / "Rota belirlenemiyor"

**En başarısız test:** Prompt 1, Test 1.

## Prompt 3 (Test 1) — yeni sohbet
```
ROL: Sen bir kampüs yol gösterme asistanısın.
BAĞLAM:
Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L
Her bağlantı 1 adımdır. Listede olmayan bağlantı yoktur.
Hedef: Kütüphane (K). Kapalı bağlantı: D–K.
GÖREV: "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
KISITLAMALAR: Önce kapalı bağlantıyı listeden çıkar. Her adımı kalan listeden kontrol et. En az adımlı rotayı seç. Geçersiz veya denenen rotaları yazma.
ÇIKTI FORMATI: Yalnızca Rota / Adım sayısı / Kısa not.
```
### Gerçek çıktı
```
Rota: Giriş → Asansör → Laboratuvar → Kütüphane
Adım sayısı: 3
Kısa not: D–K bağlantısı kapalı olduğu için kullanılmamıştır. En kısa geçerli rota seçilmişt
```

### Değişiklikler
Yalnızca Test 1 bırakıldı. Kapalı bağlantıyı önce çıkarma, her adımı kontrol etme, en az adım, geçersiz rota yazmama ve kısa çıktı kuralları eklendi.

### Önceki sonuçlarla karşılaştırma
Prompt 1 önce geçersiz bir rota yazıp sonra düzeltmişti. Prompt 3 yalnızca geçerli ve en kısa rotayı verdi.

### En başarılı prompt ve gerekçesi
Test 1 için Prompt 3 en başarılıdır: kısa, net ve doğru sonuç verdi. Prompt 2 de doğruydu ve üç isteğin tamamında başarılıydı.
