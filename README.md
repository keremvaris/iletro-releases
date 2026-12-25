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

## Hesap ekleme

**Gmail:** **Google ile giriş yap**'a bas, açılan tarayıcı sayfasında hesabını seç ve posta iznini onayla. Google, Iletro'yu henüz incelemediği için "Google bu uygulamayı doğrulamadı" uyarısı gösterir. Sayfadaki uygulama adı **Iletro** değilse devam etme. Doğrulanmamış uygulamalara Google en fazla 100 kişi için izin verir. Giriş kabul edilmezse aşağıdaki uygulama parolasını kullan.

**iCloud** (ve istersen Gmail) normal parolan yerine bir **uygulama parolası** ister. Önce iki adımlı doğrulama açık olmalı.

- Gmail: <https://myaccount.google.com/apppasswords>
- iCloud: <https://account.apple.com> → Oturum Açma ve Güvenlik → Uygulamaya Özel Parolalar

Diğer IMAP hesapları kendi parolalarıyla eklenir.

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

## Takvim

0.12.0 sürümünden itibaren Google ve iCloud takvimlerini Iletro'da görür ve düzenlersin.

1. Sol menüde **Takvim**'i aç, hesabının yanında **Takvimi bağla**'ya bas.
2. Google hesabında tarayıcı açılır. Takvim izinlerinin kutucuklarını da işaretle. iCloud için yeni bir giriş gerekmez.
3. **Yeni toplantı** ile etkinlik ekle. Var olan bir etkinliğe tıklayınca **Değiştir** ve **Sil** çıkar.

Davetli eklersen daveti Google ya da iCloud hemen gönderir, bu geri alınamaz. Başkasının açtığı etkinlikler değiştirilemez. Tekrarlanan etkinliklerde yalnızca tek bir gün değişir ya da silinir, o da yalnızca Google'da. Hatırlatmayı Iletro değil, telefonun ve takvim uygulaman gösterir. Gmail'i uygulama parolasıyla eklediysen takvim için hesabı kaldırıp **Google ile giriş yap** ile yeniden ekle.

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

Çeviriyi de Ollama yapsın istersen **Ayarlar → Çeviri** bölümünde **Yapay zekâ**'yı seç.

Sorun çıkarsa:

- **"Bu Mac'teki yapay zekâ programına ulaşılamadı"**: Ollama kapalı. Uygulamalar klasöründen aç.
- **"Serviste yazı yazabilen bir model yok"**: 2. adımdaki komutu çalıştır, sonra **Yeniden dene**'ye bas.
- **Özet eksik**: Mac'inde çalışan modellere konuşmanın yalnız son bölümü (yaklaşık 8.000 karakter) verilir.
- Adı **cloud** ile biten modeller Mac'inde değil, Ollama'nın sunucularında çalışır. Metin oraya gider.

### Cümleyle arama ve kural

0.15.0 sürümünden itibaren aramayı ve kuralı kendi cümlenle yazabilirsin. Önce **Ayarlar → Yapay zekâ** bölümünde bir servis kurmuş olman gerekir.

- **Arama:** Arama kutusuna "Ayşe'den geçen ay gelen fatura" gibi bir cümle yaz ve **Yapay zekâ ile ara**'ya bas. Iletro cümleyi kişiye, konuya ve tarihe çevirir, sonucu istediğin gibi değiştirebilirsin.
- **Kural:** **Ayarlar → Kurallar** bölümünde **Kural ekle**'ye bas, **Tarif et** kutusuna ne istediğini yaz ve **Kuralı hazırla**'ya bas. Form dolar. Bakıp kaydedene kadar kural çalışmaz.

Servise yalnızca yazdığın cümle gider; aramada bugünün tarihi, kuralda etiketlerinin adları da eklenir. Postan gitmez.

Yapay zekâ yanılabilir. Yazdığını göndermeden, hazırladığı kuralı kaydetmeden önce oku.

## Gizlilik

Postan, e-posta sunucunla Mac'in arasında kalır. Parolalar macOS Anahtar Zinciri'nde saklanır. Çeviri ya da yapay zekâ için internetteki bir servisi kendin seçersen ilgili metin o servise gider. "Bu Mac'te" seçeneklerinde metin bilgisayarından çıkmaz, adı **cloud** ile biten Ollama modelleri hariç. Uygulama yeni sürüm var mı diye GitHub'a sorar. Ayrıntılar: [gizlilik metni](https://keremvaris.github.io/iletro-releases/privacy.html#tr).

---

## English

