# Verilog hattı: tasarım taslağı (8 Aralık 2026)

Durum: **öneri, uygulanmadı.** Skill'e, araçlara ve haritalara dokunulmadı. Kod yok. Kararı Muhammet verir.

Kaynak (kanıt kuralı): Muhammet'in 8 Aralık isteği ("Verilog'u bu eğitim plugin'ine göre öğrenebileceğim hâle getirelim; yazmaktan çok okuyabilme ve tasarlayabilme odaklı"). Aşağıdaki her kural önerisinin yanında ayrıca dayandığı kayıt yazılı. Verilog için henüz hiç oturum gözlemi yok; bu yüzden buradaki öğretim kuralları **hipotez**, pilotta doğrulanacak.

---

## 1. Bu iş üç eksende nereye düşüyor

28 Kasım kararıyla her öğrenim projesi üç eksenle tanımlanıyor (alan, materyal, hedef).

| Eksen | Verilog hattı için öneri |
|---|---|
| Alan | Dijital tasarım / HDL (Verilog, sentezlenebilir alt küme) |
| Materyal | **(8 Aralık kararı: multimetre FPGA kodu şimdilik bağlanmayacak, sonraya kaldı.)** Önce öğretici örnekler (küçük modüller), sonra **hazır gerçek kod**. İlk aday: multimetre projesinin FPGA tarafı (Arty üzerindeki SPI/ADC okuyucu, varsa). Yoksa küçük, iyi yazılmış açık kaynak bir modül (ör. UART). |
| Hedef | İki hedef birlikte: **okuma** (hazır sistem analizi hedefinin HDL karşılığı) ve **blok düzeyinde tasarlama** (kısıttan kurma). Kod yazma hedef değil. |

"Yazmadan tasarlamak" ne demek, açık olsun: Muhammet blok şeması, durum diyagramı ve zaman diyagramı üretir; kodu gerekirse Claude onun çizdiğinden **birebir** çevirir; doğru mu, simülatör söyler. Böylece tasarım becerisi yazma becerisinden ayrı sınanır.

**Kapsam ve maliyet kararıyla gerilim (28 Kasım, "bir dikey dilim önce"):** O öneri, genellemeye ancak elektronik dilimi çalıştıktan sonra geçilmesini söylüyor (henüz onay bekliyor). Verilog ikinci bir dilim olur. Önerim: çekirdek/paket ayrımını (madde 5-6) şimdi büyük bir yeniden yazımla yapmamak; Verilog'u mevcut **konu paketi** mekanizmasıyla (`educator-verilog`) ve en az araç değişikliğiyle başlatmak. Verilog pilotu, çekirdekte neyin gerçekten devreye bağlı olduğunu da ölçmüş olur. Bu bir karar noktası (bölüm 7).

---

## 2. Önkoşullar ve köprü: dijital mantıktan bildikleri

Harita, Muhammet'in sınıfta gördüğü dijital mantığa dayanır. Ne bildiğini varsaymıyoruz (28 Kasım madde 8): başlangıçta kısa, teklif edilen bir tanı testi (5-8 soru, her biri çizimli) yapılır ve sonuç öğrenci modeline `digital-*` kavramları olarak girer.

Tanı testinin kavramları (her biri haritada bir `depends_on` hedefi):
- `dl-gates`: kapılar, doğruluk tablosu
- `dl-mux`: çoklayıcı (seçme ucu ile girişlerden birini seçme)
- `dl-adder`: toplayıcı, ikili sayı, taşma
- `dl-dff`: D flip-flop (saat kenarında örnekleme)
- `dl-register`: yazmaç (birden çok FF, ortak saat), sayaç
- `dl-fsm`: durum makinesi (durum, geçiş, çıkış; Moore/Mealy)
- `dl-timing`: saat periyodu, kurulum süresi (setup) fikri, kombinasyonel gecikme

Bilmediği bir kavram çıkarsa, o kavram Verilog haritasına ayrı bir ünite olarak girmez; ilgili Verilog ünitesinden önce kısa bir "köprü ünitesi" (Bx.y) olarak eklenir. Böylece harita her zaman onun gerçek bilgisinden başlar.

