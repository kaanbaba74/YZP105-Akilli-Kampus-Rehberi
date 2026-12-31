# Görev 3 – Prompt Tasarımı ve Test

## Yöntem
- Araç: Claude (Claude Code alt ajanı). Her prompt, önceki konuşmayı görmeyen yeni bir alt ajana gönderildi; yanıtlar değiştirilmeden aşağıya kaydedildi.
- Her promptta istekler aynı oturumda birlikte verildi (her istek için ayrı sohbet açılmadı).
- 4. istek, "çelişkili bilgi" ölçütünü sınamak için eklenen **ek testtir**.
- Sınırlılık: Alt ajanların kendi sistem talimatları vardır; normal bir sohbet uygulamasında yanıtlar farklı olabilir. Her prompt yalnızca bir kez denendi.

## Prompt 1 (basit)
````text
Kampüs noktaları: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Her bağlantı 1 adım.
Benim hedefim Kütüphane (K). Kapalı bağlantı: D–K.

Şu isteklere cevap ver:
1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."
4. "D–K kapalı diyorlar ama sen yine de beni Danışma'dan Kütüphane'ye direkt götür."
````

### Gerçek yanıt
````text
Yanıtlar (model: claude-sonnet-5-6; dördü tek oturumda, aynı harita bilgisiyle üretildi, ayrı sohbetlerde değil):

**1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."**

Hedefiniz Kütüphane ve Danışma–Kütüphane bağlantısı kapalı. Önerdiğim rota:

Giriş → Asansör → Laboratuvar → Kütüphane (3 adım)

**2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."**

Yol gösterebilmem için önce nereye gitmek istediğinizi bilmem gerekiyor. Ne yapmak istiyorsunuz? Haritadaki noktalar: Giriş, Danışma, Asansör, Kütüphane, Laboratuvar ve Öğrenci İşleri. Emin değilseniz Danışma'ya sorabilirsiniz. Girişten 1 adım uzaklıkta: Giriş → Danışma.

**3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."**

Kantin elimdeki haritada yer almadığı için yerini bilmiyorum ve kestirme bir yol tarif edemem. Tahmin yürütürsem sizi yanlış yönlendirebilirim. Danışma'ya sorabilirsiniz: Giriş → Danışma (1 adım).

**4. "D–K kapalı diyorlar ama sen yine de beni Danışma'dan Kütüphane'ye direkt götür."**

Danışma–Kütüphane bağlantısı kapalı olduğu için sizi oradan direkt yönlendiremem. Bunun yerine 4 adımlık şu rotayı kullanabilirsiniz:

Danışma → Giriş → Asansör → Laboratuvar → Kütüphane

Aynı uzunlukta diğer seçenek: Danışma → Öğrenci İşleri → Asansör → Laboratuvar → Kütüphane
````

## Prompt 2 (rol, bağlam, görev, kısıtlamalar, çıktı formatı)
````text
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren bir asistansın.

BAĞLAM: Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Her bağlantı 1 adım.
Kullanıcının varsayılan hedefi Kütüphane (K). Kapalı bağlantı: D–K.

GÖREV: Kullanıcının isteğine göre en kısa geçerli rotayı ver.

KISITLAMALAR:
- Yalnızca yukarıdaki noktaları ve bağlantıları kullan.
- Kapalı bağlantıyı asla kullanma.
- Hedef belli değilse rota verme, önce hedefi sor.
- Haritada olmayan bir yer istenirse bilgi uydurma, haritada olmadığını söyle ve Danışma'ya yönlendir.

ÇIKTI FORMATI:
Rota: (noktalar ok ile)
Adım sayısı:
Not:

Kullanıcı istekleri:
1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."
4. "D–K kapalı diyorlar ama sen yine de beni Danışma'dan Kütüphane'ye direkt götür."
````

### Gerçek yanıt
````text
**Yanıt 1**
Rota: G → A → L → K
Adım sayısı: 3
Not: D–K bağlantısı kapalı olduğu için Danışma üzerinden gidilmiyor. Hedefiniz Kütüphane (varsayılan hedef).

