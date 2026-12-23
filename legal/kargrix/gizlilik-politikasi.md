# Kargrix – Gizlilik Politikası

**Yürürlük tarihi:** 23 Aralık 2026
**Geliştirici (veri sorumlusu):** MYKSoft (Mustafa Yaşar Kar)
**İletişim:** labmyk@gmail.com
**Uygulama:** Kargrix (Android paket adı: `com.myksoft.kargrix`)

Bu politika, Kargrix mobil oyununu kullanırken hangi verilerin toplandığını, neden toplandığını, nasıl saklandığını ve haklarınızı açıklar. Metin, 6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) ve Google Play Kullanıcı Verileri politikası dikkate alınarak hazırlanmıştır.

## 1. Toplanan veriler

| Veri | Örnek | Zorunlu mu? |
|---|---|---|
| **Kullanıcı adı** | İlk açılışta yazdığınız 2-6 harflik takma ad. Her ad tek bir oyuncuya ait olabilir. | Evet (sıralamada diğer oyunculara görünür) |
| **Profil görünümü ve lig puanı** | Seçtiğiniz karga aksesuarı, o günkü lig puanınız ve ligi | Evet (sıralamada diğer oyunculara görünür) |
| **Oyun sonuçları** | Oynanan bölüm, çözüm süresi, hata sayısı, ipucu / geri al / karga aç kullanımı, kazanılan puan, günlük bulmaca sonuçları, seriler, lig durumu | Evet |
| **Uygulama kimliği** | Uygulamanın cihazınız için ürettiği rastgele oyuncu numarası ve Firebase'in şifresiz (anonim) girişle verdiği oyuncu kimliği. Adınızı, telefon numaranızı veya e-postanızı içermez. | Evet |
| **Google hesabı bilgisi** | Google ile giriş yaparsanız: e-posta adresiniz, Google hesabınızdaki ad ve profil resmi adresi, Google'ın verdiği hesap kimliği. Şifreniz bize gelmez. | Hayır, yalnızca siz isterseniz |
| **Oyun kaydı** | Google ile giriş yaparsanız ilerlemeniz, puanlarınız, haklarınız, serileriniz ve oyun ayarlarınız hesabınıza bağlı olarak sunucuda saklanır. | Hayır, yalnızca siz isterseniz |
| **Cihaz bilgisi** | Telefon modeli, Android sürümü, uygulama sürümü, cihaz dili ve saat dilimi | Evet |
| **Hata ve performans kayıtları** | Uygulama çökerse hatanın teknik kaydı | Evet |
| **Reklam kimliği** | Android'in reklamlar için verdiği, ayarlardan sıfırlanabilen kimlik | Reklam gösterilirken |
| **Satın alma bilgisi** | Hangi ürünü aldığınız ve Google Play'in verdiği satın alma kodu (kart bilgileriniz bize gelmez) | Satın alma yaparsanız |

**Toplanmayan veriler:** Telefon numaranız, rehberiniz, fotoğraflarınız, konumunuz (GPS), mikrofon veya kamera verileriniz **toplanmaz**. Google ile giriş yapmazsanız gerçek adınız ve e-posta adresiniz de toplanmaz. Giriş yapmadan oyunun tamamı oynanabilir.

Veriler gönderilirken, bağlantının kurulabilmesi için IP adresiniz hizmet sağlayıcı tarafından teknik olarak işlenebilir; IP adresi oyuncu profilinizle eşleştirilmez.