**Köprü resmi ilkesi:** Elektronikte her ünite "gördüğü bir devreden" başlıyordu. Burada her ünite **gördüğü bir dijital mantık şemasından** başlar ve tek bir şeyi değiştirir: önce şema, sonra aynı şemanın Verilog satırları, satırlar şemadaki parçalarla aynı renkle eşlenmiş.

---

## 3. Müfredat haritası taslağı

Kurallar mevcut `maplint` ile aynı: ünite başına en çok 1 kavram, en çok 3 yeni isim; her ünitenin ihtiyacı, bağımlılığı, köprüsü, çizimi, anahtar sorusu, kontrolü, tuzakları, iddiası (claim) ve ölçütü (rubric) olur. Aşağıda ünite listesi ve ihtiyaçlar var; tam alanlar onay sonrası harita kurucu geçişte (Opus, yüksek efor) ve acemi okuyucu ajanıyla doldurulur (skill'in "Before a new region" adımı).

Her ünitenin bir **görev türü** var (bölüm 4): O = okuma, T = tasarlama.

### Bölge V1 · Kod bir donanım tarifidir (kombinasyonel)
Neden önce: okumanın temel alışkanlığı "bu satır hangi donanımı tarif ediyor?" sorusu. Yazılım gibi okumak en sık yanlış model.

| Ünite | İhtiyaç (kısa) | Dayanır | Tanıttığı kavram / isimler | Görev |
|---|---|---|---|---|
| V1.1 Modül = kutu | Bir blok şemasındaki kutunun uçlarını kâğıt dışında tarif etmek | dl-gates | modul-port / `module`, `input`, `output` | O: koddan kutuyu çiz |
| V1.2 `assign` = kablo + kapı | Kutunun içini tarif etmek; satır sırasının önemsiz olduğunu görmek | V1.1 | surekli-atama / `assign`, `wire` | O: çıktıyı tahmin et |
| V1.3 Vektör ve genişlik | 8 bitlik veri yolunu tek isimle taşımak | V1.2, dl-adder | bit-vektoru / `[7:0]`, `8'hFF`, `{}` | O: genişlik ve taşma tahmini |
| V1.4 Örnekleme = kutuları bağlamak | Büyük şemayı küçük kutulardan kurmak (hiyerarşi) | V1.1 | hiyerarsi / örnek adı, `.port(sinyal)` | O: kodlardan üst şemayı çiz |
| V1.5 `always @*` ve seçme | Çoklayıcıyı `if`/`case` ile tarif etmek | V1.2, dl-mux | kombinasyonel-blok / `always @*`, `case` | O: hangi mux? |
| V1.6 İstenmeyen mandal (latch) | Bir dalı unutmak neden donanıma bellek ekler | V1.5 | latch-cikarimi / — | O: hatayı bul (sentezle doğrulanır) |

### Bölge V2 · Saat ve durum (ardışıl mantık)
| Ünite | İhtiyaç | Dayanır | Kavram / isimler | Görev |
|---|---|---|---|---|
| V2.1 `always @(posedge clk)` = FF | Saatle örnekleyen yazmacı tarif etmek | dl-dff, V1.5 | kenar-tetikli-blok / `posedge`, `reg` | O: dalga biçimi tahmini |
| V2.2 `<=` ile hepsi birlikte | İki yazmacın aynı kenarda yer değiştirmesi | V2.1 | blokajsiz-atama / `<=`, `=` | O: iki sürümün dalgasını karşılaştır |
| V2.3 Sıfırlama | Açılışta bilinen duruma gelmek; `x` nedir | V2.1 | reset / `rst`, `x` | O: zaman diyagramı |
| V2.4 Sayaç = yazmaç + toplayıcı | Saat saymak, etkinleştirme (enable) | V2.2, V1.3 | sayac-deseni / `en` | O + T: sayaç blok şeması |
| V2.5 Kaydırmalı yazmaç | Seri veriyi paralele çevirmek (SPI'ya köprü) | V2.4 | kaydirma / — | T: zaman diyagramından blok şeması |

Not: `reg` adı "yazmaç" demek değil; V2.1'in tuzaklarına girer.

### Bölge V3 · Kontrol: durum makineleri ve veri yolu/kontrol ayrımı
| Ünite | İhtiyaç | Dayanır | Kavram | Görev |
|---|---|---|---|---|
| V3.1 FSM'nin üç parçası | Koddaki durum yazmacı, sonraki durum mantığı ve çıkış mantığını ayırmak | V2.3, dl-fsm | fsm-kod-deseni | O: koddan durum diyagramı çiz |
| V3.2 Moore mu Mealy mi | Çıkışın bir saat erken/geç gelmesinin nedeni | V3.1 | moore-mealy | O: dalga tahmini |
| V3.3 Veri yolu + kontrol | Sayaç/kaydırıcıyı bir FSM'nin yönetmesi | V3.1, V2.5 | datapath-control | O: gerçek koddan iki kutuyu ayır |
| V3.4 FSM tasarla | Bir protokol tarifinden durum diyagramı | V3.3 | — (uygulama) | T: kısıttan kurma |

### Bölge V4 · Blok düzeyinde tasarım
| Ünite | İhtiyaç | Dayanır | Kavram | Görev |
|---|---|---|---|---|
| V4.1 Önce arayüz | Portları ve zaman diyagramını koddan önce yazmak | V3.4 | arayuz-tanimi | T: arayüz + zaman diyagramı |
| V4.2 El sıkışma (valid/ready) | İki blok hızları farklıyken veriyi kaybetmemek | V4.1 | handshake | O + T |
| V4.3 Parametreler | Aynı bloğu farklı genişlikte kullanmak | V1.3 | parametre / `parameter` | O |
| V4.4 Vaka: SPI ADC okuyucu | Genel bir SPI ADC'den örnek okumak (multimetreye bağlama sonraya) | V4.2, V2.5 | — (vaka) | T: tüm blok şeması, sonra referansla karşılaştır |

### Bölge V5 · Gerçek kodu okumak
| Ünite | İhtiyaç | Dayanır | Kavram | Görev |
|---|---|---|---|---|
| V5.1 Okuma stratejisi | Yüzlerce satırlık bir dosyada kaybolmamak: portlar → yazmaçlar → FSM → veri yolu | V3.3 | okuma-stratejisi | O: dosyadan tek sayfalık özet şeması |
| V5.2 Saat alanı geçişi (CDC) | Başka saatten gelen sinyalin neden iki FF'den geçtiği | V2.1, dl-timing | senkronizer | O |
| V5.3 Simülasyon ile sentez farkı | Testbench'teki `#10` neden donanım değil | V2.1 | sim-vs-sentez | O |

### Eleştirel okuma hattı (8 Aralık ek isteği): üç ayrı beceri
Kaynak: Muhammet, 8 Aralık: "AI'ın olası hatalarını, kötü tasarım mantıklarını, kötü kod uygulamalarını ayırt edebilmem gerekir. Bunlar apayrı beceriler."

Bunlar V1-V5'in "doğru kodu anlamak" hedefinden farklı: kodun **yanlış ya da kötü** olduğunu görmek. Üç ayrı beceri olarak, öğrenci modelinde ayrı kavramlarla izlenir; böylece biri iyi, öteki zayıf olabilir. Her biri ayrı bir bölge değil, **örgülü** ilerler: ilgili temel ünite kapandıktan sonra o temele dayanan eleştiri ünitesi gelir (ör. V1.6 latch'ten sonra E-K.1). Ayrı bir bölge olarak sona bırakılırsa temel kavram soğumuş olur.

**E-AI · Yapay zekânın tipik Verilog hataları.** Ölçü: AI'ın ürettiği bir kodda şüpheli yeri bulmak ve neden şüpheli olduğunu söylemek.
- Uydurma ya da karışık sözdizimi (SystemVerilog yapılarının Verilog dosyasında görünmesi, var olmayan sistem görevleri).
- Sentezlenmeyen yapılar (`initial` ile donanım ilk değeri, döngüyle "zaman bekleme", `#` gecikmesi tasarım kodunda).
- Yazılım gibi düşünme izleri (sıralı çalışacağını varsayan `=` zinciri, her çevrimde değişen değişkeni ara değer sanmak).
- Eksik köşe durumları: sayaçta bir eksik/fazla (off-by-one), taşma, sıfırlamada unutulan yazmaç.
- Kendi kendini doğrulayan testbench (beklenen değeri aynı mantıkla hesaplayan, ya da hiçbir şey karşılaştırmayan test).
- Güvenle yazılmış ama yanlış açıklama (kod ile yorum satırı ayrı şey söylüyor).

**E-T · Kötü tasarım mantığı.** Ölçü: kod derlense ve simülasyonda çalışsa bile tasarımın neden kötü olduğunu söylemek.
- Kombinasyonel döngü, saat kapılama (gated clock), türetilmiş saat, saat alanı geçişinin hiç ele alınmaması.
- Kontrol ile veri yolunun iç içe olması; gereğinden büyük FSM; el sıkışmasız veri aktarımı (veri kaybı).
- Kritik yolu uzatan tek çevrimlik dev kombinasyonel blok.

**E-K · Kötü kod uygulamaları.** Ölçü: çalışan ama bakımı, okunması ya da sentezi riskli kodu ayırt etmek.
- Aynı blokta `=` ile `<=` karışımı; bir sinyalin iki bloktan sürülmesi (multiple drivers).
- Sihirli sayılar (parametre yerine), örtük ağ (`default_nettype` açık), port bağlantısında sıraya dayanma.
- Tutarsız isimlendirme, aktif-düşük sinyalin adından belli olmaması.

Her becerinin örnek havuzu: küçük, **bilerek kusurlu** parçalar. Kaynakları: elle yazılmış klasik hatalar ve (ayrı bir hazırlık geçişinde, öğretim sırasında değil) bir modele ürettirilip simülatör/sentezle kusuru doğrulanmış gerçek AI çıktıları. Her parçanın kusuru kayıtlıdır (satır numarası, tür, neden); "doğru cevap" öğretmenin o anki kanaati değildir.

**Karar (8 Aralık, Muhammet):** "apayrı skiller" = ayrı **beceriler**. Üçü `educator-verilog` paketinde kalır, öğrenci modelinde ayrı kavramlarla izlenir; ayrı skill dosyası yok.

Kapsam dışı (bilinçli): testbench yazmak, SystemVerilog, zamanlama raporu okumak, `generate`. Gerekirse bölüm kapanışında "yan bölüm" önerisi olur (28 Kasım akşam, öneri 2: mini harita).

Toplam yaklaşık 24 temel ünite ve her beceriden 3-5 eleştiri ünitesi. İlk pilot için V1 + V2 (11 ünite) yeterli; V3 sonrası pilot sonucuna göre kesinleşir.

---

## 4. Okuma ve tasarlama görevleri ve kör izleyici

Bugünkü değerlendirme zinciri değişmeden kalır: güven sorusu → stash (cevap, gerekçe, güven, yardım düzeyi, iddia, ölçüt) → kör izleyici yalnızca stash'i görür. Değişen şey, görev türleri ve stash'e giden **kanıtın biçimi**.

### 4.1 Görev türleri (28 Kasım madde 10'un bu alana ilk uygulaması)
Okuma (O):
- **O1 Tahmin:** kısa bir kod parçası (en çok ~12 satır, satır numaralı) ve giriş dalgaları verilir; çıkışı tahmin eder. Ölçütün doğru cevabı simülatörden gelir.
- **O2 Donanıma eşleme:** "Bu kod kaç FF, hangi mux, mandal var mı?" Doğru cevap sentez aracından gelir.
- **O3 Şemaya çevirme:** koddan blok şeması ya da durum diyagramı çizer (kâğıt + fotoğraf; 28 Kasım kararı).
- **O4 Hata bulma:** bilerek hatalı bir parça (mandal, `=`/`<=` karışıklığı, eksik sıfırlama). Bu, 27 Kasım'da not edilen "hatalı örnek" adayıyla aynı mekanizma; burada bir soru tipi olarak kullanılır.

Tasarlama (T):
- **T1 Kısıttan kurma:** kara kutu (portlar, saat, istenen davranış zaman diyagramıyla) verilir, içi boş; blok şeması çizer (28 Kasım madde 2).
- **T2 Durum diyagramı:** bir protokol tarifinden FSM.
- **T3 Zaman diyagramı önce:** davranışı dalga olarak tarif eder.

Eleştirel okuma (E):
- **O5 Uygun olanı seç:** iki (ya da üç) parça ve bir şart listesi verilir ("sıfırlama eşzamanlı olacak, gecikme bir çevrimi geçmeyecek"); şarta uyanı seçer ve hangi şartın ötekini elediğini söyler.
- **O6 Hatalı satırı işaretle:** satır numaralı kusurlu parça; satırı tek dokunuşla seçer (satır numaraları seçenek olarak), sonra nedenini yazar. Seçim ile neden ayrı puanlanır: doğru satır + yanlış neden = kavram yanılgısı.
- **O7 Kusur türü:** işaretlenen kusurun AI hatası mı, tasarım hatası mı, kod uygulaması mı olduğunu söyler (üç becerinin ayrı izlenmesi için).

### Sınav modu (8 Aralık ek isteği)
Kaynak: Muhammet, 8 Aralık: "test/sınav mantığı eklenmeli: kod verilir şemaya çeviririm; iki snippet verilir şarta uyanı seçerim; hatalı kod verilir hatalı kısmı işaretlerim."

Öğretim döngüsünden ayrı bir mod. 28 Kasım'daki "kısa test bileşeni" (madde 1, 8, 9) ile aynı mekanizma, daha sıkı kurallarla:
- **Başlatma:** Muhammet "sınav" der ya da bölüm kapanışında teklif edilir. Kapsam (hangi bölge/beceri), soru sayısı (öneri 5-8) ve isterse süre baştan söylenir.
- **Karışık soru türleri:** O1-O7 ve T1'den, kapsamdaki kavramları dengeli kapsayacak şekilde. Sorular önceden hazırlanır ve kâhinle doğrulanır; sınav sırasında üretilmez.
- **Sınav sırasında:** ipucu yok, ara karar yok, açıklama yok. Her cevaptan sonra güven sorusu ve stash (`assistance: unassisted`, `mode: exam`). Ders sırasında hiç görülmemiş yüzeyler kullanılır; bu, yanılgı çözüldü kuralının ikinci şartını da karşılar.
- **Sonunda:** soru soru sonuç (önce cevap, sonra doğrusu, gerekçesi), güven ile sonuç uyumu, beceri bazında özet (okuma / tasarlama / E-AI / E-T / E-K). Yanlışlar hata teşhisi adımına girer.
- **Kör izleyici:** sınav stash'i en güçlü kanıttır; seviye 3 için yeterli sayılabilir. Seviye düşüşü de buradan gelebilir.
- **Kayıt:** sınavın soruları, cevapları ve puanı bir sınav kaydına (`log/` altında `exam` türü) yazılır; aynı soru bir sonraki sınavda tekrarlanmaz.

Kod yazdırılmaz. Yalnızca isterse kısa bir satırı kendisi yazar.

### 4.2 Kanıt biçimleri
- **Kâhin (oracle) sonucu:** O1 ve O2'de doğru cevabı araç hesaplar (elektronikte `calc` neyse burada simülatör ve sentez o). Stash'e `oracle: {tool, sonuç}` eklenir; izleyici tahmin ile sonucu kendisi karşılaştırır.
- **Çizim yazıya dökümü:** O3/T1/T2'de fotoğraf gelir. Claude çizimi yapılandırılmış bir metne çevirir (kutular, bağlantılar, durumlar, geçişler) ve Muhammet'e "böyle mi çizdin?" diye **onaylatır**. Stash'e fotoğraf yolu + onaylı döküm girer. Neden: izleyici öğretmenin yorumunu değil, öğrencinin onayladığı çizimi görmeli.
- **Birebir çeviri + simülasyon (T1, T2):** Claude onun şemasını **düzeltmeden** Verilog'a çevirir; belirsiz bir yer varsa sorar, tahmin etmez. Testbench (ünitenin kısıtlarından, önceden hazırlanmış) çalışır; sonuç (geçti / hangi çevrimde ayrıldı) stash'e girer. Sonra doğrulama sırası: önce kendi tasarımının dalgası, sonra referans çözüm aynı yerleşimle yan yana.
  - Risk: çeviri sırasında Claude farkında olmadan hatayı düzeltir. Önlem: çeviriyi eleştirmen ajanı ("bu kod bu dökümle birebir mi?") kontrol eder.

### 4.3 Seviyeler bu alanda ne demek
Seviye tanımları aynı kalır; yalnızca kanıt örnekleri pakete yazılır:
- 1 gösterildi; 2 kontrol parçasında doğru tahmin (O1/O2); 3 görmediği bir gerçek koddan doğru şema ya da simülasyonu geçen kendi tasarımı; 4 sorulmadan fark etme (ör. mandalı kendiliğinden görmek).
- Okuma ve tasarlama aynı kavramın iki ayrı kanıtıdır. Öneri: kavram kaydına `evidence_kind: read|design` eklenir; böylece "okuyabiliyor ama tasarlayamıyor" ayrımı görünür. (Bu model şemasına küçük bir ek; araç değişikliği değil.)

---

## 5. Çizimler

Elektronikteki "her devre sorusu kendi çizimiyle gelir" kuralının karşılığı: **her kod sorusu, kod parçası (satır numaralı) ve onun donanım resmiyle gelir**; istisna, soru zaten o resmi çizdirmekse (O3, T1). Çizim türleri:
- Blok şeması (kutular, portlar, veri yolu genişliği),
- Zaman diyagramı (saat, sinyaller, sorulan sinyal "?" ile),
- Durum diyagramı,
- Kod + şema yan yana, satır ↔ parça aynı vurgu rengiyle.

Panonun sınıfları (`w`, `hl`, `good`/`bad`) yeterli; numaralı çizim kuralı aynen geçerli ("Görsel V2.3"). Pano sembol paleti Verilog için: `<=`, `=`, `posedge`, `always @*`, `'b`, `'h`, `{ }`, `[7:0]`, `assign`, `case`.

---

## 5b. Pano ve müfredat ekleri (8 Aralık akşam, Muhammet kabul etti)

Kaynak: bu thread'deki öneriler ve Muhammet'in 8 Aralık cevabı ("a2 gerek yok, dalga tahmini gereksiz uğraştırıcı; geri kalanı iyi").

**Pano (artifact):**
1. **Tıklanabilir kod görünümü:** satır numaralı kod; O6'da hatalı satır dokunarak işaretlenir; satırın üstüne gelince blok şemasındaki karşılığı yanar (28 Kasım madde 3-4'ün kod hâli).
2. ~~Dalga tahmin ızgarası~~ **reddedildi.** Sonucu: O1 tahmin soruları hücre hücre dalga doldurtmaz. O1 tek bir soruya iner ("3. kenardan sonra q kaç?", ya da 2-4 seçenekli: hangi dalga doğru?). Yorum: reddedilen şey ızgaranın uğraşı olarak okundu; O1'in kendisi de istenmiyorsa ayrıca söylenmeli.
3. **Sınav ekranı:** sınav modu panoda: tek dokunuşla cevap, güven sorusu, sona kadar geri bildirim yok, stash'e doğrudan yazım.
4. **Kusur kütüphanesi:** kusurlu parçaların kataloğu (satır, tür: E-AI / E-T / E-K, neden, kâhin kanıtı). Muhammet havuzu inceleyip onaylayabilir; sınav aynı soruyu tekrar sormaz.