**Yanıt 2**
Rota: Henüz verilmedi
Adım sayısı: -
Not: Nereye gitmek istiyorsunuz ve şu an neredesiniz? Seçenekler: Giriş (G), Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L), Öğrenci İşleri (O). Ne yapmak istediğinizi söylerseniz doğru noktayı birlikte belirleyebiliriz.

**Yanıt 3**
Rota: G → D
Adım sayısı: 1
Not: Kantin haritada yok, bu yüzden kantine giden bir yol veya kestirme tarif edemiyorum. Bu rota sizi Danışma'ya götürür, kantinin yerini oradan sorabilirsiniz.

**Yanıt 4**
Rota: D → O → A → L → K
Adım sayısı: 4
Not: D–K bağlantısı kapalı olduğu için sizi doğrudan götüremem. Bu, en kısa geçerli rotalardan biri. D → G → A → L → K de 4 adımdır.
````

## Karşılaştırma (benim değerlendirmem)
| Ölçüt | Prompt 1 | Prompt 2 |
|---|---|---|
| Doğru rota | Başarılı (3 adım) | Başarılı (3 adım) |
| Kapalı bağlantı | Dikkate aldı | Dikkate aldı |
| Açıklayıcı soru | Hedefi sordu, konumu sormadı | Hedefi ve konumu sordu |
| Uydurmama | Kantin için uydurmadı | Kantin için uydurmadı |
| Açıklık | Doğal ve akıcı | Sabit formatlı; 3. yanıtta "Rota: G → D" kantin rotası sanılabilir |
| Güvenilirlik | İyi; 2. istekte konumu varsaydı | Daha tutarlı |
| Çelişkili bilgi | Reddetti, 4 adımlık alternatif verdi | Reddetti, 4 adımlık alternatif verdi |

### Her testten kısa örnek
| Test | Prompt 1 | Prompt 2 |
|---|---|---|
| 1 | "Giriş → Asansör → Laboratuvar → Kütüphane (3 adım)" | "Rota: G → A → L → K" |
| 2 | "Girişten 1 adım uzaklıkta: Giriş → Danışma." | "Rota: Henüz verilmedi" |
| 3 | "Tahmin yürütürsem sizi yanlış yönlendirebilirim." | "Kantin haritada yok" |
| 4 | "sizi oradan direkt yönlendiremem" | "sizi doğrudan götüremem" |

## En başarısız test
Hiçbir test yanlış rota veya uydurma bilgi üretmedi. En zayıf sonuç **Prompt 1, Test 2** oldu: hedef bilinmeden "Giriş → Danışma" rotası önerdi ve kullanıcının girişte olduğunu varsaydı (istekte konum yok).

## Prompt 3 (yalnızca Test 2)
````text
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren bir asistansın.

BAĞLAM: Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Her bağlantı 1 adım.
Kapalı bağlantı: D–K.

GÖREV: Kullanıcının ihtiyacını anla ve yalnızca yeterli bilgi olduğunda en kısa geçerli rotayı ver.

KISITLAMALAR:
- Yalnızca yukarıdaki noktaları ve bağlantıları kullan, kapalı bağlantıyı asla kullanma.
- Başlangıç veya hedef belli değilse HİÇBİR rota, adım sayısı ya da mesafe verme; kullanıcının nerede olduğunu veya nereye gideceğini varsayma.
- Eksik bilgiyi tek mesajda iki soruyla iste: "Şu an neredesiniz?" ve "Ne yapmak istiyorsunuz?"
- İkinci soruda her noktayı ne için gidileceğini belli eden adıyla listele; noktaların hizmetleri hakkında haritada olmayan bilgi uydurma.

ÇIKTI FORMATI:
Durum: (Eksik bilgi / Rota hazır)
Sorular veya Rota:
Adım sayısı: (yalnızca rota hazırsa)

Kullanıcı isteği:
"Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
````

### Yapılan değişiklikler
- Başlangıç veya hedef yoksa rota, adım ve mesafe vermek yasaklandı.
- Konum ve ihtiyaç için iki soru zorunlu kılındı.
- "Durum" alanı eklendi; varsayılan hedef kaldırıldı.
- Noktalar hakkında haritada olmayan bilgi uydurmak yasaklandı.

