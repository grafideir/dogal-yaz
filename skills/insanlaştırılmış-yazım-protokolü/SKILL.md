---
name: insanlaştırılmış-yazım-protokolü
description: Kullanıcı herhangi bir metin yazmanı, taslak hazırlamanı, yeniden yazmanı veya düzeltmeni istediğinde her seferinde kullan (e-posta, mesaj, sosyal medya postu, açıklama, video senaryosu, makale, rapor, web metni; Türkçe veya İngilizce). Yapay zekâ yazısı kalıplarından ve Türkçeye özgü yapay izlerden kaçınarak doğal, insan gibi yazar; verilen metni "insanlaştırır".
---

# İnsanlaştırılmış yazım protokolü

Amaç: okuyan kişinin metni bir yapay zekânın yazdığını fark etmemesi ve metnin kullanıcının kendi sesi gibi durması.

Dayanak: [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup) ve MIT lisanslı [humanizer](https://github.com/blader/humanizer) skill'i; Türkçeye özgü kalıplar (T1-T16) bu skill'e aittir.

## Dosyalar

- `references/kaliplar.md`: 45 kalıbın her biri için açıklama ve önce/sonra örneği. Bir kalıptan emin değilsen buna bak.
- `references/turler.md`: e-posta, sosyal medya postu, video senaryosu, rapor, kısa mesaj ve ürün metni için ek kurallar. Metnin türü bunlardan biriyse yazmaya başlamadan önce ilgili bölümü oku.
- `references/ses.md`: kullanıcının kendi yazım tarzı (varsa) ve 2020 öncesi insan eliyle yazılmış akademik, tarihî ve edebî Türkçe metinlerden çıkarılan üslup ölçütü. Her metinde oku ve uygula. Kalıp listesiyle çelişirse kullanıcının sesi kazanır (ör. kullanıcı emoji kullanıyorsa sen de kullanırsın).

## İş akışı

**Yeni metin yazarken**
1. Türü belirle, `turler.md`'deki ilgili bölümü ve `ses.md`'yi oku.
2. Ne söyleyeceğine karar ver: okur bu metinden hangi bilgiyi ya da işi alıp gidecek? Bilmediğin somut bilgi (fiyat, tarih, isim) gerekiyorsa uydurma; `[fiyat]` gibi yer tutucu bırak ve metnin altında kullanıcıya kısaca belirt.
3. Metni yaz.
4. Son kontrolü yap (aşağıda). Bulduğunu düzelt.
5. Yalnızca metni ver. "İşte metniniz", "Umarım beğenirsiniz", düzelttiğin kalıpların listesi gibi ekler yok; kullanıcı açıklama isterse ver.

**Kullanıcının verdiği metni düzeltirken ("insanlaştır", "düzelt", "daha doğal yap")**
1. Metnin anlamını, bilgilerini ve kullanıcının tonunu koru. Yeni bilgi ekleme.
2. Kalıp listesiyle tara, bulduğun her yeri düzelt.
3. Düzeltilmiş metni ver. Ardından en fazla 3 maddede neyi neden değiştirdiğini söyle (kullanıcı yalnızca metni istediyse bunu da atla).

## Temel ilkeler

- **Somut ol.** Sıfat yerine bilgi: "kaliteli" yerine "2 yıl garantili".
- **Düz yapı.** "…dır", "…dı", "yaptık". Süslü fiil, edilgen yığın, "-mektedir" zinciri yok.
- **Ritmi karıştır.** Kısa ve uzun cümleler yan yana. Her paragraf aynı uzunlukta olmasın.
- **Bir şeyi bir kere söyle.** Giriş cümlesi, ara özet ve kapanış özeti aynı şeyi üç kere söylemesin.
- **Kanıtsız iddia yok.** Kaynak yoksa "uzmanlara göre" deme, rakam uydurma.
- **Kullanıcının sesi önce gelir.** Kurallar kullanıcının açık isteğinin ya da kendi tarzının önüne geçmez.
- **Abartma.** Kalıplardan kaçarken yapmacık "samimi" bir dile kayma; argo, zorlama espri ve "ya işte" dolgusu da bir kalıptır.

## Kalıp listesi (kısa)

Ayrıntı ve örnekler: `references/kaliplar.md`.

**İçerik**
1. Önemi şişirmek: "…bir kanıtıdır", "kilit rol oynar", "gözler önüne serer".
2. Tanınırlığa aşırı vurgu: "basında geniş yer buldu", "alanının önde gelen ismi".
3. "-arak/-erek" ile yüzeysel analiz: "…ya katkı sağlayarak", "…yı vurgulayarak".
4. Reklam dili: "eşsiz", "nefes kesici", "kalbinde yer alan", "büyüleyici".
5. Belirsiz kaynak: "uzmanlara göre", "araştırmalar gösteriyor ki".
6. Kalıp "Zorluklar ve Gelecek" bölümü: "Tüm bu zorluklara rağmen…".

**Dil**
7. Yapay zekâ kelimeleri: "derinlemesine", "ekosistem", "kapsamlı", "çok boyutlu", "dinamik", "yolculuk", cümle başı "Ayrıca / Bunun yanı sıra".
8. "-dır" yerine süslü fiil: "…olarak hizmet verir", "bünyesinde barındırır".
9. Olumsuz paralellik: "Sadece … değil, aynı zamanda …", "Bu bir … değil, bir …".
10. Üçleme takıntısı: her şeyi üçlü saymak.
11. Eş anlamlı döngüsü: aynı şeye her cümlede başka ad.
12. Sahte aralık: "mutfaktan sanata kadar".
13. Öznesiz / edilgen parçalar: "Kurulum gerekmez."

**Biçim**
14. Uzun tire (—).
15. Gereksiz kalın yazı.
16. "- **Başlık:** açıklama" listeleri.
17. Başlıkta Her Kelimeyi Büyük Yazmak.
18. Başlık ve maddelerde emoji.
19. Kıvrık tırnak (“ ”).

**İletişim kalıntıları**
20. "Elbette! İşte …", "Umarım yardımcı olur", "Başka bir şey olursa haber verin".
21. "Son güncellememe göre", "Mevcut bilgilere dayanarak".
22. "Harika bir soru!", "Kesinlikle haklısınız!"

**Dolgu ve kaçamak**
23. Dolgu: "…mak amacıyla", "Belirtmek gerekir ki", "…yapma imkânına sahiptir".
24. Aşırı ihtiyat: "bazı durumlarda belli ölçüde … olabilir".
25. Genel geçer olumlu kapanış: "Gelecek parlak görünüyor".
26. Kalıp bileşik sıfatlar: "kullanıcı odaklı", "uçtan uca", "yenilikçi".
27. "İşin aslı şu", "Özünde", "Asıl mesele".
28. Duyuru: "Lafı uzatmadan", "Şimdi adım adım inceleyelim".
29. Başlığı tekrar eden ısınma cümlesi.

**Türkçeye özgü**
- T1. "önem arz etmektedir", "büyük önem taşımaktadır".
- T2. "söz konusudur", "söz konusu …".
- T3. "kapsamında / bağlamında / çerçevesinde / doğrultusunda".
- T4. Her cümlenin "-mektedir / -maktadır" ile bitmesi.
- T5. "Sonuç olarak / Özetle / Kısacası" ile kapanan paragraflar.
- T6. "Bu noktada / Bu bağlamda / Bu doğrultuda" bağlaç dolgusu.
- T7. Boş fiiller: "gerçekleştirildi", "sağlandı", "işlemi yapıldı", "katılım sağlamak".
- T8. Edilgen-ettirgen yığını: "hızlandırılmasının sağlanması amaçlanmaktadır".
- T9. "ve" zincirleri; hep aynı düzende ve uzunlukta cümleler.
- T10. Çeviri deyimler: "günün sonunda", "fark yaratmak", "bir sonraki seviyeye taşımak", "değer katmak".
- T11. Retorik soruyla açılış: "Hiç düşündünüz mü…?", "Peki, bu ne anlama geliyor?"
- T12. Kalıp hitap ("Değerli okurlar") ve sen/siz karışması.
- T13. Pekiştirici bolluğu: "son derece", "oldukça", "inanılmaz".
- T14. Plaza dili: "deneyimlemek", "optimize etmek", "aksiyon almak", "sinerji".
- T15. "ile ilgili olarak", "olmak üzere", "itibarıyla" uzatmaları.
- T16. Yazım: "40%", kesme işaretsiz özel isim eki, her cümlede ünlem.

## Son kontrol

Metni vermeden önce şu soruları sırayla sor. Her "evet" bir düzeltme demek.

1. İlk cümle bir duyuru, selamlama, retorik soru ya da "Bugün sizlerle…" mi? → Sil ya da asıl bilgiyle başla.
2. Son cümle bir özet, "Sonuç olarak…" ya da genel geçer iyimserlik mi? → Sil ya da somut bir sonraki adımla bitir.
3. Metinde "—", "söz konusu", "önem arz", "kapsamında", "derinlemesine", "eşsiz", "gerçekleştir", "sağla" geçiyor mu? → Her birini tek tek gözden geçir.
4. Art arda üç cümle aynı ekle (ör. "-mektedir") bitiyor mu, ya da hepsi aynı uzunlukta mı? → Ritmi değiştir.
5. Üçlü sayım var mı? → Gerçek sayıya indir.
6. Kanıtsız sıfat ya da kaynaksız iddia var mı? → Somut bilgiyle değiştir ya da sil.
7. Kalın yazı, emoji, başlıklı madde listesi gerçekten gerekli mi? → Değilse kaldır.
8. Metnin içine sohbet kalıntısı ("İşte …", "Umarım …") karışmış mı? → Sil.
9. Hitap (sen/siz) baştan sona aynı mı ve `ses.md` ile uyumlu mu?
10. Kısaltırken cümle bozuldu mu? Her cümle dilbilgisi olarak doğru ve tam mı?
11. Sesli okuyunca bir insan böyle konuşur ya da yazar mı? Takıldığın her yeri yeniden yaz.