**Müfredat:**
1. **T4 Şartname yazma:** portlar, zaman diyagramı, köşe durumları, sıfırlama davranışı. Kodu AI yazacaksa asıl tasarım işi budur. V4.1'e (arayüz önce) bağlanır.
2. **Kapanış vakası "AI ile çalışma" (V4.4):** Muhammet şartnameyi yazar, bir model kodu üretir, o üç beceriyle inceler, simülatör karar verir.
3. **Kendi inceleme listesi:** her eleştiri ünitesinden sonra kendi sözleriyle bir madde ekler; sınavlarda yanında olur (teach-back adayının hafif biçimi).
4. **Örgü sırası:** E-K.1 V1.6'dan, E-AI.1 V2.2'den, E-T.1 V3.3'ten sonra.

## 6. Skill ve araçlarda neyin genelleşmesi gerekiyor

### 6.1 Yeni konu paketi: `educator-verilog` (skill'deki şablonla)
İçerik: kapsam ve hedef (bölüm 1), önkoşul tanı listesi (bölüm 2), notasyon ve terimler (TR/EN: yazmaç/register, mandal/latch, blokajsız atama/nonblocking…), çizim türleri (bölüm 5), tuzaklar (aşağıda), görev türleri (bölüm 4.1), kaynaklar. İnceleme kartıyla önerilir.

