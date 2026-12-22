# MasaMenü | Self servis QR menü

MasaMenü’de misafirler ürünleri telefonda seçer, toplam tutarı görür ve listesini kasada gösterir. Siparişi kasadaki görevli alır. Ödeme de kasada yapılır.

**Elinizde ne var?**

- **ZIP dosyası aldıysanız** aşağıdaki ilk adımdan başlayın.
- **İşletmenize ait bir menü bağlantısı aldıysanız** bağlantıyı açın ve [yönetim ekranına geçin](#yonetim).
- **Misafirseniz** [telefonunuzdan nasıl seçim yapacağınızı okuyun](#misafir).

Bu GitHub sayfasında kılavuz ve ekran görüntüleri bulunur. Menü uygulaması işletmeye ayrıca gönderilir. GitHub’daki **Download ZIP** seçeneği yalnızca bu tanıtım dosyalarını indirir.

## 1. ZIP dosyasını bilgisayarda açın

1. Bilgisayarda **İndirilenler** klasörünü açın. Size gönderilen MasaMenü ZIP dosyasını bulun.
2. Windows’ta dosyaya sağ tıklayıp **Tümünü ayıkla** seçeneğini seçin ve **Ayıkla** düğmesine basın. Mac’te ZIP dosyasına çift tıklayın.
3. Oluşan klasörü açın. **BASLA.html** varsa çift tıklayın. **Misafir menüsü** veya **Yönetim paneli** düğmesine basın.
4. Eski pakette başlangıç sayfası yoksa **index.html** dosyasına çift tıklayın. Dosya **index** adıyla da görünebilir. Pakette **dist** klasörü varsa dosya onun içindedir. Program sorulursa Chrome, Edge, Firefox veya Safari’yi seçin.

**Zeytin & Kahve** örnek menüsü açıldığında uygulama çalışıyor demektir. Dosyaların hepsini aynı klasörde tutun. Yalnızca `index.html` dosyasını taşırsanız görseller veya düğmeler çalışmayabilir.

![Misafirin gördüğü menü, kategori seçenekleri ve ürün kartları](masa-menu.jpg)

<a id="yonetim"></a>
## 2. İşletme sahibi yönetim paneline nasıl girer?

Başlangıç sayfasında **Yönetim paneli** düğmesine bastıysanız doğrudan **Menü yönetimi** ekranına gelirsiniz. Misafir menüsü zaten açıksa şu yolu izleyin.

1. Tarayıcının en üstündeki **adres çubuğuna** tıklayın. Sayfadaki “Menüde ara” kutusunu kullanmayın.
2. Mevcut adresi silmeden en sonuna gidin. Windows’ta **End** tuşunu kullanabilirsiniz.
3. Adresin sonuna boşluk bırakmadan `#yonetim` ekleyip **Enter** tuşuna basın. “ö” yerine “o” yazın.

| Ekran | Bilgisayarda dosya adresinin sonu | İnternette örnek adres |
| --- | --- | --- |
| Misafir | `index.html` | `https://ornek.com/menu/` |
| İşletme | `index.html#yonetim` | `https://ornek.com/menu/#yonetim` |

Tablodaki internet adresleri örnektir. Kendi işletmenize verilen adresi kullanın. **Menüye dön** düğmesiyle misafir görünümüne geçebilirsiniz.

> **Demo sınırı** — Bu sürümde şifre sorulmaz. Adresi bilen herkes kendi tarayıcısında paneli açabilir. Değişiklikler yalnızca düzenleme yaptığınız tarayıcıda saklanır. Misafirlerin telefonlarına otomatik olarak aktarılmaz.

## 3. Ürün ve fiyat değiştirin

İlk deneme için bir ürünün fiyatını değiştirip sonucuna bakın.

1. **Ürünler** bölümünde **Buzlu Latte** satırını bulun ve **Düzenle** düğmesine basın.
2. **Fiyat (TL)** alanına örneğin `160` yazın. **Kaydet** düğmesine basın.
3. **Menüye dön** düğmesine basın. Aynı tarayıcıda Buzlu Latte’nin fiyatını 160 TL olarak görmelisiniz.

| Yapmak istediğiniz işlem | İzlenecek yol |
| --- | --- |
| İşletme adını değiştirmek | **İşletme bilgileri** bölümünde adı ve açıklamayı yazıp **Kaydet** düğmesine basın. |
| Yeni ürün eklemek | **+ Ürün ekle** düğmesine basın. Ad, kategori, fiyat ve malzemeleri girin. Malzemeleri virgülle ayırın. Görsel seçip **Kaydet** düğmesine basın. |
| Tükenen ürünü geçici olarak kaldırmak | **Düzenle** ekranında **Menüde göster** işaretini kaldırıp kaydedin. Ürün tekrar geldiğinde kutuyu işaretleyin. |
| Güncel listeyi geliştiriciye iletmek | **JSON indir** düğmesine basın. İndirilen `masa-menu.json` dosyasını menüyü yayımlayan kişiye gönderin. |

**Demoyu sıfırla** düğmesi yerel değişiklikleri silip örnek menüyü geri getirir. **JSON indir** yalnızca bir dosya kaydeder. Bu sürümde dosyayı panelden geri yükleme özelliği yoktur.

## 4. Misafirlerin telefonunda menüyü açın

**Her misafir için hesap açmanız gerekmez.** İşletmenin tamamı için tek QR kodu yeterlidir.

Bilgisayarda ZIP’i açmak menüyü internete yüklemez. Adres `file://` ile başlıyorsa veya `localhost` ya da `127.0.0.1` içeriyorsa bu adresten QR kodu bastırmayın. Misafirin telefonu bilgisayarınızdaki dosyaya ulaşamaz.

1. **İnternet adresiniz yoksa** menüyü hazırlayan kişiye güncel ürün dosyanızı gönderin. “Bu menüyü müşterilerimin giriş yapmadan açabileceği bir internet adresinde yayımlayıp bağlantıyı bana gönderir misiniz?” diye isteyin.
2. Aldığınız bağlantıyı telefonunuzda mobil veriyle açın. Giriş istenmediğini ve fiyatların doğru olduğunu kontrol edin. Özel erişimli demo veya GitHub tanıtım sayfası bu iş için uygun değildir.
3. **İnternetteki menü adresinin** sonuna `#yonetim` ekleyin. Panelde **QR kodu** düğmesine, ardından **PNG indir** düğmesine basın.
4. İndirilen `self-servis-menu.png` görselini bilgisayarda açın. Başka bir telefonun kamerasıyla okutun. Doğrudan misafir menüsü açılmalı.
5. Test başarılıysa aynı görseli bastırıp kasaya, girişe veya masalara yerleştirin. Mesajla paylaşmak için **Bağlantıyı kopyala** düğmesini kullanın.

Fiyatlar değiştiğinde menüyü yayımlayan kişiden güncel dosyayı **aynı adreste** yayımlamasını isteyin. Adres değişmezse aynı QR kodunu kullanabilirsiniz. Güncellemeyi farklı bir telefondan kontrol edin.

<a id="misafir"></a>
## 5. Misafir nasıl sipariş verir?

1. Telefonun kamerasını açın, QR koduna doğrultun ve ekranda beliren bağlantıya dokunun.
2. Kategori seçin veya **Menüde ara** kutusuna ürünün adını yazın. Malzemeler için **Detay** düğmesine dokunun.
3. İstediğiniz ürünlerde **Ekle** düğmesine dokunun. Sağ üstteki **Listem** düğmesini açın.
4. **+** ve **−** ile adetleri ayarlayın. Toplam tutarı kontrol edin.
5. Ekranı kasadaki görevliye gösterin. Sipariş ve ödeme kasada tamamlanır.

![Bir cappuccino ve bir tereyağlı kruvasan için 250 TL tutan örnek liste](masa-liste.jpg)

**Liste kasaya otomatik gönderilmez.** Kasaya gelene kadar sayfayı yenilemeyin. Yenilerseniz seçtiğiniz ürünler listeden silinir.
