# Görev 4: Bireysel Değerlendirme

**1. Tabela tanıma için hangi makine öğrenmesi türü?**
Denetimli öğrenme (görüntü sınıflandırma). Etiketli tabela fotoğraflarıyla model, görüntünün hangi sınıfa (K, L, O vb.) ait olduğunu öğrenir.

**2. CNN ve aktarımlı öğrenme nasıl kullanılır?**
CNN görüntüdeki kenar, şekil ve yazı gibi özellikleri katman katman çıkarır. Aktarımlı öğrenmede büyük veriyle önceden eğitilmiş bir CNN (ör. ResNet, MobileNet) alınır, son katman kampüs sınıflarına göre değiştirilip az sayıda tabela fotoğrafıyla eğitilir.

**3. ELIZA ile büyük dil modelleri arasındaki fark?**
ELIZA (1966, Joseph Weizenbaum) elle yazılmış kalıp eşleştirme kurallarıyla cevap verirdi. Büyük dil modelleri büyük metin verisinden öğrenir ve bağlama göre yeni metin üretir; yine de yanlış bilgi uydurabilir.

**4. Kural tabanlı sistem ne zaman tercih edilir?**
Kapalı bağlantı, eksik hedef, acil durum veya erişilebilirlik gibi sonucun tutarlı ve denetlenebilir olması gereken durumlarda.

**5. Yanlış yönlendirme nasıl önlenir?**
Güncel harita kullanmak, rotayı BFS gibi bir algoritmayla hesaplamak, her adımı bağlantı listesinden doğrulamak, belirsizlikte soru sormak ve düzenli test yapmak.

**6. Kişisel veriler nasıl korunur?**
Yalnızca gerekli veriyi toplamak, açık bilgilendirme yapmak (KVKK), kamera görüntülerinde yüzleri bulanıklaştırmak veya görüntüyü saklamamak, verileri şifrelemek, erişimi sınırlamak ve saklama süresi belirlemek.

**7. Deneylerdeki en önemli hata?**
En önemli hata, basit promptta asistanın önce geçersiz bir rota yazıp sonradan düzeltmesiydi. Kullanıcı ilk rotayı izlerse yanlış yönlenebilirdi.

**8. Ne zaman insan kontrolü gerekir?**
Güven skoru %80'in altındaysa (Örnek 4 ve 6), kamera ile harita bilgisi çelişiyorsa, hiçbir açık rota yoksa, acil durum veya erişilebilirlik ihtiyacında. Örnek 2 yüksek güvenle de hata olabildiğini gösterdiği için otomatik kabul edilenler de ara ara denetlenmelidir.