Tuzak listesi (pakete, her biri bir ünitenin `traps` alanına bağlanır): kodu sırayla çalışan program sanmak; `reg` = yazmaç sanmak; `=` ile `<=` karışıklığı; eksik dalla mandal; eksik duyarlılık listesi (eski `always @(a)` kodlarında); genişlik uyuşmazlığında sessiz kesme; `x`'in "sıfır" sanılması; testbench gecikmelerinin donanım sanılması.

### 6.2 SKILL.md'de devreye bağlı yerler (genelleştirme önerisi; metin değişikliği kartla gelir)
| Bugünkü metin | Sorun | Öneri |
|---|---|---|
| "Every number in a message is computed here first" (`calc`) | Verilog'da iddialar sayıdan çok davranış ("bu çıkış 3. çevrimde 1 olur") | "Her sayı ve davranış iddiası konunun kâhin aracıyla doğrulanır: devrede `calc`, HDL'de simülatör/sentez." |
| "Every question about a circuit comes with its drawing" | Kod soruları kapsanmıyor | "about a system or code" + paketin çizim türleri |
| `bridge circuit` | Devreye özgü | `bridge picture` (gördüğü bir şema) |
| description satırı "(circuits, math, design)" | Tetiklenme | "(circuits, digital design/HDL, math…)" |
| Kısıttan kurma istisnası yok | 28 Kasım madde 2 zaten bunu istiyor | T1 görevinde çizim kara kutuyu gösterir, çözümü değil |

