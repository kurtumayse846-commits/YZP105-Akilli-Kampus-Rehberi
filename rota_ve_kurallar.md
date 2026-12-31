# Görev 1: Rota ve Kurallar

## Rotalar
| Durum | En kısa rota | Adım |
|---|---|---|
| Tüm bağlantılar açık | G → D → K | 2 |
| D–K kapalı | G → A → L → K | 3 |

## BFS ve DFS karşılaştırması
- **BFS** noktaları seviye seviye gezer. Tüm bağlantıların maliyeti eşit (1) olduğu için hedefe ilk ulaştığında en kısa yolu bulmuş olur.
  - Açık durum: 1. seviye: D, A. D genişletilirken K bulunur (2 adım).
  - Kapalı durum: 1. seviye: D, A. 2. seviye: O, L. 3. seviye: L üzerinden K bulunur (3 adım).
- **DFS** bir dalda sonuna kadar ilerler. Genelde daha az bellek kullanır ama en kısa yolu garanti etmez; sonuç komşu sırasına bağlıdır.
  - Açık durum: Komşular D önce seçilirse G → D → K (2 adım). A önce seçilirse G → A → L → K (3 adım) bulunur ve bu en kısa değildir.
  - Kapalı durum: D önce seçilirse G → D → O → A → L → K (5 adım) bulunur; en kısa yol ise 3 adımdır.

**Sonuç:** Bu problem için **BFS** daha uygundur, çünkü en az adımlı rotayı garanti eder. Kampüs grafiği küçük olduğundan bellek farkı önemsizdir.

## IF–THEN kuralları
1. **IF** bir bağlantı kapalıysa **THEN** bu bağlantıyı grafikten çıkar, BFS ile rotayı yeniden hesapla ve kullanıcıyı bilgilendir; yol yoksa Danışma'ya veya görevliye yönlendir.
2. **IF** kullanıcı hedef belirtmemişse **THEN** rota üretme ve "Nereye gitmek istiyorsunuz? (Danışma, Asansör, Kütüphane, Laboratuvar, Öğrenci İşleri)" diye sor.

## Senaryomda çalışması
- Kural 1: D–K kapalı olduğunda G → D → K yerine G → A → L → K (3 adım) önerilir.
- Kural 2: "Bir yere gitmem gerekiyor" denirse sistem Kütüphane hedefini varsaymaz, önce hedefi sorar.
