<!-- translation: Graphics 4d5b37f3c7899d2f -->
<!-- languages -->
[English](Graphics) · [Eesti](Graphics-et) · [Русский](Graphics-ru) · [Español (Latinoamérica)](Graphics-es-419) · [Español (España)](Graphics-es) · [Français](Graphics-fr) · [Italiano](Graphics-it) · [日本語](Graphics-ja) · [한국어](Graphics-ko) · [Polski](Graphics-pl) · [Português](Graphics-pt) · [Deutsch](Graphics-de) · **Türkçe** · [Українська](Graphics-uk) · [简体中文](Graphics-zh-Hans) · [繁體中文](Graphics-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Bu sayfa yapay zekâ yardımıyla İngilizceden çevrildi. Esas olan [İngilizce sürümdür](Graphics); farklılık olursa İngilizce sürüm geçerlidir. Düzeltmeler her zaman memnuniyetle karşılanır: [nasıl yardım edilir](Translations-tr#help-with-the-translations).

Mod menüsündeki (F1) **Grafik** satırı kendine ait bir sayfa açar. Oyunu çok daha keskin yapabilir,
8K ve daha fazlasına kadar, ya da orijinal görünümünü koruyabilir. Mod sürümü **v1.1.0**'dan beri mevcut,
1440p, 2160p ve ayrı süper örnekleme ayarı **v1.2.0**'dan beri, 2880p (5K), 3240p (6K), 4320p (8K)
ve işleme sınırı **v1.3.0**'dan beri, gölgeler, parıltı, parlaklık, keskinleştirme,
bant giderme, VSync ve FPS sınırıyla üç sekme **v1.4.0**'dan beri, 32 ile 262144 arası gölge çözünürlüğü, taşınabilir FPS ve fişek göstergeleri ve hata ayıklama kaydı **v1.5.0**'dan beri.
**v1.6.0**'dan beri hilelerin ve modların kendi sayfaları var ([Hileler ve modlar](Cheats-and-mods-tr)); grafik
sayfası değişmedi.

![Grafik sayfası, KALİTE sekmesi](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

<details>
<summary>AYRINTILAR ve EKRAN sekmeleri</summary>

![Grafik sayfası, AYRINTILAR sekmesi](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-details.png)

![Grafik sayfası, EKRAN sekmesi](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-screen.png)
</details>

*Örnek değerler. Resimler menüyü İngilizce gösterir; senin oyununda kendi dilindedir.*

## <a name="what-the-engine-can-do"></a>Motorun yapabildikleri

Oyunun kendi motoru, bu ayarlar sonuna kadar açık, **15360×8640 (16K)**'da işlendi. Tek bir
yeni doku veya model yok: yalnızca kurulu oyunun içinde gelenler.

[![Krupiyenin masası, 15360x8640'ta işlendi ve 3840x2160'a küçültüldü](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)

![Solda: oyunun kendi 960x540 görüntüsü. Sağda: aynı görünüm, 15360x8640'ta işlendi](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare.jpg)

![Krupiyenin yüzü: orijinalde 192x108 piksel, modla 3072x1728 piksel](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-zoom.jpg)

<details>
<summary>Daha fazla görüntü</summary>

![Oyuncunun masaya bakışı](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-player-view.jpg)

![Oyuncunun bakışı: orijinal ve mod yan yana](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare-player-view.jpg)

![Yakından krupiye](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-dealer.jpg)

![Tuvalet](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-restroom.jpg)

![Defibrilatör ve müzik seti](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-defibrillator.jpg)

![Kulüp](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-club.jpg)

![Kulübün bir misafiri](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-smoker.jpg)
</details>

Bunlar nasıl yapıldı:

- Her resim **15360×8640'lık tek bir karedir**, bir GeForce RTX 3050'de (6 GB, düşük profil) saniyede yaklaşık
  1 kareyle işlendi, sonra 4K veya 1080p'ye küçültüldü, yani gördüğün her piksel işlenmiş 16 veya 64 pikselin
  ortalamasıdır.
- Ayarlar: doku filtresi anizotropik 16x, gölge çözünürlüğü 16384, gölge filtresi Ultra, FXAA, bant giderme,
  retro filtre kapalı, parıltı kapalı (parıltı bu boyutta 6 GB'a sığmazdı). MSAA ve TAA,
  [betanın](#beta-render-limit) istediği gibi kapalıydı.
- Grafik belleği: işleme için yaklaşık 4,6 GB'a kadar, Windows'un ve diğer programların zaten kullandığına ek olarak:
  zirvede kartın 6 GB'ının 5,6'sı.
- Kamera oyunun kendi kamera konumlarında durur. Bu resimler için sahne oyunun
  betikleri olmadan çalıştı, bu yüzden masada hiçbir şey yok ve tıklama işaretleri `[ ]` her zaman görünür.
- „Orijinal” taraf, oyunun retro filtreli kendi 960×540 görüntüsüdür, yumuşatmadan büyütülmüştür.
- Oyunda aynı boyut, 1080p veya 1440p ekranda **%200** süper örnekleme ve **8x** işleme sınırıyla 3D çözünürlük
  **4320p**'dir (4K ekranda 4x). Böyle bir kartta yaklaşık 1 FPS bekle.

## <a name="how-to-use-it"></a>Nasıl kullanılır

- Sayfanın üç sekmesi var: **KALİTE**, **AYRINTILAR** ve **EKRAN**. Bir sekmeye geçmek için ona tıkla. Bir sekme adının
  yanındaki yıldız (\*) o sekmedeki en az bir ayarın orijinalden farklı olduğu anlamına gelir.
- Bir sonraki değere geçmek için bir ayara **tıkla**, öncekine dönmek için **sağ tıkla**. Değerler
  bir daire şeklinde tekrar eder, böylece yalnızca sol fare düğmesiyle her değere ulaşılır.
- Her değişiklik yeniden başlatmadan hemen görünür.
- **[ SIFIRLA ]** üç sekmedeki her şeyi oyunun orijinal görünümüne döndürür. **[ GERİ ]** ana sayfaya
  döner.
- Sayfanın altı her zaman mevcut kare hızını ve 3D çözünürlüğü gösterir.
- Ayarlar kaydedilir ve bir sonraki başlangıçta yeniden uygulanır.

## <a name="settings"></a>Ayarlar

**Kalın** = oyunun orijinal görünümü ve varsayılan.

### <a name="quality"></a>KALİTE

| Ayar | Değerler | Ne yapar |
|---|---|---|
| **3D çözünürlük** | **Orijinal**, 720p, 1080p, 1440p, 2160p (4K), 2880p (5K), 3240p (6K), 4320p (8K), Yerel | 3D sahnenin işlendiği çözünürlük. *Orijinal* oyunun 960×540'ıdır. *Yerel* senin ekranındır. Ekranının üstündeki değerler de çalışır: sahne daha büyük işlenir ve küçültülür. *Orijinal* olmadığı anda metinler ve menüler de pencere çözünürlüğünde keskin çizilir. |
| **Süper örnekleme** | **Kapalı**, %125, %150, %200 | Seçtiğin 3D çözünürlüğü çarpar, onu işler ve en temiz kenarlar için küçültür. Çok zorlayıcı. *Orijinal* ile de çalışır: %200, 1920×1080 işler ve piksel görünümünü korur. |
| **İşleme sınırı** | **2x**, 4x (beta), 8x (beta), 16x (beta) | 3D çözünürlüğün kenar başına ekranının ne kadar üstüne çıkabileceği. 2x motorun kendi sınırıdır. 4x, 8x ve 16x onu aşan bir betadır, bkz. [İşleme sınırı: 2x mi 4x-16x mi?](#render-limit-2x-or-4x-16x). **Önce MSAA ve TAA'yı kapat**, yoksa oyun donabilir. Yalnızca 3D çözünürlük *Orijinal* değilken etkilidir. |
| **Ölçekleme** | **Bilineer**, FSR 1.0 | 3D görüntü pencereden küçük olduğunda nasıl büyütüldüğü (örneğin 1440p monitörde 720p). FSR 1.0 daha keskindir. Yerel çözünürlükte veya üstünde etkisi yoktur. |
| **MSAA** | **Kapalı**, 2x, 4x, 8x | 3D nesnelerin kenarlarını yumuşatır. Çok performans ve grafik belleği harcar. |
| **FXAA** | **Kapalı**, Açık | Kenarları son efekt olarak yumuşatır. Neredeyse hiçbir şeye mal olmaz, görüntü biraz yumuşar. |
| **TAA** | **Kapalı**, Açık | Kenarları ve titremeyi birkaç kare boyunca yumuşatır. Hareket halinde bulanıklaştırabilir. |

### <a name="details"></a>AYRINTILAR

| Ayar | Değerler | Ne yapar |
|---|---|---|
| **Doku filtresi** | **Orijinal**, Bilineer, Trilineer, Anizotropik 2x, 4x, 8x, 16x | *Orijinal* oyunun piksel keskinliğinde ve yumuşak dokular karışımını korur. Diğer değerler tüm 3D dokulara tek bir filtre uygular. Anizotropik filtreleme dokuları yatık açılarda keskin tutar, örneğin masa. |
| **Gölge çözünürlüğü** | 32, 64, 128, 256, 512, 1024, 2048, **4096**, 8192, 16384, 32768, 65536, 131072, 262144 px | Işıkların gölge haritasının boyutu. Daha yüksek değerler daha keskin gölge kenarları verir, ama daha fazla grafik belleği gerektirir ve kare hızına mal olur. 2048'de kenarlar gözle görülür şekilde tırtıklı olur, altında çoğu gölge kaybolur. Mod, grafik kartının izin verdiği en büyük dokuyu kontrol eder (bugünün kartlarında 16384 veya 32768): üstünde o sınırı kullanır ve değere „(MAKS)” ekler. Bkz. [Ayrıntılı gölge çözünürlüğü](#shadow-resolution-in-detail). |
| **Gölge filtresi** | Sert, Çok düşük, **Düşük**, Orta, Yüksek, Ultra | Gölge kenarlarının ne kadar yumuşak olduğu. *Sert* hiç yumuşatma içermez. Yüksek ve Ultra çok kare hızına mal olur. |
| **Parıltı** | **Kapalı**, Düşük, Yüksek | Parlak ışıkların ve yüzeylerin etrafında yumuşak bir parıltı. Orijinal görünümün parçası değildir. |

### <a name="screen"></a>EKRAN

| Ayar | Değerler | Ne yapar |
|---|---|---|
| **Parlaklık** | %50, %70, %85, **%100**, %115, %130, %150, %175, %200 | 3D sahneyi daha aydınlık veya daha karanlık yapar. Menüler, metinler ve modun göstergesi olduğu gibi kalır. Oyunun kendi geçişleri üstte çalışmaya devam eder. |
| **Keskinleştirme** | **Kapalı**, %25, %50, %75, %100 | 3D görüntüde daha net kenarlar ve dokular için bir keskinleştirme filtresi, FXAA veya TAA'dan sonra da. Menüler ve metinler keskinleştirilmez. Neredeyse hiç kare hızına mal olmaz. |
| **Retro filtre** | **Açık**, Kapalı | Oyunun kendi renk azaltması. Orijinalde olduğu gibi varsayılan olarak açıktır. Yumuşak renk geçişleri için kapat. Bant gidermenin hemen üstündedir; bant giderme o kapalıyken en iyi çalışır. |
| **Bant giderme** | **Kapalı**, Açık | Karanlık geçişlerdeki görünür renk basamaklarını yumuşatır. En iyisi retro filtre kapalıyken, çünkü retro filtre bilerek kendi renk basamaklarını ekler. |
| **VSync** | **Açık**, Kapalı, Uyarlamalı, Hızlı | *Açık* monitörüne senkronize eder, yırtılma olmaz. *Kapalı* daha fazla FPS'e izin verir, ama görüntü yırtılabilir. *Uyarlamalı* yalnızca kare hızı monitörün hızının altına düştüğünde yırtılır. *Hızlı* (mailbox) yırtılmasızdır ve daha az giriş gecikmesi vardır; her grafik sürücüsü desteklemez. |
| **FPS sınırı** | **Kapalı**, 30, 60, 90, 120, 144, 165, 240 | Kare hızını sınırlar. Özellikle VSync kapalıyken daha az ısı ve fan gürültüsü. |
| **FPS göstergesi** | **Kapalı**, Sağ üst, Sağ alt, Alt orta, Sol alt, Sol üst, Üst orta | Kare hızını ve mevcut 3D çözünürlüğü seçilen yerde gösterir, oynarken de, örneğin `60 FPS - 1920X1080`. |
| **Fişek göstergesi** | **Sol üst**, Üst orta, Sağ üst, Sağ alt, Alt orta, Sol alt | Bir maç sırasında [fişek göstergesinin](Using-the-mod-tr#the-shell-display) (sayılar, fişek sırası ve skor tablosu satırı) durduğu yer. Sağda veya ortada metni o tarafa hizalanır. FPS göstergesi aynı yeri kullanırsa, onu örtmek yerine fişek göstergesinin hemen üstüne yerleşir. |

## <a name="shadow-resolution-in-detail"></a>Ayrıntılı gölge çözünürlüğü

Oyundaki her lamba gölgesini tek bir ortak dokuya, **gölge haritasına**, çizer (Godot buna
gölge atlası der). Seçtiğin değer onun piksel cinsinden kenar uzunluğudur. Oyun bu haritayı dört
çeyreğe, çeyrekleri de yuvalara böler: büyük, yakın bir ışık büyük bir yuva alır, küçük ve uzak ışıklar
bir çeyreği 8 × 8'e kadar yuvada paylaşır. Orijinal 4096'da böyle küçük bir yuva 64 × 64 pikseldir;
16384'te 256 × 256'dır.

Gördüklerin (oyunun masasında test edildi, gölge filtresi *Sert*):

| Değer | Ne olur |
|---|---|
| 32 - 1024 | Çoğu gölge kaybolur. 64 ve 128'de masada halka desenleri („shadow acne”) görünür. |
| 2048 | Gölgeler geri gelir, belirgin şekilde tırtıklı, köşeli kenarlarla. |
| **4096** | Orijinal. |
| 8192, 16384 | Daha keskin, daha temiz gölge kenarları. |
| 32768 ve üstü | Yalnızca bu kadar büyük bir dokuya izin veren bir grafik kartında daha keskin (aşağıya bak). Aksi halde tam olarak kartın sınırı gibi görünür. |

32'nin altındaki değerler sunulmaz: bir yuva 2 pikselden az alır, motor o zaman her karede başarısız olur
ve görüntü kararır.

### <a name="the-automatic-check-max"></a>Otomatik kontrol: „(MAKS)”

Bir grafik kartı yalnızca kenar başına belirli bir boyuta kadar doku oluşturabilir. Mod her başlangıçta karta
bu sınırı sorar:

| Grafik kartları (2026 itibarıyla) | En büyük doku |
|---|---|
| Intel (tümleşik ve Arc), AMD Radeon | 16384 |
| NVIDIA GeForce, RTX 5090'a kadar | 32768 |

Bugün hiçbir PC grafik kartı 32768'den fazlasına izin vermez (kaynak:
[Vulkan Hardware Database](https://vulkan.gpuinfo.org/displaydevicelimit.php?name=maxImageDimension2D&platform=windows)).
Kartının izin verdiğinden fazlasını seçersen, mod kartın sınırını kullanır ve değere **(MAKS)** ekler,
örneğin `65536 PX (MAKS)`. Hiçbir şey bozulmaz. Ve bir gün daha büyük dokulara izin veren bir kart çıkarsa,
daha büyük değerler onda mod güncellemesi olmadan çalışır.

### <a name="graphics-memory"></a>Grafik belleği

Gölge haritası piksel başına 2 bayt gerektirir. Mod güneş benzeri (yönlü) ışıkların haritasına da aynı
boyutu verir; bir sahne onu kullanırsa bellek iki katına çıkar:

| Değer | Bir gölge haritası | İki harita |
|---|---|---|
| 4096 | 32 MB | 64 MB |
| 8192 | 128 MB | 256 MB |
| 16384 | 512 MB | 1 GB |
| 32768 | 2 GB | 4 GB |
| 65536 | 8 GB | 16 GB |
| 131072 | 32 GB | 64 GB |
| 262144 | 128 GB | 256 GB |

Yani 131072 zaten çok belleği olan bir sunucu grafik kartı gerektirirdi, 262144 ise bugün herhangi bir grafik kartında
olandan fazla bellek. Bir kart bir boyuta izin verip belleği tükenirse, gölgeler bozulabilir veya
oyun donabilir, [beta işleme sınırında](#beta-render-limit) olduğu gibi. O zaman değeri yeniden düşür.
## <a name="what-the-3d-resolution-means-on-your-monitor"></a>3D çözünürlüğün monitöründe anlamı

| Monitör | 2160p | 4320p | İşleme sınırı 2x ile en yüksek | Betada en yüksek |
|---|---|---|---|---|
| 1920×1080 | 3840×2160 (4K) | 2x ile 3840×2160 (MAKS), 4x ile 7680×4320 | 3840×2160 (4K) | 8x ile 15360×8640 (16K) |
| 2560×1440 | 3840×2160 (4K) | 2x ile 5120×2880 (MAKS), 4x ile 7680×4320 | 5120×2880 (5K) | 8x ile 15360×8640 (16K) |
| 3840×2160 | 3840×2160 (= Yerel) | 7680×4320 (8K) | 7680×4320 (8K) | 4x ile 15360×8640 (16K) |

Oyun Godot 4.1 üzerinde çalışır; bu, 3D sahneyi en fazla **kenar başına ekran çözünürlüğünün iki katında**
(dört kat piksel) işler. İşleme sınırı 2x ile alabileceğin en fazla budur, örneğin
*Yerel* ve %200 süper örneklemeyle ulaşılır. Çözünürlük ve süper örnekleme birlikte işleme sınırının izin verdiğinden
fazlasını isterse, mod izin verdiği kadarını işler ve FPS göstergesi **(MAKS)** ekler, örneğin
1440p ekranda %150 süper örneklemeyle 2160p. *Betada en yüksek* sütunu, %200 süper örneklemeyle 4320p
ve bunun için gereken işleme sınırıdır. Godot 4.1'de SMAA yoktur; daha da yumuşak kenarlar için
MSAA, FXAA veya TAA ekle.

## <a name="render-limit-2x-or-4x-16x"></a>İşleme sınırı: 2x mi 4x-16x mi?

İşleme sınırı, 3D görüntünün **kenar başına** ekranından ne kadar büyük olabileceğine karar verir. Yalnızca
3D çözünürlük ve süper örnekleme birlikte ekranının iki katından fazlasını istediğinde önemlidir. Sayfa aynı
açıklamayı ayarın altında gösterir.

- **2x** (varsayılan) oyunun motorunun kendi başına yapabildiğidir: ekranının iki katı genişliğe ve iki katı
  yüksekliğe kadar, yani dört kat piksel. Her PC'de güvenli ve kararlı.
- **4x, 8x ve 16x** modun bir **betasıdır**: kenar başına 4, 8 veya 16 kata kadar. Mod sahneyi
  gizli, çok daha büyük bir görüntüye işler ve pencereye küçültür. Kenarlar ve ince ayrıntılar daha da
  temizlenir, ama bu **son derece zorlayıcıdır** ve güçlü grafik kartları içindir. Önce MSAA ve TAA'yı kapat.

**1080p ekranda** örnek (1920×1080):

| İşleme sınırı | En büyük 3D görüntü | Gerektiği durum |
|---|---|---|
| **2x** | 3840×2160 (4K) | 2160p'ye kadar veya %200 süper örneklemeyle 1080p |
| 4x (beta) | 7680×4320 (8K) | 4320p veya %200 süper örneklemeyle 2160p |
| 8x (beta) | 15360×8640 (16K) | %200 süper örneklemeyle 4320p, modun sunduğu en yüksek |
| 16x (beta) | burada 8x ile aynı | yalnızca 1080p'den küçük ekranlarda, örneğin 1366×768 |

Yani işleme sınırı bir güvenlik sınırıdır: gerçekten daha yükseğe çıkmak istemiyorsan 2x'te bırak.

## <a name="beta-render-limit"></a>Beta işleme sınırı

İşleme sınırı **4x**, **8x** ve **16x** motorun 2x'ini aşar. Pencere o zaman 3D'yi kendisi çizmeyi bırakır.
Ekran görüntünün 2, 4 veya 8 katı büyüklüğünde gizli bir görüntü sahneyi yine en fazla 2x'te işler ve
bir filtre onu pencereye ortalayarak küçültür. Oyunun kendi ekran efektleri, retro filtre gibi,
yine üstte durur. Tıklamalar her zamanki gibi çalışır. Gölgeler, parlaklık, parıltı, keskinleştirme ve bant giderme
betada da çalışır.

- **Bu bir betadır ve son derece zorlayıcıdır.** Güçlü bir grafik kartının neler yapabildiğini test etmek içindir.
  Tümleşik bir Intel GPU 10240×5760'ta yaklaşık 1 FPS, bir GeForce RTX 3050 (6 GB)
  15360×8640'ta yaklaşık 1 FPS verdi (bkz. [Motorun yapabildikleri](#what-the-engine-can-do)).
- **En yüksek görüntü 15360×8640'tır (16K):** %200 süper örneklemeyle 4320p. Gereken işleme sınırı
  ekranına bağlıdır: 4K ekranda 4x, 1080p ve 1440p'de 8x, 1366×768 gibi daha küçük ekranlarda
  16x. İşleme sınırı daha düşükse, mod izin verdiği kadarını işler ve FPS göstergesi **(MAKS)**
  ekler. Godot 4.1 ayrıca her 3D görüntüyü her grafik kartında kenar başına 16384 piksele sınırlar.
- **2x'in üstüne çıkmadan önce MSAA ve TAA'yı kapat.** Sayfa da sana bunu hatırlatır. Betada da
  çalışırlar, ama grafik belleğini katlarlar. Tümleşik bir Intel GPU'da ölçüldü:

  | 3D görüntünün pikseli başına | Grafik belleği |
  |---|---|
  | MSAA ve TAA olmadan | yaklaşık 26 bayt |
  | 8x MSAA | yaklaşık 102 bayt daha |
  | TAA | yaklaşık 53 bayt daha |

  15360×8640'ta bu, MSAA olmadan yaklaşık 3,5 GB, 8x MSAA ile yaklaşık 17 GB eder. Diğer kartlar farklıdır:
  bir GeForce RTX 3050, FXAA ve 16384 gölge çözünürlüğüyle, MSAA, TAA ve parıltı olmadan 15360×8640'ta yaklaşık
  4,6 GB'a kadar ihtiyaç duydu.
- **Grafik belleği tükendiğinde oyun donar.** Godot bunu yakalayamaz. Ctrl+Alt+Del'e bas,
  Görev Yöneticisi'ni aç ve oyunu orada sonlandır.
- **Çökme koruması:** beta açıkken oyun düzgün kapanmazsa, bir sonraki başlangıç işleme sınırını
  2x'e geri alır ve `İŞLEME SINIRI YİNE 2X: SON OYUN DÜZGÜN KAPANMADI` gösterir. Diğer tüm
  ayarlar olduğu gibi kalır.

## <a name="other-aspect-ratios"></a>Diğer en boy oranları

16:10, 21:9 veya diğer ekranlarda oyun her zaman 16:9 bir görüntü gösterir ve ekranın geri kalanını siyah çubuklarla doldurur. Çözünürlük
değerleri o 16:9 görüntünün yüksekliğini ifade eder. Örneğin 1920×1200 bir ekranda görüntü
1920×1080'dir, yani her şey 1080p bir ekrandaki gibi çalışır.

## <a name="suggestions"></a>Öneriler

| İstediğin | Dene |
|---|---|
| Orijinal görünüm | **[ SIFIRLA ]** |
| Orijinal piksel görünümü, ama temiz kenarlarla | Orijinal, süper örnekleme %200 |
| Daha keskin, ama yine orijinale yakın | Yerel, retro filtre açık, doku filtresi orijinal |
| Güçlü bir grafik kartında çok keskin | Yerel, süper örnekleme %200, MSAA 4x, anizotropik 16x, keskinleştirme %25 |
| Oyunun çıkabileceği kadar keskin (beta, yalnızca en iyi grafik kartları) | 4320p, süper örnekleme %200, işleme sınırı 8x (4K ekranda 4x), MSAA kapalı, TAA kapalı, FXAA açık |
| Zayıf veya tümleşik grafikte daha keskin | 720p veya 1080p, FSR 1.0, FXAA açık, keskinleştirme %50 |
| Daha net gölgeler | Gölge çözünürlüğü 8192, gölge filtresi orta veya yüksek |
| Köşeli retro gölgeler | Gölge çözünürlüğü 2048, gölge filtresi sert |
| Zayıf bir PC'de biraz daha fazla FPS | Gölge çözünürlüğü 2048 (altında çoğu gölge kaybolur) |
| Göstergeler yoldan çekilsin | Fişek göstergesi ve FPS göstergesi altta, örneğin sol alt ve sağ alt |
| Retro görünüm olmadan yumuşak renkler | Retro filtre kapalı, bant giderme açık |
| Karanlık odalar daha kolay görünsün | Parlaklık %130 veya %150 |
| Daha sessiz, daha serin bir PC | FPS sınırı 60 (veya monitörünün hızı) |

## <a name="performance"></a>Performans

Daha yüksek ayarlar performansa mal olur ve oyunun kendisi bazı odalarda zaten zorlayıcıdır. Zayıf veya
tümleşik grafikte *Yerel* veya daha fazlası kare hızını yarıya indirebilir. Bir ayarın PC'nde neye mal olduğunu
görmek için **FPS göstergesini** aç. Oyun takılıyorsa önce işleme sınırını 2x'e geri al, sonra süper örneklemeyi kapat,
sonra 3D çözünürlüğü düşür, sonra MSAA'yı, sonra gölge çözünürlüğünü ve gölge filtresini.
Parlaklık, keskinleştirme, bant giderme, VSync ve FPS sınırı neredeyse hiçbir şeye mal olmaz.

## <a name="good-to-know"></a>Bilmekte fayda var

- Grafik ayarları yalnızca oyunun kendi ekranında nasıl çizildiğini değiştirir. **Skor tablosunu veya Steam başarımlarını
  asla etkilemezler**.
- Menünün kendisinin kapalı olduğu **çok oyunculuda** da etkin kalırlar. Onları değiştirmek için tek oyunculuya
  geri dön.
- Mod Godot'un kendi işleme ayarlarını kullanır (işleme ölçeği, kenar yumuşatma, doku filtreleri, gölge haritası boyutu
  ve filtresi, sahnenin pozlaması ve parıltısı, bant giderme, VSync, kare hızı sınırı) ve oyunun kendi renk azaltma
  filtresini gösterir veya gizler. Keskinleştirme, modun yalnızca 3D görüntünün üstünde duran küçük bir ekran gölgelendiricisidir.
  Beta işleme sınırı için kendi gizli görüntüsünü ekler. Oyunun ayar dosyasını veya herhangi bir oyun dosyasını
  değiştirmez.
- **Sunulmayanlar:** ortam perdelemesi (SSAO, SSIL), ekran alanı yansımaları ve bloom olmadan parıltı
  oyunun sahnelerinde test edildi ve orada görünür hiçbir şey değiştirmiyor. Görüş alanı değiştirilemez,
  çünkü oyun onu her karede kendisi ayarlar.
- Eski sürümlerin ayarları korunur; yeni ayarlar orijinalden başlar. v1.5.0'dan önce „açık” olan bir FPS göstergesi sağ üstte kalır.
- v1.1.0 ayarları: eski çözünürlük değerleri **%150** ve **%200**, %150 veya %200 süper örneklemeyle
  **Yerel** olur.
- v0.9.9 ile v1.0.5 arası ayarlar: **Keskin grafik** açıksa, mod bunu 3D çözünürlük
  **Yerel**'e taşır.
