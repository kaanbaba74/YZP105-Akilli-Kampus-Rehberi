# Görev 1 – Arama Algoritmaları ve Karar Verme

**Senaryo (çift):** Başlangıç G, hedef Kütüphane (K), kapalı bağlantı D–K.

## Komşuluk listesi
| Nokta | Komşular |
|---|---|
| G | A, D |
| D | G, K, O |
| A | G, L, O |
| K | D, L |
| L | A, K |
| O | A, D |

## Rotalar
| Durum | En kısa rota | Adım |
|---|---|---|
| Tüm bağlantılar açık | G → D → K | 2 |
| D–K kapalı | G → A → L → K | 3 |

Kapalı bağlantı rotayı 1 adım uzatır.

## BFS ve DFS karşılaştırması
Komşular alfabetik sırayla ele alınmıştır.

**BFS (tüm bağlantılar açık):** Ziyaret sırası G, A, D, L, O, K. Bulunan rota G → D → K (**2 adım**).

**DFS (tüm bağlantılar açık):** Ziyaret sırası G, A, L, K. Bulunan rota G → A → L → K (**3 adım**, en kısa değil).

**D–K kapalıyken:** İkisi de G → A → L → K (3 adım) bulur. DFS'nin burada doğru sonuç vermesi komşu sırasına bağlıdır, garanti değildir.

| Ölçüt | BFS | DFS |
|---|---|---|
| Arama biçimi | Seviye seviye | Bir dalın sonuna kadar |
| Veri yapısı | Kuyruk (FIFO) | Yığın (LIFO) veya özyineleme |
| Eşit maliyetli grafikte en kısa yol | Garanti eder | Garanti etmez |
| Bellek | Genellikle daha fazla | Genellikle daha az |

**Sonuç:** Bu problem için **BFS** daha uygundur. Her bağlantı 1 adım olduğundan BFS hedefe ilk ulaştığında en kısa rotayı bulmuş olur. Harita küçük olduğu için bellek farkı önemsizdir. Yukarıdaki açık bağlantı örneğinde DFS gereksiz uzun bir rota vermiştir.

## IF–THEN kuralları

### Kural 1 – Kapalı bağlantı
**IF** bir bağlantı kapalıysa **THEN** bağlantıyı haritadan çıkar ve en kısa rotayı BFS ile yeniden hesapla; hedefe yol kalmadıysa kullanıcıyı Danışma'ya veya bir görevliye yönlendir.

**Senaryomda:** D–K çıkarılır. G → D → K geçersiz olur, sistem G → A → L → K (3 adım) rotasını verir.

### Kural 2 – Hedef belirtilmemesi
**IF** kullanıcı hedefini belirtmemişse **THEN** rota hesaplama; nereye gitmek istediğini sor ve noktaları listele.

**Senaryomda:** "Bir yere gitmem gerekiyor" diyen kullanıcıya sistem, Kütüphane'yi varsaymadan önce hedefi sorar. Kullanıcı "Kütüphane" derse Kural 1 uygulanır ve G → A → L → K verilir.

## Önerilen rotanın geçerlilik kontrolü
Yapay zekânın önerdiği rota: **G → A → L → K**

| Adım | Bağlantı listede var mı? | Açık mı? |
|---|---|---|
| G → A | Evet (G–A) | Evet |
| A → L | Evet (A–L) | Evet |
| L → K | Evet (K–L, çift yönlü) | Evet |

Kapalı D–K bağlantısı kullanılmamıştır. G–K veya G–L doğrudan bağlantısı olmadığından 3 adımdan kısa bir yol yoktur. **Rota geçerli ve en kısadır.**