## 2. Verilerin kullanım amaçları
- **Size uygun bölümü seçmek:** Çözüm süreniz, hatalarınız ve ipucu kullanımınıza göre bir sonraki bölümün zorluğu ayarlanır.
- **Karşılaştırmalı sonuçlar:** "Oyuncuların ilk %X'i içinde" gibi, sonucunuzun diğer oyuncularla karşılaştırılmasını hesaplamak.
- **Sıralama ve ligler:** Günlük ligde (her gün Türkiye saatiyle 20.00'de yenilenir) kullanıcı adınız, karga aksesuarınız ve puanınız aynı ligdeki diğer oyunculara gösterilir. Sıralama dünya genelindedir. Lig gruplarındaki boş yerler, oyun tarafından oluşturulan bilgisayar oyuncularıyla doldurulabilir.
- **Adın benzersiz olması ve kötüye kullanımın önlenmesi:** Aynı adın iki oyuncuya verilmemesi, uygunsuz adların ve hileli puanların engellenmesi.
- **İlerlemenizi saklamak:** Google ile giriş yaptıysanız oyunu yeniden yüklediğinizde veya telefon değiştirdiğinizde kaydınızı geri getirmek. Google hesabı bilginiz bunun dışında bir amaçla kullanılmaz ve diğer oyunculara gösterilmez.
- **Oyunu iyileştirmek:** Hangi bölümlerin zor ya da kolay olduğunu anlamak, hataları bulup düzeltmek.
- **Reklam göstermek:** Google AdMob aracılığıyla (bkz. 8. bölüm).

Oyun verileriniz **satılmaz**.

## 3. Verilerin saklanması ve aktarımı
Oyun verileriniz önce cihazınızda saklanır. Yukarıdaki amaçlar için, **bizim adımıza veri işleyen bir bulut hizmet sağlayıcısının** sunucularına şifreli bağlantı (HTTPS) üzerinden gönderilir. Hizmet sağlayıcı verileri yalnızca bizim talimatımızla ve bu hizmeti sunmak için işler. Sunucular yurt dışında bulunabilir; bu durumda aktarım, sağlayıcının veri koruma taahhütleri kapsamında yapılır.

**Kullanılan hizmet sağlayıcılar:**
- **Google Firebase** (Google LLC / Google Ireland Ltd.): Analytics (oyun istatistikleri), Crashlytics (çökme kayıtları), Firebase Authentication (şifresiz anonim giriş; isterseniz Google ile giriş), Cloud Firestore (günlük lig kayıtları: kullanıcı adı, aksesuar, lig ve puan; ayrılan kullanıcı adları; Google ile giriş yapanların oyun kaydı; bölüm başına çözüm süresi dağılımı; kişiyle ilişkilendirilmeden, yalnızca sayaç olarak tutulur, Avrupa Birliği'ndeki sunucularda), Remote Config (oyun ayarlarının, örneğin reklam sıklığının, uzaktan güncellenmesi ve farklı ayarların oyuncu grupları arasında karşılaştırılması; bunun için Firebase kurulum kimliği kullanılır). [Firebase gizlilik bilgileri](https://firebase.google.com/support/privacy)
- **Google AdMob** (Google LLC): reklam gösterimi. [Google'ın reklam ortaklarının verileri nasıl kullandığı](https://policies.google.com/technologies/partner-sites)
- **Google Play Faturalandırma** (Google LLC): uygulama içi satın almalar. Ödeme bilgileriniz Google tarafından işlenir, bize iletilmez.

**Saklama süresi:** Oyun verileri, oyunu kullandığınız süre boyunca ve son kullanımınızdan sonra en fazla 24 ay saklanır; ardından silinir veya kişiyle ilişkilendirilemeyecek şekilde anonimleştirilir.

## 4. Veri güvenliği
Veriler aktarım sırasında şifrelenir (HTTPS). Sunucudaki verilere yalnızca geliştirici erişebilir.

## 5. Haklarınız ve verilerin silinmesi
KVKK'nın 11. maddesi kapsamında verilerinizin işlenip işlenmediğini öğrenme, düzeltilmesini veya silinmesini isteme ve itiraz etme haklarına sahipsiniz.
- **Cihazdaki verileri silmek:** Uygulamada **Profil → Verilerimi sil**. Ayrıca Android ayarlarından uygulama verilerini temizleyebilir veya uygulamayı kaldırabilirsiniz.
- **Uygulama yüklü değilken silmek:** [Hesap ve veri silme sayfası](veri-silme.md).
- **Sunucudaki verileri silmek:** **Profil → Verilerimi sil** düğmesi, internet bağlantısı varsa lig kayıtlarınızı, ayrılan kullanıcı adınızı ve oyuncu kimliğinizi sunucudan da siler. Google ile giriş yaptıysanız hesabınızdaki oyun kaydı ve giriş bilginiz de silinir; bunun için Google hesabınızı yeniden onaylamanız istenir. Diğer veriler (istatistik ve hata kayıtları) için **labmyk@gmail.com** adresine, kullanıcı adınızla birlikte "Kargrix veri silme talebi" konulu bir e-posta gönderin. Talebiniz en geç 30 gün içinde yerine getirilir.

## 6. Çocuklar
Kargrix 13 yaş ve üzeri kullanıcılar için tasarlanmıştır. 13 yaşından küçük çocuklardan bilerek veri toplamayız. Böyle bir durumu fark ederseniz bize yazın; veriler silinir.

## 7. İzinler
Uygulama **internet** (oyun verileri, reklamlar ve satın almalar için), **reklam kimliği** (AdMob için), **Google Play faturalandırma**, **titreşim** (karga konduğunda kısa titreşim; ayarlardan kapatılabilir) ve **bildirim** (günlük ligde geçildiğinizde, lig bitmek üzereyken ve Günün Bulmacası çözülmediyse, toplam günde en fazla iki bildirim; telefonda oluşturulur, bunun için sizden ek veri toplanmaz, yalnızca ligdeki güncel puanlar sunucudan okunabilir; Profil → Lig bildirimleri ve Günlük hatırlatma ile veya Android ayarlarından ayrı ayrı kapatılabilir) izinlerini kullanır. Uygulama ayrıca belirli bölümlerden sonra Google Play'in kendi değerlendirme penceresini gösterebilir; bu pencerede verdiğiniz puan ve yorum doğrudan Google Play'e iletilir, bize ulaşmaz. Konum, kamera, mikrofon, rehber veya dosya erişimi izni istemez.

## 8. Reklamlar ve satın almalar
Oyunda Google AdMob reklamları gösterilir: bölüm aralarında geçiş reklamı ve isteğe bağlı olarak izlenen, hak kazandıran ödüllü reklam. AdMob, reklam göstermek ve ölçmek için reklam kimliğini ve cihaz bilgilerini kullanabilir. Avrupa Ekonomik Alanı ve Birleşik Krallık'taki kullanıcılardan kişiselleştirilmiş reklam için ayrıca izin istenir. Reklam kimliğinizi Android ayarlarından (Gizlilik → Reklamlar) sıfırlayabilir veya silebilirsiniz.
"Reklamları kaldır" satın alındığında geçiş reklamları gösterilmez; hak kazandıran ödüllü reklamlar isteğe bağlı olarak kalır.
Uygulama içi satın almalar Google Play üzerinden yapılır; iade ve ödeme işlemleri Google Play kurallarına tabidir.

## 9. Değişiklikler
Bu politika değişirse güncel hali bu sayfada yayımlanır, yürürlük tarihi güncellenir. Önemli değişikliklerde uygulama içinde yeniden onay istenir.

## 10. İletişim
**labmyk@gmail.com**

---

# Kargrix – Privacy Policy (English summary)

**Effective date:** December 23, 2026 · **Developer / data controller:** MYKSoft (Mustafa Yaşar Kar) · **Contact:** labmyk@gmail.com

**Data collected:** the 2–6 letter nickname you choose (unique, shown to other players in the daily league), your crow accessory, daily league points and league, gameplay results (levels played, solve times, mistakes, use of hints/undo/reveal, points, daily puzzle results, streaks, league status), a random app-generated player ID and an anonymous Firebase Authentication ID, device information (model, Android version, app version, language, time zone), crash/performance logs, the advertising ID (when ads are shown) and purchase information (which product you bought and the Google Play purchase token; we never receive your payment details). If you choose to sign in with Google, we also process your email address, Google account name, profile picture address and account ID, and store your game save (progress, points, items, streaks, settings) on the server so it can be restored; this is optional and never shown to other players. Without Google sign-in we do **not** collect your real name or email. We never collect your phone number, contacts, photos, precise location, microphone or camera data. We never receive your Google password.

**Purposes:** choosing the difficulty of your next level, computing comparisons such as "top X% of players", the global daily league (resets daily at 20:00 Türkiye time; empty seats may be filled by computer players), keeping nicknames unique and preventing abuse, improving the game, and showing ads via Google AdMob (which may use the advertising ID and device information; consent for personalised ads is requested in the EEA/UK). Data is **not sold**.

**Storage and transfer:** data is stored on your device and sent over HTTPS to Google Firebase (Analytics, Crashlytics, Authentication, Cloud Firestore in the EU, Remote Config) acting on our behalf, to Google AdMob for ads and to Google Play Billing for purchases. Servers may be located outside Türkiye. Data is kept while you use the game and up to 24 months after your last use, then deleted or anonymised.

**Your rights / deletion:** **Profile → Delete my data** in the app deletes on-device data and, when online, also deletes your league records, reserved nickname and player ID from the server, plus your saved game and sign-in record if you used Google. If the app is no longer installed, use the [deletion page](veri-silme.md). For other data (analytics and crash logs), email **labmyk@gmail.com** with your nickname and the subject "Kargrix data deletion request"; we act within 30 days.

**Children:** intended for users aged 13 and over. **Permissions:** internet, advertising ID, Google Play billing, vibration (can be turned off in the Profile tab) and notifications (when you are passed in the daily league, when the league is about to end, and if the Daily Puzzle is unsolved; at most two per day in total; created on the device, no additional data is collected, only current league scores may be read from the server; each type can be turned off). The app may show Google Play's own in-app review dialog; your rating goes directly to Google Play. No location, camera, microphone, contacts or file access permissions are requested.
