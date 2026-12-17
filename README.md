# Nook — Kendi odan, kendi ritmin.

**Web Design Lab · Tek kişilik ders çalışma uygulaması**

## 1. Proje fikri

Bir Google Meet görüşmesinde diyetisyenim, bir saat içinde kaç kez ekrandan çıktığımı sayan bir araç olsa ne güzel olacağını söylemişti. Bunun üzerine Google Meet için basit bir kadraj sayacı yaptım. Nook’u tasarlarken o sayaçtan yola çıktım. Çalışmaya ayırdığım zamanın ekrandaki odaya nasıl yansıyabileceğini düşündüm.

Nook’ta çalıştığım her tam dakika bana bir deneyim puanı (XP) kazandırıyor. Bu puanlarla odama yeni eşyalar ve tablolar ekleyebiliyorum. Örneğin ilk oturumda masama bir lamba koyabiliyorum. On dakika çalıştıktan sonra pencerenin yanına bir bitki ekleyebiliyorum.

Uygulama tarayıcıda tek başına çalışıyor. Google Meet bağlantısı veya kullanıcı hesabı gerekmiyor.

## 2. Özellikler

### Odak

- **Görev ve süre hedefi.** Bir görev adı yazabilir, 25, 45, 60 veya 90 dakikalık hedef seçebilir ya da hedef belirlemeden çalışabilirsin. İlerleme çubuğu hedefe ne kadar yaklaştığını gösterir. Hedefe ulaşınca sayaç çalışmaya devam eder.
- **Kamera ile kadraj kontrolü.** “Oturumu başlat” düğmesine basıp kamera izni verdiğinde uygulama bir yüz algılanmasını bekler. Yüz algılanınca sayaç başlar. Uygulama kimlik tespiti yapmaz, dikkati veya yapılan işi ölçmez.
- **20 saniyelik otomatik duraklama.** Yüz görünmediğinde ekranda geri sayım başlar. İlk 20 saniye çalışma süresine dahildir. Bu süre dolmadan geri dönersen sayaç kesintisiz devam eder. Süre dolarsa sayaç duraklar ve kadraj çıkışı sayısı bir artar. Yüz yeniden algılandığında sayaç kendiliğinden devam eder.
- **Planlı mola.** Mola sırasında çalışma süresi ve XP artmaz. “Çalışmaya dön” düğmesine bastıktan sonra yüz algılanınca sayaç yeniden başlar.
- **XP ve kişisel ödüller.** Oturumdaki her tam çalışma dakikası 1 XP kazandırır. Örneğin 25 dakika 40 saniye çalışırsan 25 XP kazanırsın. Kahve molası gibi hazır ödüllerin yanına kendi ödülünü ve gereken XP miktarını ekleyebilirsin.

### Odam

Masa lambası, pencere bitkisi, renkli kitaplar, duvar posteri ve rahat pufu odaya yerleştirebilir, sürükleyebilir veya kaldırabilirsin. Eşyaların ve tabloların kilidi toplam XP’ye göre açılır. Yerleştirme sırasında XP harcanmaz.

Duvar tablolarının üzerine geldiğinde veya tabloya dokunduğunda sanatçı etiketi görünür. Tablolar uygulamadaki sırasıyla aşağıda yer alıyor.

| Tablo | Uygulamadaki sanatçı etiketi | Gereken XP |
| --- | --- | ---: |
| Eren Boz 1 | Eren Boz | 20 |
| Eren Boz 2 | Eren Boz | 40 |
| Eren Boz 3 | Eren Boz | 60 |
| Eren Boz 4 | Eren Boz | 80 |
| Eren Boz 5 | Eren Boz | 0 |
| Yesterday's Feelings | Esra Gülmen | 100 |
| Küçük İskender | Hakan Küçük | 120 |

**XP’yi Sıfırla** seçeneği yalnızca aktif oturum yokken kullanılabilir. Onay verdiğinde toplam XP sıfırlanır. XP gerektiren eşyalar ve tablolar yeniden kilitlenir. Oda düzeni, kayıtlı konumlar ve oturum geçmişi korunur.

### Maskotlar

Odak sekmesindeki **Maskot Ayarları** bölümünde “Damla, Sütlaç ve Obur” ile “Nook” arasında seçim yapabilirsin. İki maskot da sürüklenebilir. Seçimi değiştirdiğinde yeni maskot aynı konumda görünür.

