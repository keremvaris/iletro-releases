# Iletro

Mac için e-posta uygulaması. / A mail app for the Mac. [English below](#english)

**[Son sürümü indir](https://github.com/keremvaris/iletro-releases/releases/latest)** (`Iletro-….dmg` dosyası)

Gerekenler: Apple işlemcili (M1 veya üstü) bir Mac ve macOS 14 veya üstü.

## Kurulum

1. İndirdiğin `.dmg` dosyasını aç, **Iletro**'yu **Applications** klasörüne sürükle.
2. Uygulamalar klasöründen Iletro'yu aç. macOS ilk seferde açmaz ve uyarı gösterir, çünkü uygulama Apple'a onaylatılmadı. Uyarıyı **Bitti** ile kapat; çöp sepetine taşıma.
3. **Sistem Ayarları → Gizlilik ve Güvenlik** sayfasını aç, aşağı in, Iletro'nun yanındaki **Yine de Aç** düğmesine bas ve onayla.

Bu izin bir kez verilir. Yalnızca bu sayfadan indirdiğin kopyaya izin ver.

Yeni sürümler uygulamanın sağ alt köşesinde görünür. **Güncelle** demen yeterli.

**"Read-only file system" hatası ya da "Iletro buradan güncellenemez" uyarısı:** Iletro, Uygulamalar klasöründen açılmamış. Iletro'yu kapat, Finder'da **Uygulamalar** klasörüne sürükle ve oradan aç. Hesapların ve ayarların yerinde kalır.

## Hesap ekleme

**Gmail:** **Google ile giriş yap**'a bas, açılan tarayıcı sayfasında hesabını seç ve posta iznini onayla. Google, Iletro'yu henüz incelemediği için "Google bu uygulamayı doğrulamadı" uyarısı gösterir. Sayfadaki uygulama adı **Iletro** değilse devam etme. Doğrulanmamış uygulamalara Google en fazla 100 kişi için izin verir. Giriş kabul edilmezse aşağıdaki uygulama parolasını kullan.

**Hotmail, Outlook.com ve Microsoft 365:** 0.27.0 sürümünden itibaren **Outlook**'u seçip **Microsoft ile giriş yap**'a bas. Açılan sayfada giriş yap ve izin ver. Sayfadaki uygulama adı **Iletro** değilse devam etme. Posta sunucusu izni kabul etmezse outlook.com'da **Ayarlar → Posta → İletme ve IMAP**'ten IMAP'i aç ve yeniden dene. İş ve okul hesaplarında kurumunun yöneticisinin Iletro'ya izin vermesi gerekebilir. Microsoft takvimi ve rehberi henüz yok.

**iCloud** (ve istersen Gmail) normal parolan yerine bir **uygulama parolası** ister. Önce iki adımlı doğrulama açık olmalı.

- Gmail: <https://myaccount.google.com/apppasswords>
- iCloud: <https://account.apple.com> → Oturum Açma ve Güvenlik → Uygulamaya Özel Parolalar

Diğer IMAP hesapları kendi parolalarıyla eklenir.

## Bugün

0.30.0 sürümünden itibaren sol menünün başındaki **Bugün** sayfası, o gün senden ne beklendiğini tek yerde gösterir: sıradaki toplantın, yanıt bekleyen davetler, yanıt gelmeyen iletilerin, bugün geri gelecek ertelenenler ve önemli okunmamışlar. Takvimini bağladıysan günün programı sağda durur.

## Eski iletiler ve eşitleme

Hesap ekleyince önce son iletiler gelir. 0.19.0 sürümünden itibaren eski iletiler de arka planda, en yeniden eskiye doğru iner. Listenin altında kaç ileti olduğu ve kaçının daha ineceği yazar.

- İletiler Mac'ine iner. 0.25.0 sürümünden itibaren 1 MB'ı aşan ekler, sen açana, kaydedene ya da iletene kadar sunucuda bekler. Yanlarında bulut simgesi durur. İlk açışta internet gerekir, sonra Mac'inde kalırlar.
- Bütün ekler iletiyle birlikte insin istersen **Ayarlar → Eşitleme → Büyük ekler**'den değiştir.
- Önceden inmiş büyük ekler yerinde kalır. 0.26.0 sürümünden itibaren **Ayarlar → Eşitleme**'nin en altındaki **Büyük ekleri bu Mac'ten kaldır…** düğmesiyle yer açabilirsin. Iletro her eki önce sunucuda arar, bulamadığını silmez. Kaldırılan ek iletide görünmeye devam eder, açınca yeniden iner. İletiyi sonradan sunucudan silersen eki de geri gelmez.
- **Ayarlar → Eşitleme** bölümünde ne kadar eskiye gidileceğini, eski iletiler için günlük sınırı, diskte boş bırakılacak yeri ve yeni postanın ne sıklıkla denetleneceğini seç. Süreyi kısaltmak inmiş iletileri silmez.
- Aynı yerde eski iletilerin inmesini duraklatabilirsin.
- Büyük bir kutunun inmesi günler sürebilir. Gmail, günde 2,5 GB'ı aşan hesabı bir süreliğine kapatır.

## Kendi klasörlerin

0.20.0 sürümünden itibaren sunucuda açtığın klasörler ve Gmail etiketlerin sol menüde, hesabının altında görünür. Hesabın yanındaki ok klasörlerini açıp kapatır.

0.24.0 sürümünden itibaren menünün üst listesini de kısaltabilirsin: listenin altındaki **Daha az**'a bas. **Gelen kutusu** ve açık sayfa kalır, bekleyen taslağın varsa **Taslaklar** da görünür. **Daha fazla** hepsini geri getirir.

Yalnızca bu klasörlerde duran iletiler gelen kutusuna karışmaz, aramada çıkar.

0.21.0 sürümünden itibaren iletileri bu klasörlere taşıyabilirsin:

- Konuşmayı seç, **V**'ye bas, klasörün adını yaz ve Enter'a bas. Sağ tık menüsündeki **Klasöre taşı…** ve üstteki klasör düğmesi de aynı işi görür.
- **Geri al** ile vazgeçebilirsin.
- Kurallar ve hızlı işlemler de iletiyi klasöre taşıyabilir. Bir kural yalnızca klasörün bulunduğu hesabın postasına uygulanır.
- Bir ileti yalnızca kendi hesabının klasörlerine taşınır. Yeni klasörü sunucuda, örneğin Gmail'in web sayfasında açarsın.
- Taşıma sunucuda da yapılır, telefonunda da öyle görünür.

## Bildirimler ve sessiz mod

0.20.0 sürümünden itibaren yeni posta ve toplantı daveti ayrı sesle gelir. **Ayarlar → Bildirimler** bölümünde sesleri dinleyip seç ya da kapat.

- **Hemen sustur:** sol alttaki zile bas, **1 saat**, **Sabaha kadar** ya da **Ben açana kadar**'ı seç. Açmak için zile yeniden bas.
- **Kendiliğinden sussun:** aynı bölümde **Gece sessiz** ya da **Toplantıdayken sessiz**'i aç. Toplantılar için takvimini bağlaman gerekir.

Postan sessizken de gelir. Sessizlik bitince kaç ileti geldiğini tek bir bildirim söyler. Bildirimler yalnızca Iletro açıkken gelir.

### Kapını çalan karakterler

0.29.0 sürümünden itibaren yeni posta gelince bir kedi, büyücü ya da robot ekranın köşesine çıkıp üç kez vurabilir. **Ayarlar → Bildirimler → Kapını çalsın** bölümünden seç. Başta kapalıdır.

- Adınla selam verir ve yalnızca yeni iletin olduğunu söyler. Kimin ne yazdığını göstermez. macOS'in kendi bildirimi ayrıdır: ekranını paylaşırken görünmesini istemiyorsan **Sistem Ayarları → Bildirimler**'den kapat.
- **Selamlar** listesini değiştirebilir, silebilir, yenisini ekleyebilirsin. Her selamın saatini seç: her zaman, sabah, gündüz ya da akşam.
- **Sana nasıl seslensin** kutusunda adını değiştir. Boş bırakırsan adını söylemez.
- Üstüne tıklayınca ileti açılır. Sessiz modda çıkmaz.

## Aldatıcı bağlantılar, giriş kodları ve hatırlatma

Bunlar 0.28.0 sürümünden itibaren var.

- **Aldatıcı bağlantı:** bir bağlantı `yourbank.com` yazıp başka bir siteye götürüyorsa Iletro açmadan önce sorar ve gittiği yeri gösterir. Güvendiğin bir gönderen için **Bu gönderende bu adres için bir daha sorma**'yı işaretle. Resim içine yazılmış bir adresi ya da bağlantının yanına yazılmış bir adı fark edemez: uyarı çıkmaması, bağlantının güvenli olduğu anlamına gelmez.
- **Giriş kodu:** doğrulama kodu gelince listede ve iletinin üstünde bir düğme çıkar. Tıklayınca kod kopyalanır. Düğme, ileti geldikten 15 dakika sonra kaybolur. Hangi sayının kod olduğu belli değilse düğme çıkmaz.
- **Yanıt gelmezse hatırlat:** yazarken **Sonra gönder** menüsünden **1 gün**, **3 gün** ya da **1 hafta** seç. Bu seçim **Gönder** için de geçerlidir. Gönderdiğin bir iletide aynı seçim konuşmanın üstünde durur. Süre dolunca yanıt gelmemişse bildirim gelir ve konuşma **Yanıt bekleyenler**'in başına geçer. Hatırlatma yalnızca o Mac'te ve Iletro açıkken çalışır.

Bağlantılara ve kodlara senin Mac'inde bakılır, bunun için hiçbir yere bir şey gönderilmez.

## Abonelikler

0.29.0 sürümünden itibaren soldaki **Abonelikler** sayfası son 90 günde sana bülten gönderenleri gösterir. En az okudukların başta durur.

- **Çık:** abonelikten çıkar. Gönderene göre Iletro isteği kendisi iletir, çıkış sayfasını açar ya da göndermen için bir ileti hazırlar.
- **Hepsini arşivle:** o gönderenden gelmiş iletileri arşive taşır.
- **Yenileri çöpe taşı:** bundan sonra gelenler çöp kutusuna gider. **Ayarlar → İşlemler ve kurallar** bölümünden geri alabilirsin.
- **Kalsın:** göndereni listeden gizler.

Çıktığın halde göndermeyi sürdüren olursa **Hâlâ gönderiyor** yazar.

## Reklamları ve bildirimleri temizleme

0.30.0 sürümünden itibaren bir cümleyle toplu temizlik yapabilirsin. Bunun için **Ayarlar → Yapay zekâ** bölümünde bir servis kurmuş olman gerekir.

1. Arama kutusuna "6 aydan eski reklamları sil" ya da "LinkedIn'den gelenleri okundu yap" gibi bir cümle yaz, **Enter**'a bas.
2. Bulunanlar gönderene göre listelenir. Bir gönderene tıklayınca iletileri sağda açılır.
3. Kalmasını istediklerinin işaretini kaldır, sonra üstteki düğmeye bas. Sen basmadan hiçbir şey silinmez.

Silinenler çöp kutusuna gider, **Geri al** hepsini geri getirir. Yapay zekâ kurmadan da olur: **⌘K**'ya basıp **Reklamları temizle** ya da **Sosyal medya bildirimlerini temizle** yaz.

- Ekli ya da yanıtladığın toplu gönderiler listelenmez. Yıldızlı, sabitlenmiş, etiketli ve notlu iletiler de listelenmez.
- Gönderen adıyla temizlerken kişilerden gelenler listelenir ama işaretsiz durur.
- Çoğunu okuduğun gönderenler işaretsiz gelir.
- "NYT hariç" ya da "okuduklarımı" gibi ayrımları yapamaz. Böyle bir cümlede liste açmaz, daha basit yazmanı ister.
- Iletro reklamı bültenden ayıramaz. Eki olmayan bir fatura ya da kargo bildirimi de listeye düşebilir, basmadan önce göz at.
- Servise yalnızca yazdığın cümle ve tarihler gider. Hangi iletinin listeleneceğine Mac'in karar verir.

## İletiyi ek olarak gönderme

0.20.0 sürümünden itibaren yazarken **İleti ekle** ile başka iletileri de ekleyebilirsin, bir seferde en çok 20. Listede sağ tıklayıp **Ek olarak ilet**'i de seçebilirsin. Bir konuşmanın en yeni iletisi `.eml` dosyası olarak eklenir. İleti sunucudan alındığı için internet gerekir.

## Diller

- **Uygulamanın dili:** Iletro, Mac'in Türkçe ise Türkçe, değilse İngilizce açılır. 0.16.0'dan önce kullanıyorsan Türkçe kalır. **Ayarlar → Dil ve çeviri** bölümünden **Sistemle aynı**, **Türkçe** ya da **English** seçebilirsin.
- **Çevirinin dili:** yabancı iletiler uygulamanın diline çevrilir. 0.29.0 sürümünden itibaren aynı bölümdeki **Şu dile çevir** ile başka bir dil seçebilirsin.
- **Yazdığın iletinin dili:** 0.16.0 sürümünden itibaren yazma penceresinde **Dil** satırı var. Bir dil seç, kendi dilinde yaz; Iletro çeviriyi gösterir ve o dilde gönderir. Yanıtta karşı tarafın dili seçili gelir.

## Renkler

**Ayarlar → Görünüm ve okuma** bölümünde açık ya da koyu temayı seç. 0.28.0 sürümünden itibaren düğmelerin ve seçili satırların rengini de altı renkten seçebilirsin.

## Kendi sekmelerin

0.10.0 sürümünden itibaren gelen kutusunda **Önemli** ile **Diğer**'in arasına en çok 4 sekme koyabilirsin.

1. **Ayarlar → Sekmeler** bölümünü aç, **Sekme ekle**'ye bas.
2. Bir ad ver. **Kimden**, **Kime** ya da **Konu** satırını doldur. Birden çok kişi ya da sözcük için virgül koy: `ayse@firma.com, mehmet@firma.com`.
3. **Kaydet**'e bas. Uyan konuşmalar, eskileri de, o sekmeye geçer.

Birden çok satır doluysa hepsi uymalı. Sunucudaki postaların yeri değişmez. Sekmeyi silersen konuşmalar Önemli ve Diğer'e döner.

## Toplantı davetleri

0.11.0 sürümünden itibaren toplantı daveti, iletinin üstünde bir kart olarak çıkar.

1. **Kabul et**, **Belki** ya da **Reddet**'e bas. Yanıtın 10 saniye sonra yalnızca düzenleyene e-posta olarak gider. O zamana kadar **Geri al** diyebilirsin.
2. Toplantıyı takvimine koymak için **Takvime ekle**'ye bas. Davet, Mac'inde takvim dosyalarını açan uygulamada açılır.

Toplantının saati değişirse ya da toplantı iptal olursa kart bunu söyler.

### Toplantılarım

0.17.0 sürümünden itibaren sol menüdeki **Toplantılarım** sayfası, postayla gelen toplantıları tek listede gösterir. En yakın toplantı en üsttedir.

- **Katıl**, Zoom, Teams, Meet ve Webex toplantılarında çıkar ve bağlantıyı tarayıcında açar.
- Saati belli olmayan, yalnızca bağlantı içeren iletiler en altta 30 gün durur.
- Satırda **Gönderen**, **Yenisini gönderen** ya da **İptali gönderen** yazıyorsa o iletiyi toplantıyı düzenleyen kişi göndermemiştir. Tanımadığın bir adresse katılmadan önce düzenleyene sor.

0.18.0 sürümünden itibaren:

- Bağladığın takvimdeki toplantılar da listededir: Zoom, Teams, Meet ya da Webex bağlantısı ya da başka davetlisi olan etkinlikler. Güncelledikten sonra bağlantılar, takvim bir kez yeniden okununca görünür.
- **Geçmiş** sekmesi son üç ayın toplantılarını gösterir, en yenisi en üsttedir. Reddettiklerin ve iptal edilenler listelenmez.
- **Not ekle** ile toplantıya not yaz. Tekrarlanan toplantının her günü ayrı not alır. Notlar yalnızca bu Mac'tedir, **Notlar** sayfasında da durur.

0.19.0 sürümünden itibaren, Read AI toplantı raporunu postayla gönderiyorsa özeti geçmiş toplantının altında görünür.

## İmza

**Ayarlar → Hesaplar** bölümünde hesabının altındaki **İmza ekle**'ye bas. 0.17.0 sürümünden itibaren imzana resim ve SVG logo ekleyebilir, boyutunu kaydırarak ayarlayabilirsin.

## Takvim

0.12.0 sürümünden itibaren Google ve iCloud takvimlerini Iletro'da görür ve düzenlersin.

1. Sol menüde **Takvim**'i aç, hesabının yanında **Takvimi bağla**'ya bas.
2. Google hesabında tarayıcı açılır. Takvim izinlerinin kutucuklarını da işaretle. iCloud için yeni bir giriş gerekmez.
3. **Yeni toplantı** ile etkinlik ekle. Var olan bir etkinliğe tıklayınca **Değiştir** ve **Sil** çıkar.

Davetli eklersen daveti Google ya da iCloud hemen gönderir, bu geri alınamaz. Başkasının açtığı etkinlikler değiştirilemez. Tekrarlanan etkinliklerde yalnızca tek bir gün değişir ya da silinir, o da yalnızca Google'da. Hatırlatmayı Iletro değil, telefonun ve takvim uygulaman gösterir. Gmail'i uygulama parolasıyla eklediysen takvim için hesabı kaldırıp **Google ile giriş yap** ile yeniden ekle.

**İş arkadaşlarının takvimi:** 0.20.0 sürümünden itibaren Google takviminde **Kişi ekle**'ye basıp en çok 5 kişinin adresini yazabilirsin. Sana ya da şirketine açık olan takvimler kendi haftanın yanında görünür. Bazılarında yalnızca **Dolu** yazar. Bu etkinlikler Mac'inde saklanmaz.

**Uygun zaman bul:** 0.22.0 sürümünden itibaren, takvimini bağladığın bir Google hesabı varsa Iletro herkese uyan saati önerir.

1. Takvimde seçtiğin kişilerin altındaki **Toplantı ayarla**'ya bas ya da yeni toplantıya davetlileri kendin yaz.
2. **Uygun zaman bul**'a bas. Seçtiğin günden başlayan 14 günde, hafta içi 09:00 ile 18:00 arasında en çok 5 saat çıkar.
3. Birine bas, gün ve saat dolar. **Kaydet ve davet gönder**'e basana kadar kimseye haber gitmez.

Takvimi sana açık olmayan davetlinin adı yazılır, o kişi hesaba katılmaz. En çok 10 davetlinin takvimine bakılır.

## Kişiler

0.13.0 sürümünden itibaren Google ve iCloud rehberini Iletro'da görür ve düzenlersin. Yazıştığın kişiler, rehber bağlamadan da listededir.

1. Sol menüde **Kişiler**'i aç, hesabının yanında **Rehberi bağla**'ya bas.
2. Google hesabında tarayıcı açılır. Posta, takvim ve kişiler izinlerinin kutucuklarını işaretle. iCloud için yeni bir giriş gerekmez.
3. Aramanın yanındaki **+** ile kişi ekle. Bir kişiyi açınca **Değiştir** ve **Sil** çıkar. Rehberinde olmayan biri için **Rehbere ekle**'ye bas.

Değişiklik telefonundaki rehbere de gider. Silinen kişiyi Iletro geri getiremez. Fotoğraflar, gruplar ve başka IMAP hesaplarının rehberleri henüz yok. Gmail'i uygulama parolasıyla eklediysen rehber için hesabı kaldırıp **Google ile giriş yap** ile yeniden ekle.

## Notlar

0.14.0 sürümünden itibaren Iletro'da not tutabilirsin.

1. Sol menüde **Notlar**'ı aç, aramanın yanındaki **+** ile yeni not yaz. Not kendiliğinden kaydedilir.
2. Bir konuşmaya not eklemek için konuşmayı aç, üstteki **Not** düğmesine ya da **O** tuşuna bas. Not iletilerin üstünde durur, yalnızca sen görürsün, yanıta eklenmez.
3. **İletiye çevir**, notun metniyle yeni bir ileti açar. Göndermek sana kalır.

Notlar yalnızca bu Mac'tedir: telefonuna gitmez, başka yerde kopyası yoktur. Mac'ini yedeklemiyorsan önemli notları başka yerde de sakla. Hesabı kaldırmak notları silmez. Görsel, dosya ve klasör henüz yok.

## Kurallar

Kurallarını **Ayarlar → Kurallar** bölümünde kurarsın. 0.18.0 sürümünden itibaren:

- Bir satıra virgülle birden çok kişi ya da sözcük yazabilirsin, biri uyarsa yeter. Eskiden virgüllü yazdığın kurallar da artık böyle okunur, bir göz at.
- 0.24.0 sürümünden itibaren **Kural ekle**'ye basınca **Örnek** listesinden hazır bir kural seçebilirsin. Form dolar, istediğini değiştirip kaydedersin.
- **Eski iletilere uygula**, kuralı gelen kutundaki iletilere uygular. Önce kaç iletiye uyduğunu söyler. Yaptığını **Geri al** ile geri alabilirsin.
- Bir iletiye sağ tıklayıp **Bu gönderenden kural oluştur**'u seç, form adresle dolu açılır.

## Yapay zekâ

0.8.0 sürümünden itibaren Iletro konuşmaları özetler, yanıt taslağı yazar ve yazdığın metnin tonunu düzeltir. Servisi **Ayarlar → Yapay zekâ** bölümünde sen seçersin: Claude, OpenAI, Gemini, Mistral, OpenRouter, Ollama, LM Studio ya da başka bir adres. Bir servis kurmazsan bu düğmeler görünmez, uygulamanın geri kalanı aynen çalışır.

### Ollama ile ücretsiz, kendi Mac'inde

Ollama, yapay zekâ modelini bilgisayarında çalıştırır. Anahtar ve ücret gerekmez, ileti metni Mac'inden çıkmaz (adı **cloud** ile biten modeller hariç).

1. Ollama'yı <https://ollama.com/download> sayfasından indir, kur ve aç.
2. **Terminal** uygulamasını aç, şu komutu yapıştırıp Enter'a bas. Yaklaşık 8 GB indirir:

   ```bash
   ollama pull gemma4:12b
   ```

3. Iletro'da **Ayarlar → Yapay zekâ** bölümünü aç. **Servis** için **Ollama (bu Mac'te)**, **Model** için **gemma4:12b** seç.
4. Bir konuşma açıp başlığın altındaki **Özetle**'ye bas. İlk yanıt, model belleğe yüklendiği için daha uzun sürer.

Bu model çalışırken 15 GB kadar bellek kullanır, bu yüzden 24 GB veya üstü bellekli bir Mac öneririz. Daha az belleğin varsa <https://ollama.com/library> sayfasından daha küçük bir model seç. Küçük modeller daha çok hata yapar.

Yanıt taslağında en iyi sonucu, önce ne demek istediğini birkaç sözcükle yazınca alırsın: "15:00 olmaz, 16:30 olsun" gibi.

Çeviriyi de Ollama yapsın istersen **Ayarlar → Dil ve çeviri** bölümünde **Yapay zekâ**'yı seç.

Sorun çıkarsa:

- **"Bu Mac'teki yapay zekâ programına ulaşılamadı"**: Ollama kapalı. Uygulamalar klasöründen aç.
- **"Serviste yazı yazabilen bir model yok"**: 2. adımdaki komutu çalıştır, sonra **Yeniden dene**'ye bas.
- **Özet eksik**: Mac'inde çalışan modellere konuşmanın yalnız son bölümü (yaklaşık 8.000 karakter) verilir.
- Adı **cloud** ile biten modeller Mac'inde değil, Ollama'nın sunucularında çalışır. Metin oraya gider.

### Cümleyle arama ve kural

0.15.0 sürümünden itibaren aramayı ve kuralı kendi cümlenle yazabilirsin. Önce **Ayarlar → Yapay zekâ** bölümünde bir servis kurmuş olman gerekir.

- **Arama:** Arama kutusuna "Ayşe'den geçen ay gelen fatura" gibi bir cümle yaz ve **Yapay zekâ ile ara**'ya bas. Iletro cümleyi kişiye, konuya ve tarihe çevirir, sonucu istediğin gibi değiştirebilirsin. 0.18.0 sürümünden itibaren konuya yakın iletiler de altta, **Yakın anlamlılar** başlığında çıkar.
- **Kural:** **Ayarlar → Kurallar** bölümünde **Kural ekle**'ye bas, **Tarif et** kutusuna ne istediğini yaz ve **Kuralı hazırla**'ya bas. Form dolar. Bakıp kaydedene kadar kural çalışmaz.

Servise yalnızca yazdığın cümle gider; aramada bugünün tarihi, kuralda etiketlerinin adları da eklenir. Postan gitmez.

### Kısa yanıt önerileri

0.23.0 sürümünden itibaren kısa bir yanıtı yapay zekâya yazdırıp kendin seçebilirsin. Önce **Ayarlar → Yapay zekâ** bölümünde bir servis kurmuş olman gerekir.

1. Konuşmayı aç, başlığın altındaki **Yanıt öner**'e bas. Konuşmanın metni seçtiğin servise gider.
2. En çok üç yanıttan birini seç. Metin, yanıt penceresine yazılır.
3. Oku, istersen değiştir, **Gönder**'e bas. Sen basmadan hiçbir şey gönderilmez.

Yapay zekânın bilemeyeceği yerde **[…]** yazar. Doldurmadan göndermek istersen Iletro sorar.

Yapay zekâ yanılabilir. Yazdığını göndermeden, hazırladığı kuralı kaydetmeden önce oku.

## Gizlilik

Uzak görseller sen izin verene kadar yüklenmez. 0.23.0 sürümünden itibaren bilinen takip servislerinin görselleri ve gözle görünmeyen görseller, izin versen de yüklenmez. Tanınmayan bir servisin normal boyuttaki görseli yakalanmaz.

Postan, e-posta sunucunla Mac'in arasında kalır. Parolalar macOS Anahtar Zinciri'nde saklanır. Çeviri ya da yapay zekâ için internetteki bir servisi kendin seçersen ilgili metin o servise gider. "Bu Mac'te" seçeneklerinde metin bilgisayarından çıkmaz, adı **cloud** ile biten Ollama modelleri hariç. Uygulama yeni sürüm var mı diye GitHub'a sorar. Ayrıntılar: [gizlilik metni](https://keremvaris.github.io/iletro-releases/privacy.html#tr).

---

## English

**[Download the latest version](https://github.com/keremvaris/iletro-releases/releases/latest)** (the `Iletro-….dmg` file). Needs a Mac with Apple silicon and macOS 14 or later. The app follows the language of your Mac: Turkish on a Turkish Mac, English on any other. You can change it in **Settings → Appearance**. If you used Iletro before version 0.16.0 it stays in Turkish until you change it there: **Ayarlar → Görünüm ve okuma → Dil**.

1. Open the `.dmg` file and drag **Iletro** to **Applications**.
2. Open Iletro. macOS blocks it the first time, because the app is not notarized by Apple. Close the warning with **Done**; do not move the app to the Trash.
3. Open **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to Iletro and confirm.

You do this once. Allow only a copy that you downloaded from this page. New versions are offered at the bottom right of the app.

If an update fails with "Read-only file system", or Iletro says that it can't be updated from here, it was not opened from the Applications folder. Quit Iletro, drag it to **Applications** in Finder and open it from there. Your accounts and settings stay.

For Gmail, press **Sign in with Google** and allow access to your mail in the browser. Google shows a warning that it has not verified the app; go on only if the app name on that page is **Iletro**. Google lets at most 100 people use an unverified app. If it refuses, use an app password.

For Hotmail, Outlook.com and Microsoft 365, from version 0.27.0, choose **Outlook** and press **Sign in with Microsoft**. Sign in on the page that opens and allow access. Go on only if the app name on that page is **Iletro**. If the mail server rejects the permission, turn on IMAP at outlook.com under **Settings → Mail → Forwarding and IMAP** and try again. For a work or school account, the administrator of your organisation may have to allow Iletro. Microsoft calendars and address books are not there yet.

iCloud always needs an app password: [Google](https://myaccount.google.com/apppasswords), [Apple](https://account.apple.com). Passwords are kept in the macOS Keychain. Mail stays between your mail server and your Mac, except text that goes to an online translation or AI service you have chosen. See the [privacy policy](https://keremvaris.github.io/iletro-releases/privacy.html).

### Today

From version 0.30.0 the **Today** page at the top of the side menu shows what needs you: your next meeting, invitations to answer, mail that nobody has answered, snoozed messages that return today, and important unread messages. With a calendar connected, the plan of the day is on the right.

### Older mail and syncing

After you add an account the latest mail comes first. From version 0.19.0 older mail downloads in the background too, newest first. Below the list you see how many messages there are and how many are still to come.

Messages are stored on your Mac. From version 0.25.0, attachments over 1 MB stay on the server until you open, save or forward them, and show a cloud. The first time needs internet, then they stay on your Mac. To download every attachment with its message, change **Settings → Syncing → Large attachments**. Attachments already on your Mac stay there. From version 0.26.0, **Remove large attachments from this Mac…** at the bottom of **Settings → Syncing** frees that space. Iletro first looks for each attachment on the server and keeps those it cannot find. A removed attachment still shows in its message and downloads again when you open it. If you later delete the message from the server, its attachment cannot come back. In **Settings → Syncing** choose how far back to go, the daily limit for older mail, the disk space to keep free and how often to check for new mail. A shorter time does not delete mail already on your Mac. You can also pause older mail there. A large mailbox can take days, because Gmail blocks an account for a while when it goes over 2.5 GB a day.

### Your own folders

From version 0.20.0 the folders you made on the server and your Gmail labels appear under your account in the menu on the left. The arrow next to an account folds its folders. Mail that is only in such a folder stays out of the inbox and is found by search.

From version 0.24.0 you can shorten the top list of that menu too: press **Less** below it. The inbox and the open page stay, and **Drafts** too if any are waiting. **More** brings everything back.

From version 0.21.0 you can move mail into these folders:

- Pick a conversation, press **V**, type the name of the folder and press Enter. **Move to folder…** in the right-click menu and the folder button at the top do the same.
- **Undo** takes it back.
- Rules and quick actions can move mail into a folder too. Such a rule only looks at mail of the account that has the folder.
- Mail moves only into folders of its own account. You make a new folder on the server, for example on the Gmail website.
- The move is made on the server as well, so your phone shows it too.

### Notifications and quiet mode

From version 0.20.0 new mail and meeting invitations have their own sounds. Choose them, or turn them off, in **Settings → Notifications**.

Press the bell at the bottom left to go quiet for an hour, until morning, or until you turn it back on. In the same settings, **Quiet at night** and **Quiet during meetings** do this by themselves; the second needs a connected calendar. Mail still arrives, and one notification afterwards tells you how many messages came. Notifications come only while Iletro is open.

### A character that knocks

From version 0.29.0 a cat, a wizard or a robot can come up in the corner of the screen when new mail arrives, and knock three times. Choose one in **Settings → Notifications → Knock on the screen**. It is off at first.

- It greets you by name and says only that you have new mail, not who wrote or what. The notification of macOS is separate: if it should not show while you share your screen, turn it off in **System Settings → Notifications**.
- Change, delete or add **Greetings**, and choose when each one fits: always, morning, afternoon or evening.
- Under **What it calls you** you can change your name, or leave it empty.
- Click it to open the message. It stays away in quiet mode.

### Subscriptions

From version 0.29.0 the **Subscriptions** page on the left lists everyone who sent you newsletters in the last 90 days, the least read first. **Unsubscribe** sends the request, opens the page of the sender or prepares a message for you to send. **Archive all** archives what has come, **Move new mail to the trash** deals with what will come, and **Keep** hides the sender from the list. **Still sending** marks those who go on after you have left.

### Cleaning up ads and notifications

From version 0.30.0 one sentence can clean up many messages, once an AI service is set up in **Settings → AI**. Type something like "delete ads older than 6 months" or "mark everything from LinkedIn as read" into the search box and press **Enter**. The messages are listed by sender. Click a sender to see them, untick the ones to keep, then press the button at the top. Nothing happens before that. Deleted mail goes to the trash, and **Undo** brings all of it back.

Without AI, press **⌘K** and choose **Clean up ads** or **Clean up social media mail**. Mass mail with an attachment, or that you have answered, is not listed. Mail from people is listed only when you name a sender or a date, and starts unticked. Starred, pinned, labelled and noted messages are never listed. Senders you mostly read start unticked. Iletro cannot tell an ad from a newsletter, and a bill or parcel notice without an attachment may be listed, so look before you press. It cannot follow exceptions such as "except NYT" and asks for a simpler sentence instead. Only your sentence and dates are sent to the service. Your Mac picks the mail.

### Links that lie, sign-in codes and reminders

From version 0.28.0:

- **Links that lie:** when a link says `yourbank.com` but leads to another site, Iletro asks before opening it and shows where it goes. For a sender you trust, tick **Don't ask again for this address from this sender**. It cannot see an address inside a picture or a name written beside the link, so no warning does not mean that a link is safe.
- **Sign-in codes:** when a verification code arrives, a button in the list and above the message copies it. It disappears 15 minutes after the message came. When it is not clear which number is the code, there is no button.
- **Remind me if nobody replies:** choose **1 day**, **3 days** or **1 week** in the **Send later** menu while writing; it also applies to **Send**. For mail already sent, the same choice is above the conversation. If no reply has come by then, you get a notification and the conversation moves to the top of **Waiting for reply**. Reminders work only on that Mac, while Iletro is open.

Links and codes are checked on your Mac. Nothing is sent anywhere for this.

### Sending a message as an attachment

From version 0.20.0 **Attach message** adds other messages to the one you write, at most 20 at a time. You can also right-click in the list and choose **Forward as attachment**. The newest message of a conversation is attached as an `.eml` file. It is fetched from the server, so you need a connection.

### Languages

- **The app:** pick **Same as system**, **Türkçe** or **English** in **Settings → Language and translation**.
- **Translations:** mail in other languages is translated into the language of the app. From version 0.29.0 you can choose another one there with **Translate into**.
- **A message:** from version 0.16.0 every message has a **Language** field. Pick a language and write in your own; Iletro shows the translation and sends it. In a reply the language of the other side is already picked.

### Colors

Choose the light or dark theme in **Settings → Appearance**. From version 0.28.0 you can also pick the color of buttons and selected rows from six colors.

### Your own tabs

From version 0.10.0 you can put up to 4 tabs of your own in the inbox. Open **Settings → Tabs**, press **Add tab**, give the tab a name and fill in **From**, **To** or **Subject**. Commas separate several people or words, and one match is enough. If you fill in more than one row, all of them must match. Nothing moves on the server; if you delete the tab, its mail goes back to the two standard tabs.

### Meeting invitations

From version 0.11.0 a meeting invitation shows a card above the message. Press **Accept**, **Maybe** or **Decline**. The answer goes to the organizer only, by email, after 10 seconds in which you can take it back with **Undo**. **Add to Calendar** opens the meeting in the app that opens calendar files on your Mac. The card also says when the time has changed or the meeting is canceled.

From version 0.17.0 the page **My meetings** in the menu on the left lists the meetings from your mail, the next one first. **Join** is shown for Zoom, Teams, Meet and Webex and opens the link in your browser. Messages with only a link and no time stay at the bottom for 30 days. If a row says **Sent by**, **Newer version from** or **Canceled by**, that message did not come from the organizer. If you don't know the address, ask the organizer before you join.

From version 0.18.0 the meetings of your connected calendars are listed too: events with a Zoom, Teams, Meet or Webex link, or with other guests. After the update the links appear once the calendar has been read again. The **Past** tab shows the last three months, newest first, without declined and canceled ones. **Add note** puts a note on a meeting, and every day of a repeating meeting has its own. The notes stay on this Mac and are also on the **Notes** page.

From version 0.19.0, if Read AI mails you its meeting reports, the summary appears below the past meeting.

### Rules

From version 0.24.0 you can start from a ready-made rule: press **Add rule** and choose one from **Example**. It fills in the form, which you can change before you save it.

From version 0.18.0 a row of a rule can have several people or words separated by commas; any one is enough. Rules you wrote with a comma before are now read this way too, so have a look at them. **Apply to old messages** uses a rule on the messages in your inbox: it first says how many fit, and **Undo** takes it back. Right-click a message and choose **Create a rule for this sender** to open the form with the address filled in.

### Signature

Press **Add signature** under your account in **Settings → Accounts**. From version 0.17.0 you can add a picture or an SVG logo and size it with a slider.

### Calendar

From version 0.12.0 you can see and edit your Google and iCloud calendars. Open **Calendar** in the menu on the left and press **Connect calendar** next to the account. For Google a browser page opens; tick the calendar permissions too. **New meeting** adds an event. Click an event for **Edit** and **Delete**.

If you add guests, Google or iCloud sends the invitations at once, and this cannot be undone. Events made by others cannot be changed. Of a repeating event only a single day can be changed or deleted, and only with Google. Reminders are shown by your phone and calendar app, not by Iletro. A Gmail account added with an app password has to be removed and added again with **Sign in with Google** first.

**Calendars of colleagues:** from version 0.20.0 you can press **Add person** with a Google calendar and enter the addresses of up to 5 people. Calendars that are open to you or your company appear beside your own week. Some only say **Busy**. These events are not stored on your Mac.

**Find a time:** from version 0.22.0 Iletro suggests times that suit everyone, if you have connected the calendar of a Google account.

1. Press **Set up a meeting** below the people you chose in the calendar, or type the guests into a new meeting yourself.
2. Press **Find a time**. You get up to 5 times in the 14 days from the day you picked, Monday to Friday between 09:00 and 18:00.
3. Press one to fill in the day and the time. Nobody is told before you press **Save and invite**.

Guests whose calendar is not open to you are named and not counted. The calendars of up to 10 guests are looked at.

### Contacts

From version 0.13.0 you can see and edit your Google and iCloud contacts. People you write with are listed without connecting anything. Open **Contacts** in the menu on the left and press **Connect address book** next to the account. For Google a browser page opens; tick the mail, calendar and contacts permissions. **+** next to the search adds a person. Open a person for **Edit** and **Delete**, or **Add to address book**.

A change also reaches the address book on your phone. Iletro cannot bring back a deleted person. Photos, groups and address books of other IMAP accounts are not there yet. A Gmail account added with an app password has to be removed and added again with **Sign in with Google** first.

### Notes

From version 0.14.0 you can keep notes. Open **Notes** in the menu on the left and press **+** next to the search. A note saves itself. To put a note on a conversation, open it and press **Note** or the **O** key: the note stands above the messages, only you see it, and it is not added to a reply. **Make a message** opens a new message with the text of the note; sending it is up to you.

Notes are on this Mac only: they do not go to your phone and there is no copy elsewhere. If you do not back up your Mac, keep important notes in another place too. Removing an account does not delete notes. Images, files and folders are not there yet.

### AI on your own Mac with Ollama

From version 0.8.0 Iletro can summarize conversations, draft replies and change the tone of your text. With Ollama this runs on your Mac: no key, no fee, and the text does not leave it (except with models whose name ends in **cloud**).

1. Install and open Ollama from <https://ollama.com/download>.
2. In **Terminal**, run this command. It downloads about 8 GB:

   ```bash
   ollama pull gemma4:12b
   ```

3. In Iletro open **Settings → AI**. Pick **Ollama (on this Mac)** as **Service** and **gemma4:12b** as **Model**.
4. Open a conversation and click **Summarize** below its title. The first answer takes longer.

This model uses about 15 GB of memory while it runs, so we suggest a Mac with 24 GB or more. Drafts turn out best when you first note down what you want to say. Models whose name ends in **cloud** run on Ollama's servers, not on your Mac. Claude, OpenAI, Gemini, Mistral, OpenRouter, LM Studio and custom addresses can be picked in the same place. AI makes mistakes: read a draft before you send it. Summaries are written in the language of the app.

### Search and rules in your own words

From version 0.15.0 you can write a search or a rule as a sentence, once an AI service is set up in **Settings → AI**.

- **Search:** type a sentence such as "invoices from Ayşe last month" into the search box and press **Search with AI**. Iletro turns it into a person, a topic and dates, which you can change. From version 0.18.0 related messages are shown below, under **Related**.
- **Rules:** press **Add rule** in **Settings → Actions and rules**, write what you want into **Describe** and press **Prepare rule**. The form is filled in. The rule does nothing until you have checked and saved it.

Only your sentence is sent to the service, with today's date for a search and the names of your labels for a rule. Your mail is not.

### Short replies to choose from

From version 0.23.0 AI can write a short reply for you to choose, once a service is set up in **Settings → AI**.

1. Open a conversation and press **Suggest replies** below its title. The text of the conversation goes to the service you chose.
2. Choose one of up to three replies. It is put into the reply form.
3. Read it, change it if you like, and press **Send**. Nothing goes out before that.

Where AI cannot know something it writes **[…]**. If you send without filling it in, Iletro asks first.

AI can be wrong. Read what it wrote before you send it.

### Tracking images

Remote images are not loaded until you allow them. From version 0.23.0 images from known tracking services and images you cannot see are not loaded even then. An image of normal size from a service Iletro does not know is not caught.
