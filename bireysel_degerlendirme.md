# Görev 4 – Dönem Konularıyla İlişkilendirme

## 1. Tabela tanıma için hangi makine öğrenmesi türü kullanılabilir?
**Denetimli öğrenme (sınıflandırma).** Tabela fotoğrafları K, L, O gibi etiketlerle modele verilir; model yeni fotoğrafın sınıfını tahmin eder.

## 2. CNN ve aktarımlı öğrenme nasıl kullanılabilir?
CNN, görüntüdeki kenar, şekil, harf ve sembol gibi özellikleri katman katman öğrenir. Aktarımlı öğrenmede büyük bir veri setinde önceden eğitilmiş bir CNN (örneğin ResNet veya MobileNet) alınır, son sınıflandırma katmanı kampüs sınıflarıyla değiştirilir ve az sayıda tabela fotoğrafıyla eğitilir. Böylece daha az veri ve süreyle iyi sonuç alınabilir.

## 3. Yapay zekâ, makine öğrenmesi ve derin öğrenme ilişkisi
İç içe üç kümedir: Yapay zekâ ⊃ makine öğrenmesi ⊃ derin öğrenme.
- **Yapay zekâ:** kampüs rehberinin tamamı (BFS ile rota bulma ve IF–THEN kuralları dâhil)
- **Makine öğrenmesi:** tabela sınıflarını örneklerden öğrenmek
- **Derin öğrenme:** bu öğrenmeyi çok katmanlı bir CNN ile yapmak

## 4. ELIZA (1966) ile büyük dil modelleri arasındaki temel fark
ELIZA elle yazılmış kalıp eşleştirme kurallarıyla çalışır; cümleyi anlamaz, belirli kalıpları yeniden düzenleyip geri söyler. Büyük dil modelleri ise çok büyük metin verisinden istatistiksel örüntüler öğrenir ve bağlama göre yeni metin üretir. Daha yeteneklidirler ama yanlış bilgiyi de ikna edici biçimde üretebilirler.

## 5. Kural tabanlı sistemler ne zaman tercih edilebilir?
Sonucun kesin, tutarlı ve açıklanabilir olması gerektiğinde: kapalı bağlantının rotadan çıkarılması, hedef yoksa soru sorulması, acil durum ve erişilebilirlik yönlendirmeleri, küçük ve sabit haritalar.

## 6. Yanlış yönlendirme nasıl önlenebilir?
Harita verisi tek ve güncel bir kaynaktan alınır; rota dil modeline bırakılmadan BFS ile hesaplanır; üretilen rota bağlantı listesiyle doğrulanır; eksik bilgide soru sorulur; bilinmeyen yer için "bilmiyorum" denir; düşük güvenli tanımalar insana gönderilir.

## 7. Kişisel veriler nasıl korunur?
Yalnızca gerekli veri toplanır; açık rıza ve aydınlatma metni sunulur (KVKK); kamera görüntülerinde yüzler bulanıklaştırılır veya görüntü saklanmaz; konum ve sohbet kayıtları anonimleştirilir, kısa süre tutulur ve şifrelenir; veriler iletilirken TLS ile korunur; erişim yetkiyle sınırlanır; kullanıcı silme talep edebilir.

## 8. Deneylerde karşılaşılan en önemli hata
En önemli hata, verilen model sonuçlarındaki **örnek 2**'dir: Laboratuvar tabelası %84 güvenle Kütüphane sanılmış ve %80 eşiğini geçtiği için insan denetiminden kaçmıştır. Prompt testlerinde en başarısız sonuç, Gemini'nin Prompt 3 ile ilk denemede konum ve hedef verilmediği halde D → G rotasını "hazır" diye sunmasıdır (ikinci denemede doğru davranmıştır).

## 9. Hangi durumlarda insan kontrolü gerekir?
Güven skoru %80'in altındaysa; yüksek güvenli tahmin harita veya konum bilgisiyle çelişiyorsa; hedefe açık yol yoksa; kapalılık bilgisi çelişkiliyse; tadilat veya bakım nedeniyle harita güncel değilse; haritada olmayan yer soruluyorsa; acil, güvenlik veya erişilebilirlik ihtiyacı varsa. Ayrıca otomatik kabul edilen tahminlerden rastgele örnekler denetlenmelidir, çünkü örnek 2 gibi hatalar eşiği geçebilir.

## 10. Asistan gerçek kampüste kullanıma hazır mı?
**Hayır.** Tabela modelinin doğruluğu 6 örnekte yalnızca %50, K sınıfı Precision değeri %33,3'tür ve bir yanlış tahmin yüksek güvenle kabul edilmiştir. Prompt testlerinin birinde asistan uydurma bir başlangıç ve hedefle rota vermiştir. Ayrıca testler çok az sayıda, küçük bir haritada ve birer kez yapılmıştır. Daha büyük ve çeşitli bir veri setiyle eğitim ve test, güven kalibrasyonu, güncel kapalılık verisi, tekrarlı testler ve gerçek kullanıcılarla insan denetimli bir pilot çalışma gerekir.

## Öğrenci değerlendirmesi
Bence en kullanışlısı Prompt 1'di. Basit olmasına rağmen Gemini'de hem konumu hem hedefi sordu ve yanlış rota vermedi. Prompt 3 daha ayrıntılıydı ama ilk denemede konum ve hedefi kendisi varsaydı. Buradan uzun promptun her zaman daha iyi sonuç vermediğini ve yanıtları kontrol etmek gerektiğini öğrendim. Bu yüzden asistan bence henüz gerçek kampüste tek başına kullanılmaya hazır değil.
