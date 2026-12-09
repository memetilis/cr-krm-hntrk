# Royal AI yorum sistemi – Firebase kurulumu

Oyun, yorumları tüm cihazlarda ortak göstermek için Firebase Authentication (anonim giriş) ve Cloud Firestore kullanır.

## 1. Firebase projesi ve web uygulaması

1. Firebase Console'da yeni bir proje oluştur.
2. Projeye Web uygulaması ekle (</> simgesi).
3. Project settings > Your apps bölümünde görünen Firebase yapılandırmasındaki `apiKey`, `authDomain`, `projectId` ve `appId` değerlerini kopyala.
4. Bu değerleri bana gönder; `firebase-config.js` dosyasına yerleştireyim. Bu dosyaya servis hesabı anahtarı koyma.

## 2. Anonim oturum açmayı etkinleştir

Firebase Console > Authentication > Sign-in method bölümünde **Anonymous** sağlayıcısını etkinleştir.

## 3. Cloud Firestore oluştur

Firebase Console > Firestore Database bölümünden veritabanı oluştur. Konum seçimini dikkatli yap; proje oluşturulduktan sonra bu seçim kolayca değiştirilemez.

## 4. Güvenlik kurallarını yayımla

Depodaki `firestore.rules` dosyasının tamamını Firebase Console > Firestore Database > Rules alanına kopyala ve Publish düğmesine bas.

Kurallar yorumların okunmasına izin verir; yorum göndermek için anonim oturum açılmasını şart koşar; ad ve yorum uzunluklarını doğrular; herkese açık istemciden yorum değiştirme ve silmeyi engeller. Başka koleksiyonlara erişim kapalıdır.

## 5. Site alan adını yetkilendir

Firebase Console > Authentication > Settings > Authorized domains alanında oyunun yayımlandığı alan adının bulunduğunu kontrol et. GitHub Pages kullanılıyorsa sitenin gerçek alan adını ekle.

## Veri ve gizlilik

- Yorumlar herkese açık listelenir. Gerçek ad, telefon, adres, okul veya başka özel bilgi yazılmamalıdır.
- Yorum metni 3–500, oyuncu adı 1–16 karakterle sınırlandırılır.
- Uygulama en fazla son 100 yorumu listeler.
- Firebase projesi ve kurallar kurulmadan önce yorumlar yalnızca mevcut tarayıcıya kaydedilir.
- Web uygulamasının Firebase yapılandırması istemci tarafında görünür olabilir; güvenlik için Firestore kuralları kullanılır. Servis hesabı anahtarı web uygulamasına eklenmez.

## Oyun tarafı

`index.html`, Firebase'in resmi CDN modüllerini kullanır. Yapılandırma tamamlanınca YORUM penceresi Firestore'a bağlanır ve yeni yorumlar gerçek zamanlı görünür.