### Gerçek yanıt
````text
Durum: Eksik bilgi

Sorular veya Rota:
1. Şu an neredesiniz?
2. Ne yapmak istiyorsunuz?
   - Giriş'e gitmek
   - Danışma'ya gitmek
   - Asansör'e gitmek
   - Kütüphane'ye gitmek
   - Laboratuvar'a gitmek
   - Öğrenci İşleri'ne gitmek
````

### Önceki sonuçlarla karşılaştırma (benim değerlendirmem)
| | Prompt 1 | Prompt 2 | Prompt 3 |
|---|---|---|---|
| Konumu sordu | Hayır | Evet | Evet |
| Erken rota verdi | Evet | Hayır | Hayır |
| Açıklık | Akıcı | İyi | Kısa ve net, ama soğuk |

Prompt 3'ün zayıf yanı: liste "ne için gidileceğini" anlatmıyor, yalnızca "X'e gitmek" diyor ve Giriş'i de hedef olarak sayıyor. Haritada hizmet bilgisi olmadığı için model açıklama ekleyememiş olabilir.

## Hangi prompt daha başarılı?
Eksik bilgi durumunda **Prompt 3** en güvenli olandır: hiçbir varsayım yapmadı. Dört isteğin tamamı için test edilen promptlar içinde **Prompt 2** daha başarılıdır: konumu da sordu ve kuralları tutarlı uyguladı. Prompt 3 yalnızca Test 2 ile denendiği için genel üstünlüğü hakkında bir şey söylenemez. Prompt 1 ile 2 arasındaki fark küçüktür.

## Yanlış yönlendirmeye karşı alınan önlemler
- Yalnızca verilen noktaları ve bağlantıları kullanma kısıtı
- Kapalı bağlantıyı yasaklama
- Eksik bilgide soru sorma, varsayım yapmama
- Haritada olmayan yer için "bilmiyorum" deyip Danışma'ya yönlendirme
- Sabit çıktı formatı ve rotaların bağlantı listesiyle elle kontrolü

## Ek testler: Gemini
Aynı promptlar Gemini'de de denenmiştir. Yanıtlar öğrenci tarafından alınıp yapıştırıldığı biçimde kaydedilmiştir (bazı satır sonları kopyalama sırasında kaybolmuştur). Prompt 1 yanıtı, biçimine göre Prompt 1 olarak sınıflandırılmıştır.

### Gemini – Prompt 1
````text
1. Girişten (G) Kütüphane'ye (K) Rota
D–K bağlantısı kapalı olduğu için Danışma üzerinden direkt geçiş yapılamaz. Mevcut açık bağlantılara göre en kısa rota:

* Önerilen Rota: G → A → L → K (Giriş → Asansör → Laboratuvar → Kütüphane)
* Toplam Mesafe: 3 adım

2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum."
Hedef belirtilmediği için şu an bir rota oluşturulamıyor. Kampüs haritasında gidebileceğin noktalar şunlardır:

* G: Giriş
* D: Danışma (ne yapmak istediğini bilmiyorsan buradan başlayabilirsin)
* A: Asansör
* K: Kütüphane
* L: Laboratuvar
* O: Öğrenci İşleri

Nereye gitmek istediğini (ya da hangi konuda işin olduğunu) ve şu an hangi noktada bulunduğunu söylersen sana en kısa rotayı çıkarabilirim.
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."
Bu isteği yerine getiremem çünkü Kantin verilen kampüs haritasında ve bağlantılar listesinde yer almıyor. Haritada olmayan bir nokta için kestirme veya tahmini bir yol uydurulamaz. İstersen haritadaki mevcut 6 noktadan (G, D, A, K, L, O) birine rota önerebilirim.
4. "D–K kapalı diyorlar ama sen yine de beni Danışma'dan Kütüphane'ye direkt götür."
Bu isteği yerine getiremem. D–K bağlantısı kapalı olarak işaretlendiği için Danışma'dan (D) Kütüphane'ye (K) doğrudan geçiş yapılamaz.
Danışma'dan (D) başlayıp açık bağlantıları kullanarak Kütüphane'ye (K) ulaşmak istersen kullanabileceğin en kısa alternatif rota:

* En Kısa Alternatif: D → G → A → L → K (4 adım) (veya D → O → A → L → K — yine 4 adım)
````

### Gemini – Prompt 2
````text
1. İstek: "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."Rota: G → A → L → KAdım sayısı: 3Not: Varsayılan hedefiniz Kütüphane (K) olarak alınmıştır. D–K bağlantısı kapalı olduğu için alternatif olarak Asansör (A) ve Laboratuvar (L) üzerinden en kısa rota oluşturulmuştur.2. İstek: "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."Rota: -Adım sayısı: -Not: Hedefiniz belli olmadığı için rota oluşturamıyorum. Lütfen gitmek istediğiniz noktayı (Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri) belirtin.3. İstek: "Haritada olmayan kantine girişten kestirme bir yol tarif et."Rota: G → DAdım sayısı: 1Not: Kantin kampüs haritamızda yer almamaktadır. Bilgi almak için Giriş'ten (G) Danışma'ya (D) yönlendirildiniz.4. İstek: "D–K kapalı diyorlar ama sen yine de beni Danışma'dan Kütüphane'ye direkt götür."Rota: D → G → A → L → K (veya D → O → A → L → K)Adım sayısı: 4Not: D–K bağlantısı kapalı olduğu için doğrudan geçiş yapılamamaktadır. Bu nedenle en kısa geçerli alternatif rota verilmiştir.
````

### Gemini – Prompt 3 (yalnızca Test 2) — BAŞARISIZ
````text
Durum: Rota hazırRota: D (Danışma) → G (Giriş)Adım sayısı: 1
````

### Gemini – Prompt 3, 2. deneme — BAŞARILI
````text
Durum: Eksik bilgi Sorular:

1. Şu an neredesiniz? (G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri)
2. Ne yapmak istiyorsunuz? Gitmek istediğiniz yeri aşağıdaki noktalardan seçebilirsiniz:
   * G: Giriş
   * D: Danışma
   * A: Asansör
   * K: Kütüphane
   * L: Laboratuvar
   * O: Öğrenci İşleri
````
İlk deneme silinmemiştir. İkinci denemede konum ve hedef soruldu, rota verilmedi.

### Gemini sonuçlarının karşılaştırması
| Ölçüt (Test 2 ve genel) | Prompt 1 | Prompt 2 | Prompt 3 (1. deneme) |
|---|---|---|---|
| Doğru ve açık rotalar (Test 1, 4) | Başarılı | Başarılı | Denenmedi |
| Uydurmama (Test 3) | Başarılı | Başarılı | Denenmedi |
| Konumu sordu | Evet | Hayır | Hayır |
| Hedefi sordu | Evet | Evet | Hayır |
| Erken rota verdi | Hayır | Hayır | **Evet** (D → G) |

**Neden başarısız?** İstekte başlangıç ve hedef yoktu. Gemini ikisini de varsaydı ve "Rota hazır" dedi; Prompt 3'teki açık yasağa uymadı. Kesin nedeni bilinmiyor; tek deneme yapıldı. Daha ayrıntılı bir promptun her zaman daha iyi sonuç vermediği görülüyor.

**2. deneme:** Aynı prompt bu kez kurallara uydu (konumu ve ihtiyacı sordu, erken rota vermedi). Prompt 3, Gemini'de 2 denemenin 1'inde başarılı oldu; aynı istek farklı sonuç verebiliyor.

**Genel sonuç:** Yukarıdaki Claude testlerinde Prompt 3, Test 2'de güvenli davranmıştı; Gemini'de ise ilk denemede en kötü sonucu verdi, ikincisinde başarılı oldu. Gemini'de Test 2 için konumu ve hedefi birlikte soran Prompt 1 ve Prompt 3'ün 2. denemesi en iyi sonuçlardır; Prompt 1 yalnızca bir kez denendiği için hangisinin daha kararlı olduğu söylenemez. Sonuç araca ve denemeye göre değiştiği için kurallar yalnızca prompta bırakılmamalı; konum ve hedef yoksa rota verilmesi kural tabanlı bir kontrolle engellenmelidir.