**[Download the latest version](https://github.com/keremvaris/iletro-releases/releases/latest)** (the `Iletro-….dmg` file). Needs a Mac with Apple silicon and macOS 14 or later. The app itself is in Turkish.

1. Open the `.dmg` file and drag **Iletro** to **Applications**.
2. Open Iletro. macOS blocks it the first time, because the app is not notarized by Apple. Close the warning with **Done**; do not move the app to the Trash.
3. Open **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to Iletro and confirm.

You do this once. Allow only a copy that you downloaded from this page. New versions are offered at the bottom right of the app.

For Gmail, press **Google ile giriş yap** and allow access to your mail in the browser. Google shows a warning that it has not verified the app; go on only if the app name on that page is **Iletro**. Google lets at most 100 people use an unverified app. If it refuses, use an app password. iCloud always needs one: [Google](https://myaccount.google.com/apppasswords), [Apple](https://account.apple.com). Passwords are kept in the macOS Keychain. Mail stays between your mail server and your Mac, except text that goes to an online translation or AI service you have chosen. See the [privacy policy](https://keremvaris.github.io/iletro-releases/privacy.html).

### Your own tabs

From version 0.10.0 you can put up to 4 tabs of your own in the inbox. Open **Ayarlar → Sekmeler** (Settings → Tabs), press **Sekme ekle**, give the tab a name and fill in the sender (**Kimden**), the recipient (**Kime**) or the subject (**Konu**). Commas separate several people or words, and one match is enough. If you fill in more than one row, all of them must match. Nothing moves on the server; if you delete the tab, its mail goes back to the two standard tabs.

### Meeting invitations

From version 0.11.0 a meeting invitation shows a card above the message. Press **Kabul et** (accept), **Belki** (maybe) or **Reddet** (decline). The answer goes to the organizer only, by email, after 10 seconds in which you can take it back with **Geri al**. **Takvime ekle** opens the meeting in the app that opens calendar files on your Mac. The card also says when the time has changed or the meeting is cancelled.

### Calendar

From version 0.12.0 you can see and edit your Google and iCloud calendars. Open **Takvim** (Calendar) in the menu on the left and press **Takvimi bağla** (connect the calendar) next to the account. For Google a browser page opens; tick the calendar permissions too. **Yeni toplantı** adds an event. Click an event for **Değiştir** (change) and **Sil** (delete).

If you add guests, Google or iCloud sends the invitations at once, and this cannot be undone. Events made by others cannot be changed. Of a repeating event only a single day can be changed or deleted, and only with Google. Reminders are shown by your phone and calendar app, not by Iletro. A Gmail account added with an app password has to be removed and added again with **Google ile giriş yap** first.

### Contacts

From version 0.13.0 you can see and edit your Google and iCloud contacts. People you write with are listed without connecting anything. Open **Kişiler** (Contacts) in the menu on the left and press **Rehberi bağla** (connect the address book) next to the account. For Google a browser page opens; tick the mail, calendar and contacts permissions. **+** next to the search adds a person. Open a person for **Değiştir** (change) and **Sil** (delete), or **Rehbere ekle** (add to the address book).

A change also reaches the address book on your phone. Iletro cannot bring back a deleted person. Photos, groups and address books of other IMAP accounts are not there yet. A Gmail account added with an app password has to be removed and added again with **Google ile giriş yap** first.

### Notes

From version 0.14.0 you can keep notes. Open **Notlar** (Notes) in the menu on the left and press **+** next to the search. A note saves itself. To put a note on a conversation, open it and press **Not** or the **O** key: the note stands above the messages, only you see it, and it is not added to a reply. **İletiye çevir** (turn into a message) opens a new message with the text of the note; sending it is up to you.

Notes are on this Mac only: they do not go to your phone and there is no copy elsewhere. If you do not back up your Mac, keep important notes in another place too. Removing an account does not delete notes. Images, files and folders are not there yet.

### AI on your own Mac with Ollama

From version 0.8.0 Iletro can summarise conversations, draft replies and change the tone of your text. With Ollama this runs on your Mac: no key, no fee, and the text does not leave it (except with models whose name ends in **cloud**).

1. Install and open Ollama from <https://ollama.com/download>.
2. In **Terminal**, run this command. It downloads about 8 GB:

   ```bash
   ollama pull gemma4:12b
   ```

3. In Iletro open **Ayarlar → Yapay zekâ** (Settings → AI). Pick **Ollama (bu Mac'te)** as **Servis** and **gemma4:12b** as **Model**.
4. Open a conversation and click **Özetle** (Summarise) below its title. The first answer takes longer.

This model uses about 15 GB of memory while it runs, so we suggest a Mac with 24 GB or more. Drafts turn out best when you first note down what you want to say. Models whose name ends in **cloud** run on Ollama's servers, not on your Mac. Claude, OpenAI, Gemini, Mistral, OpenRouter, LM Studio and custom addresses can be picked in the same place. AI makes mistakes: read a draft before you send it. Summaries are written in Turkish.

### Search and rules in your own words

From version 0.15.0 you can write a search or a rule as a sentence, once an AI service is set up in **Ayarlar → Yapay zekâ** (Settings → AI).

- **Search:** type a sentence such as "invoices from Ayşe last month" into the search box and press **Yapay zekâ ile ara** (search with AI). Iletro turns it into a person, a topic and dates, which you can change.
- **Rules:** press **Kural ekle** (add rule) in **Ayarlar → Kurallar** (Settings → Rules), write what you want into **Tarif et** (describe) and press **Kuralı hazırla** (prepare the rule). The form is filled in. The rule does nothing until you have checked and saved it.

Only your sentence is sent to the service, with today's date for a search and the names of your labels for a rule. Your mail is not.