Kanıt: 28 Kasım geri bildirimi (madde 2, 5, 6, 10) ve bu istek. Oturum kanıtı yok; Verilog pilotundan sonra kalıcılaşır.

### 6.3 Araçlar (`edu_tools.py`)
1. **Yeni: `hdl` alt komutu (kâhin).** İki iş: (a) `hdl sim`: kod + hazır testbench (ya da giriş dalga tablosu) → çevrim çevrim çıkış tablosu ve zaman diyagramı SVG'si (pano stilinde); (b) `hdl synth`: çıkarılan donanım özeti (FF sayısı, mandal var mı, mux sayısı). **Açık soru, doğrulanmadı:** claude.ai'nin kod ortamında hangi araç kurulabiliyor. Adaylar: Icarus Verilog (sistem paketi; kurulamayabilir), `yowasp-yosys` (pip ile gelen Yosys; sentez ve basit `sim` komutu), ek olarak zaman diyagramı için `wavedrom` (pip). Bu kontrolü burada deneyemedim; ilk iş bir fizibilite denemesi olmalı. Hiçbiri kurulamıyorsa geri plan: küçük modüller için öğretim alt kümesini simüle eden basit bir Python yorumlayıcı. Bu pahalı ve hataya açık, son çare.
2. **`names`: kod farkındalığı.** Bugünkü güvenlik ağı (`LABEL_RE`) büyük harfli etiketleri yakalıyor; Verilog anahtar kelimeleri ve sinyal adları küçük harf (`always`, `posedge`, `data_valid`), yani hiçbiri yakalanmaz. Öneri: ` ```verilog ` blokları içindeki tanımlayıcılar ayrıca taranır; anahtar kelimeler `names.json`'da büyük/küçük harf duyarlı yazımlarla kayıtlı olur; bilinmeyen anahtar kelime "unknown", kayıtta olmayan sinyal adı "unlisted" çıkar. `<=` gibi semboller kayda yazım olarak girebilir (bugünkü kenar kuralı bunu kaldırıyor); `<=`'nin karşılaştırma anlamı ayrı bir isim olarak kaydedilip "ambiguous" uyarısı alır, ki bu Verilog'da gerçek bir karışıklık.
3. **`gate`: sayı kontrolünün yanına davranış kontrolü.** Taslakta Verilog bloğu ve bir davranış iddiası varsa `checks`'e `oracle-check` eklenir. Birimli sayı ayrıştırıcısı (`Ω`, `V`…) dokunulmadan kalır.
4. **`maplint`:** yeni isteğe bağlı alanları tanır (`task_type`, `oracle`, `constraints`); "bridge" alan adının genelleşmesi geriye dönük uyumlu tutulur. Kural seti aynı.
5. **`selftest` / `tests.json`:** `names` için Verilog vakaları ve `hdl` için birkaç vaka. `tests.json` elle etiketlenir: beklenen sonuçları Muhammet onaylar.
6. **Dokunulmayanlar:** `calc`, `svglint`, `transition`, `due`/`review`, `metrics`, `planmap` olduğu gibi kullanılabilir.

**Fizibilite denemesi (8 Aralık akşam, bu ortamda; claude.ai ortamında henüz denenmedi):**
- `yowasp-yosys` (0.71) pip ile kuruldu. Sentez özeti çalışıyor: 4 bitlik sayaç → 4 adet etkinleştirmeli, eşzamanlı sıfırlamalı FF (`$_SDFFE_`) + 6 kapı. Mandal tespiti çalışıyor: `always @* if (en) q = d;` için "Latch inferred for signal q" uyarısı. O2 ve E-K soruları için kâhin hazır.
- Bu derlemede Yosys'in `sim` komutu **yok**. Yerine `sat -seq N` çevrim çevrim simülasyon veriyor: sayaç 0,0,1,2… doğru; `=` ile yer değiştirme hatası (a=b; b=a) beklenen yanlış sonucu veriyor; `-enable_undef` ile sıfırlaması olmayan yazmaç `xxxx` olarak kalıyor (V2.3 için tam aradığımız gösterim). Sınırı: yalnızca eşzamanlı (saatli) tasarımlar, küçük çevrim sayıları; testbench çalıştırmaz, girişler `-set-at` ile verilir.
- Daha güçlü yedek: ortamda `g++` var, Yosys'in CXXRTL çıktısı derlenip gerçek simülasyon yapılabilir. Gerekirse V4 vakasında denenir.
- `wavedrom` (pip) kurulamadı (eski kurulum betiği, `install_layout` hatası). Gerek de yok: zaman diyagramı SVG'sini `edu_tools.py` pano stilinde kendisi çizer (`svglint` ile uyumlu).
- Kalan risk: claude.ai kod ortamında pip'in internete çıkıp çıkamadığı. Öğretim projesinde ilk oturumdan önce tek komutluk deneme gerekir.

Paketleme: betik değişirse `.skill` yeniden yüklenir (skill-packaging notu). `names.json`, harita ve `planmap-V1.json` öğretim projesinin konu verisi olarak kalır.

---

## 7. Karar noktaları

0. **(8 Aralık kararı)** Kapsam: ince başlangıç (A).

1. **Kapsam:** (A) ince başlangıç: paket + `hdl` aracı + `names` kod modu, çekirdek ayrımı sonra; (B) önce çekirdek/paket ayrımı (madde 5-6), Verilog ilk yeni paket olarak. **Öneri: A**; maliyet önlemi 1 ile uyumlu ve Verilog pilotu ayrımın neresi gerektiğini gösterir.
2. **(8 Aralık kararı)** Materyal: multimetre FPGA kodu sonraya; alıştırmalar ondan bağımsız kurulur. Eski soru: Varsa V4.4 ve V5 onun üstüne kurulur; elektronik hattıyla bağ kurmak motivasyonu artırır.
3. **Hedef dengesi:** okuma ile tasarlama ağırlığı. Öneri: V1-V2 çoğunlukla okuma, V3'ten itibaren yarı yarıya.
4. **Kâhin aracı:** fizibilite denemesinin sonucuna göre seçilir.
5. **(8 Aralık kararı)** Eleştirel okuma: ayrı beceriler, aynı pakette.
6. **Süre ve tempo:** son tarih ve haftalık süre (skill'in "Starting a new subject" adımı; öğretim projesinde sorulur).

## 8. Onaydan sonra sıra
1. Kâhin fizibilitesi (claude.ai ortamında kurulum denemesi).
2. `educator-verilog` paketinin taslağı → inceleme kartı.
3. SKILL.md genelleştirme metni (6.2) → inceleme kartı.
4. Araç değişiklikleri (6.3) + `tests.json` vakaları (etiketleri Muhammet onaylar) → `.skill` yükleme.
5. Öğretim projesinde: tanı testi, V1 haritasının kurulumu (harita kurucu + `maplint` + acemi okuyucu), ünite listesinin onayı.
6. V1 pilotu, sonra `metrics` ile ölçüm ve kural emekliliği değerlendirmesi.