Nook’u sürüklerken arkasında yaklaşık 600 milisaniyede kaybolan su yeşili pikseller oluşur. Cihazda hareketi azaltma tercihi açıksa bu efekt gösterilmez. Nook’un üzerine gelince çıkan ❓ balonuna tıklayarak veya dokunmatik ekranda Nook’a dokunarak projenin çıkış hikâyesini okuyabilirsin.

### Oturum özeti ve geçmiş

Oturumu bitirdiğinde görevini, süre hedefini, net çalışma süreni, kazandığın XP’yi, planlı molaların sayısını ve toplam süresini, ayrıca uzun kadraj çıkışlarını görebilirsin. **Geçmiş** sekmesi tamamlanan oturumları listeler. Haftalık görünümde toplam çalışma süresi, oturum sayısı, kazanılan XP ve günlük çalışma grafiği yer alır.

## 3. Görsel tasarım

Piksel oda fikrini, çalışma süresindeki artışı gözle görülür hâle getirmek için seçtim. Biriken dakikaların karşılığını masanın üzerindeki kitaplarda veya duvardaki yeni bir tabloda görmek istedim. Noktalı açık zemin, koyu konturlar ve köşeli gölgelerle oda ve kontrol kartları arasında görsel bir bağ kurdum.

| Kullanım | Renkler |
| --- | --- |
| Sayfa zemini ve kartlar | Krem `#F8F1E4`, kırık beyaz `#FFFAF0` |
| Ana metin, ikincil metin ve konturlar | `#20243B`, `#555B70`, `#272B45` |
| Seçili sekme ve açık renkli paneller | Mavi `#315BD6`, açık mavi `#E9EDFF` |
| Vurgular | Lavanta `#BCA8F2`, mercan `#E99A91`, koyu yeşil `#246B53` |
| Nook’un piksel izi | Su yeşili `#62E4C3` |

Ana metinde ilk yazı tipi tercihi **Inter**. Cihazda yüklü değilse tarayıcı sistem yazı tiplerine geçer. Marka adı ve piksel tarzındaki etiketlerde **Courier New** veya başka bir eş aralıklı yazı tipi kullanılır.

Oda ve eşyalar SVG şekilleriyle çizildi. Maskotlar ve duvar tabloları için yapay zekâyla üretilmiş PNG görselleri kullanıldı. Tablolar hem küçük önizlemede hem odada `object-fit: contain` ile oranları korunarak gösterilir. Görselin kendi çerçevesinin çevresine ek bir çerçeve çizilmez.

## 4. Teknolojiler

| Teknoloji | Nook’taki görevi |
| --- | --- |
| HTML5 | Sekmeleri, formları, kamera önizlemesini ve konuşma kutusunu oluşturur. |
| CSS, Grid ve Flexbox | Kartları düzenler, ekran genişliğine göre yerleşimi değiştirir ve piksel izinin solmasını sağlar. |
| SVG | Odayı ve yerleştirilebilir eşyaları tarayıcıda çizer. |
| JavaScript | Oturum durumlarını, süreyi, XP hesabını, ödülleri ve geçmişi yönetir. |
| MediaPipe Tasks Vision 0.10.14 | WebAssembly bileşenleri ve BlazeFace Short Range modeliyle video karelerinde yüz algılar. |
| MediaDevices ve Canvas 2D | `getUserMedia()` ile kamerayı açar ve video karelerini algılama için hazırlar. |
| `requestAnimationFrame` ve `Date.now()` | Kadraj kontrolünü zamanlar ve geçen süreyi hesaplar. |
| Pointer Events ve `matchMedia()` | Fare ve dokunmatik ekranla sürüklemeyi destekler, hareketi azaltma tercihini okur. |
| `localStorage` ve `Intl.DateTimeFormat` | Verileri tarayıcıda saklar ve geçmişteki tarihleri Türkçe biçimlendirir. |

## 5. Gizlilik ve veri saklama

Nook yalnızca kamera izni ister. Mikrofonu açmaz. Video kareleri tarayıcıda geçici bir `canvas` üzerine çizilir ve yüz algılama modeline verilir. Uygulama kamera görüntüsünü kaydetmez veya sunucuya göndermez. Planlı molada kamera açık kalır. Oturum bitirildiğinde kamera akışı durdurulur.

MediaPipe kodu ve WebAssembly dosyaları jsDelivr üzerinden, model dosyası Google’ın sunucusundan yüklenir. Bu dosyaların yüklenmesi için internet bağlantısı gerekir.

Tarayıcının `localStorage` alanında şu bilgiler tutulur.

- Toplam XP ve kişisel ödüller dâhil ödül listesi
- Odaya yerleştirilen eşyalar, tablolar ve bunların konumları
- Seçilen maskot ve ekrandaki konumu
- Tamamlanan oturumların bitiş tarihi ve saati, görev adı, süre hedefi, net çalışma süresi, kazanılan XP, mola sayısı, toplam mola süresi ve uzun kadraj çıkışı sayısı

Kayıtlar kullanılan tarayıcı profiline ve site adresine bağlıdır. Örneğin yerel sunucudaki ilerleme GitHub Pages adresine otomatik aktarılmaz. Site verileri temizlenirse kayıtlar silinir.

## 6. Kurulum ve çalıştırma

### Yerel çalıştırma

Proje için paket kurulumu veya derleme gerekmez. Kamera erişimi için uygulamayı **localhost** ya da **HTTPS** üzerinden aç.

1. Proje klasörünü indir ve `index.html` ile `assets/` klasörünü aynı dizinde tut.
2. Python 3 yüklü bir bilgisayarda bu dizinde terminal aç ve aşağıdaki komutu çalıştır.

   ```bash
   python -m http.server 8000 --bind 127.0.0.1
   ```

3. Tarayıcıda [http://localhost:8000](http://localhost:8000) adresini aç.
4. **Odak** sekmesinde **Oturumu başlat** düğmesine bas ve kamera izni ver. Yüz algılandığında sayaç başlar.

### GitHub Pages ile yayınlama

1. GitHub’da bir depo oluştur. `index.html`, `README.md` ve `assets/` klasörünü dosya adlarını koruyarak deponun kök dizinine yükle.
2. Depoda **Settings → Pages** bölümünü aç.
3. **Build and deployment** altında **Source** için **Deploy from a branch** seçeneğini seç.
4. Dosyaların bulunduğu dalı (örneğin `main`) ve `/ (root)` klasörünü seçip **Save** düğmesine bas.
5. Yayın tamamlandığında Pages bölümündeki HTTPS adresini aç. Kamera iznini bu adres için de ver.

Ayrıntılar için [GitHub Pages yayın kaynağı rehberine](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) bakabilirsin.

## 7. Proje dosya yapısı

```text
nook/
├── index.html
├── README.md
└── assets/
    ├── damla-pixel-companion.png
    ├── saga-bakan-piksel-kopek.png
    └── tablolar/
        ├── eren-boz-1.png
        ├── eren-boz-2.png
        ├── eren-boz-3.png
        ├── eren-boz-4.png
        ├── eren-boz-5.png
        ├── esra-gulmen.png
        └── hakan-arslan-kucuk-iskender.png
```

HTML, CSS, JavaScript ve SVG çizimleri `index.html` içinde yer alır.

## 8. Canlı site ve GitHub deposu

| Bağlantı | Adres |
| --- | --- |
| Canlı site | Yayınlandıktan sonra eklenecek. |
| GitHub deposu | Depo bağlantısı eklenecek. |

## 9. Görsel kaynakları

- **Oda ve eşyalar** proje içinde SVG şekilleri ve CSS ile oluşturuldu. Çizimler doğrudan `index.html` içinde bulunuyor.
- **Damla, Sütlaç ve Obur** daha önce kişisel bir proje için yapay zekâyla oluşturduğum, beni ve kedilerimi gösteren piksel portre. Bu portreyi Nook’ta da maskot olarak kullandım.
- **Nook** projenin çıkış fikrini veren diyetisyenime teşekkür etmek için seçtiğim piksel köpek maskotu.
- **Yedi duvar tablosu** kendi çerçeveleriyle birlikte PNG dosyalarında yer alıyor. Özellikler bölümündeki sanatçı adları uygulamada gösterilen etiketlerdir. “Küçük İskender” için dosya adında “Hakan Arslan”, uygulama etiketinde ise “Hakan Küçük” yazıyor. Sanatçı bilgisi ayrıca doğrulanmalı.

İki maskot ve yedi tablo dosyasındaki C2PA üretim bilgileri, bu PNG görsellerinin ChatGPT ile üretildiğini belirtiyor. Proje dosyalarında tabloların olası referans görsellerine ait kaynak bağlantıları veya açık lisans bilgileri bulunmuyor.
