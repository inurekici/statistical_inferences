## İSTATİSTİKSEL ÇIKARIMLAR 
1. Temel Kavramlar: Evren vs. Örneklem
İstatistiksel çıkarımın temelinde iki ana aktör vardır:
	• Popülasyon (Evren): Hakkında bilgi edinmek istediğin tüm grup. (Örn: Türkiye'deki tüm üniversite öğrencileri).
	• Örneklem (Sample): Popülasyonun içinden seçtiğin, üzerinde analiz yaptığın küçük grup. (Örn: Rastgele seçilmiş 1.000 üniversite öğrencisi).
Çıkarım şudur: 1.000 kişiden aldığın sonuçları, "Hata payım nedir?" diye sorarak tüm Türkiye'ye genelleyebilir misin?


2. İstatistiksel Çıkarımın İki Ana Silahı
Veri biliminde çıkarım yaparken genellikle iki yoldan gideriz:
A. Parametre Tahmini (Estimation)
Büyük grubun ortalamasını veya bir özelliğini tahmin etmektir.
	• Nokta Tahmini: "Bu sınıfın boy ortalaması 175 cm'dir." (Tek bir değer).
	• Güven Aralığı (Confidence Interval): "Bu sınıfın boy ortalaması %95 ihtimalle 172 cm ile 178 cm arasındadır." (Veri biliminde bu çok daha değerlidir çünkü belirsizliği de ölçer).
	
B. Hipotez Testleri (Hypothesis Testing)
Bir iddianın doğru olup olmadığını matematiksel olarak kanıtlama çabasıdır.
	• Sıfır Hipotezi ($H_0$): "İlaç işe yaramıyor, her şey tesadüf." (Statüko).
	• Alternatif Hipotez ($H_a$): "Hayır, ilaç gerçekten işe yarıyor!"
Burada en çok duyacağın terim p-value (p-değeri) olacak. Eğer p-değeri çok düşükse (genelde 0.05'ten küçükse), "Bu sonuç tesadüf olamaz!" deriz ve $H_0$ hipotezini reddederiz.

3. Neden Önemli? (Veri Bilimci Gözüyle)
Bir veri bilimci olarak sadece "Ortalama satışımız 100 TL" demezsin. İstatistiksel çıkarım kullanarak şunu dersin:
	"Yaptığımız yeni arayüz değişikliği, satışları rastlantısal olmayacak şekilde %10 artırdı ($p < 0.05$)."
Bu, yöneticine veya müşterine kanıt sunmanı sağlar.



### Bazı Formüller

1. Z-Skoru Formülleri (Uzaklık Ölçer)Z-skoru, bir değerin ortalamadan kaç "birim" uzakta olduğunu söyler.Tek bir veri noktası için:$$Z = \frac{X - \mu}{\sigma}$$Bir grubun ortalaması ($\bar{X}$) için (Senin çağrı merkezi sorun):$$Z = \frac{\bar{X} - \mu}{SE}$$(Buradaki SE, aşağıda açıklanan Standart Hata'dır.)
2. Standart Hata (Standard Error - SE)Grup (örneklem) büyüdükçe hata payının ne kadar azaldığını gösterir.Formül:$$SE = \frac{\sigma}{\sqrt{n}}$$$\sigma$: Anakitle standart sapması.$n$: Örneklem hacmi (kaç kişi/çağrı olduğu).Önemli Not: Standart hatayı yarıya indirmek için $n$'i 4 katına çıkarmalısın.
3. Örnekleme Dağılımı Notasyonu (Yazım Dili)Merkezi Limit Teoremi'ne göre ortalamaların dağılımını ifade ederken kullanılır:Formül:$$Normal\left(\mu, \frac{\sigma^2}{n}\right)$$Parantezin ikinci kısmına her zaman Varyans yazılır. Varyans ise Standart Hata'nın ($SE$) karesidir.
4. Olasılık ve Bağımsızlık Testiİki durumun birbirinden bağımsız olup olmadığını anlamak için kullanılır.Bağımsızlık Kuralı:$$P(B|A) = P(B)$$(Eğer A'nın gerçekleştiğini bilmek B'nin olma olasılığını değiştirmiyorsa, bunlar bağımsızdır.)
5. Güven Aralığı FormülüEn basit ve en yaygın kullanılan formül şudur:$$\text{Güven Aralığı} = \bar{X} \pm (\text{Z-skoru} \times \text{Standart Hata})$$Burada üç parçamız var:$\bar{X}$ (Nokta Tahmini): Örneklemimizden bulduğumuz ortalama.Z-skoru (Kritik Değer): Ne kadar "güvende" hissetmek istediğinize bağlıdır.%90 Güven için $\rightarrow Z \approx 1.645$%95 Güven için $\rightarrow Z \approx 1.96$ (En yaygın olan)%99 Güven için $\rightarrow Z \approx 2.576$Standart Hata (SE): Az önce öğrendiğimiz $\sigma / \sqrt{n}$.






1. Neden T-Dağılımı (t-interval) Kullanmalıyız?İstatistikte bir güven aralığı oluştururken şu üç şarttan biri bile varsa T-dağılımı tercih edilir:Popülasyon Standart Sapması ($\sigma$) Bilinmiyorsa: Soruda açıkça "popülasyon $\sigma$ bilinmiyor" denmiş. Bu durumda elimizdeki tek veri örneklem standart sapması olan $s$ değeridir.Örneklem Büyüklüğü Küçükse ($n < 30$): Soruda $n = 18$ oturum örneklendiği belirtilmiş. 30'un altındaki sayılar "küçük örneklem" kabul edilir ve normal dağılım (Z) yerine T-dağılımı güvenli limandır.Veri Normal Dağılmıyorsa (Çarpıklık): Soruda "orta düzeyde çarpıklık" olduğu söylenmiş. Küçük örneklemlerde çarpıklık varsa Z-tablosu hatalı sonuçlar verebilir; T-dağılımı bu tür belirsizliklere karşı daha esnektir.

2. Serbestlik Derecesi (df) Nedir?T-dağılımı kullanırken her zaman Serbestlik Derecesi (Degrees of Freedom - df) hesaplanır.Formül: $df = n - 1



## Hipotez Testleri

1. Hipotezleri Kurmak (H0 vs Ha)Her test iki karşıt iddia ile başlar:Sıfır Hipotezi ($H_0$): "Değişim yok, fark yok, her şey statükoda." Mahkemedeki "suçsuzluk karinesi" gibidir.Alternatif Hipotez ($H_a$): "Bir fark var, yeni yöntem daha iyi/kötü." Bizim kanıtlamaya çalıştığımız iddiadır.

2. P-Değeri (P-value): Kanıtın GücüP-değeri, "Eğer $H_0$ doğruysa, elimizdeki bu veriyi (veya daha uç bir değeri) görme olasılığımız nedir?" sorusuna cevap verir.Düşük P-değeri ($p < 0.05$): "Bu sonuç şans eseri olamaz, demek ki $H_0$ yanlış!" deriz ve $H_0$'ı reddederiz.Yüksek P-değeri ($p \ge 0.05$): "Bu fark şans eseri oluşmuş olabilir, $H_0$'ı reddetmek için yeterli kanıtımız yok" deriz.

3. Karar Verme Hataları
Karar verirken iki tip hata yapabiliriz:

Tip I Hata (Pozitif Yanlış: Gerçekte fark yokken "Fark var!" demek.

Tip II Hata (Negatif Yanlış): Gerçekte bir fark varken onu göremeyip "Fark yok" demek.



Şimdiye kadar anakitle standart sapmasını ($\sigma$) bildiğimiz durumlar için Z-skoru üzerinden konuşmuştuk. Ancak gerçek hayatta (ve senin paylaştığın UX oturumu sorusunda olduğu gibi) genellikle $\sigma$ bilinmez ve örneklem büyüklüğü düşüktür. İşte tam burada William Sealy Gosset'in (Student lakabıyla) geliştirdiği T-dağılımı devreye girer.

T-Testi Nedir?
T-testi, bir veya iki grubun ortalamaları arasında istatistiksel olarak anlamlı bir fark olup olmadığını belirlemek için kullanılır.

T-Testi Türleri
Hangi testi seçeceğin, elindeki veri gruplarının yapısına bağlıdır:

Tek Örneklem (One-Sample) T-Testi: Bir grubun ortalamasını bilinen bir değerle kıyaslar.

Örnek: "Kurye rotasındaki ortalama süre gerçekten 30 dakika mı?"

Bağımsız İki Örneklem (Independent Two-Sample) T-Testi: İki farklı grubun ortalamalarını kıyaslar.

Örnek: "Mobil kullanıcıların harcaması ile masaüstü kullanıcıların harcaması farklı mı?"

Eşleşmiş (Paired) T-Testi: Aynı grubun iki farklı zamandaki durumunu kıyaslar.

Örnek: "Diyet öncesi ve diyet sonrası ağırlıklar arasında fark var mı?"

T-Testi FormülüMantık Z-skoru ile aynıdır, sadece paydada örneklem standart sapmasını ($s$) kullanırız:$$t = \frac{\bar{X} - \mu}{s / \sqrt{n}}$$Burada kritik olan, $n$ küçük olduğunda T-dağılımının uçlarının Z-dağılımına göre daha "şişman" olmasıdır; bu da bize küçük örneklemlerde daha güvenli bir hata payı sağlar.


T-İstatistiği ($t$): Gözlemlediğin farkın, hataya oranıdır.$$t = \frac{\bar{X} - \mu}{SE}$$(Burada $\bar{X} = \text{senin bulduğun ortalama}$, $\mu = \text{iddia edilen gerçek ortalama}$)

Serbestlik Derecesi ($df$): Tabloya bakarken kullanacağın "anahtar".$$df = n - 1$$

Serbestlik Derecesi ($df$) Neden $n-1$?Bunu bir "Seçim Hakkı" olarak düşün.Diyelim ki 3 arkadaşsın ($n=3$) ve toplamda 30 TL harcayacaksınız.arkadaş ne kadar harcayacağına karar verebilir (Örn: 10 TL).arkadaş da karar verebilir (Örn: 15 TL).Ama 3. arkadaşın seçim hakkı yoktur. Toplamın 30 olması için o mecburen 5 TL harcamak zorundadır.Yani grupta özgürce karar verebilen kişi sayısı $3 - 1 = 2$'dir. İşte bu yüzden $df = n - 1$. Senin sorunda da $12 - 1 = 11$ bu yüzden kullanılıyor.

İşin Mantığı: Neden T-Testi Yapıyoruz?Şöyle düşün: Bir arkadaşın sana "Benim mahallemdeki fırında ekmekler tam 50 gram" diyor ($H_0: \mu = 50$). Sen gidip rastgele 9 tane ekmek alıyorsun ve ortalamasını 52 gram buluyorsun ($\bar{X} = 52$).Şimdi kendi kendine şu sorgulamayı yapıyorsun:"Arkadaşım yalan mı söylüyor ($\mu \neq 50$), yoksa ben mi tesadüfen biraz ağır ekmeklere denk geldim?"İşte T-Testi, bu "tesadüf mü yoksa gerçek bir fark mı" sorusuna cevap verir.Adım Adım Neler Oldu?Farkı Buldun: Senin bulduğun (52) ile iddia edilen (50) arasında 2 birimlik bir fark var.Gürültüye (Hata Payına) Baktın: Aldığın ekmeklerin kendi içindeki tutarsızlığına ($s=6$) ve kaç tane aldığına ($n=9$) bakarak bir "hata payı" hesapladın. Biz buna Standart Hata ($SE$) diyoruz. Senin örneğinde bu 2 çıktı.Kıyasladın (T-Değeri): Bulduğun farkı (2), hata payına (2) böldün. Sonuç 1 çıktı.Yorum: $t=1$ demek, "Bulduğum fark, normalde olabilecek hata payıyla neredeyse aynı boyutta" demektir. Yani arkadaşının yalan söylediğini kanıtlayacak kadar büyük bir "fark" yakalayamadın. Eğer $t$ değeri 3 veya 4 gibi büyük bir sayı çıksaydı, "Bu kadar hata payına rağmen bu kadar büyük fark çıkması tesadüf olamaz!" derdik.


Kritik T-Değeri ($t_{kritik}$): Bu, "eşik" değeridir. Genellikle %95 güven seviyesi ($\alpha = 0.05$) kullanılır. $df = 8$ ve $\alpha = 0.05$ için tabloya baktığımızda bu değer yaklaşık 2.306'dır.Karar Kuralı:Eğer $|t_{hesaplanan}| > t_{kritik}$ ise $\rightarrow$ $H_0$ Reddedilir (Fark anlamlıdır).Eğer $|t_{hesaplanan}| \leq t_{kritik}$ ise $\rightarrow$ $H_0$ Reddedilemez (Fark şans eseridir).

### Bayesçi Çıkarım (Bayesian Inference) 
Şimdiye kadar işlediğimiz Frekansçı (Frequentist) yaklaşımdan mantık olarak biraz farklıdır.

Frekansçı yaklaşımda veriyi "tek gerçek" kabul edip hipotezleri test ediyorduk. Bayesçi dünyada ise işin içine "ön bilgilerimiz" (Priors) girer. Yani "Ben bu testi yapmadan önce de bir fikre sahiptim, şimdi gelen yeni veriyle bu fikrimi güncelliyorum" dersiniz.

Bayes Teoremi (Mantığı)Bayesçi çıkarımın kalbinde şu meşhur formül yatar:$$P(\theta | Data) = \frac{P(Data | \theta) \times P(\theta)}{P(Data)}$$Bu formülü "verici bilimci" diline tercüme edelim:Posterior ($P(\theta | Data)$): Veriyi gördükten sonraki güncel inancımız. (Neyi bilmek istiyoruz?)Likelihood ($P(Data | \theta)$): Eğer fikrimiz doğru olsaydı, bu veriyi görme olasılığımız ne olurdu?Prior ($P(\theta)$): Veriyi görmeden önceki inancımız. (Geçmiş tecrübelerimiz ne diyor?)Evidence ($P(Data)$): Verinin kendisinin toplam olasılığı.

Özellik,"Frekansçı (T-testi, Z-testi)",Bayesçi Çıkarım
Parametreler,Sabittir (Gerçek bir μ vardır).,Rassaldır (Bir olasılık dağılımıdır).
Ön Bilgi,Kullanılmaz.,Prior olarak dahil edilir.
Sonuç,P-değeri (Anlamlı mı değil mi?).,Olasılık dağılımı (Hangi değer ne kadar olası?).

Neden Bayesçi Çıkarım Kullanırız?
Özellikle verinin az olduğu durumlarda çok değerlidir. Örneğin, yeni bir ürün çıkardınız ve sadece 5 satış yaptınız. Frekansçı yöntemler bu kadar küçük veride "anlamlı" sonuç vermekte zorlanırken, Bayesçi yöntem geçmişteki benzer ürün satışlarını (Prior) kullanarak size makul bir tahmin sunabilir.

Bayesçi çıkarımda HPD (Highest Posterior Density) Interval, Frekansçı istatistikteki "Güven Aralığı"nın (Confidence Interval) Bayesçi karşılığıdır. Ancak çok daha sezgiseldir: "Parametrenin (örneğin paranın adilliğinin) %95 olasılıkla içinde bulunduğu en muhtemel aralık" demektir.

1. HPD Aralığı Nedir?
Bayesçi bir analizde sonuç tek bir sayı değil, bir dağılımdır (Posterior). HPD, bu dağılımın altındaki en yüksek yoğunluğa sahip bölgeyi seçer.

Mantığı: "Olasılık yoğunluğunun en fazla olduğu tepe noktasını merkez al ve sağa sola öyle bir yayıl ki, altındaki alan toplamın %95'i olsun."

2. Bernoulli Denemeleri (Bernoulli Trials)Bayesçi para atma örneğimizin temelinde Bernoulli Denemeleri yatar.Tanım: Sadece iki olası sonucu olan (Başarı/Hata, Tura/Yazı, Evet/Hayır) rastgele denemelerdir.Şartlar: 1. Her denemenin sonucu birbirinden bağımsızdır.2. Başarı olasılığı ($p$) her denemede aynı kalır.İlişki: Birden fazla Bernoulli denemesinin toplamı bize Binomial Dağılımı verir. Bayesçi çıkarımda Binomial veri ile Beta ön bilgisini (Prior) birleştirdiğimizde (Beta-Binomial Model), hesaplamalar çok kolaylaşır (sadece toplama yaparak güncelleriz).

Bayes Teoremi (Matematiksel Temel)Bayesçi çıkarımın kalbi bu formüldür. Belirsizliği olasılıklarla ifade etmemizi sağlar:$$P(\theta | D) = \frac{P(D | \theta) \times P(\theta)}{P(D)}$$Prior (Önsel İnanç - $P(\theta)$): Veriyi görmeden önce parametre hakkındaki bilgimiz veya tahminimizdir.Likelihood (Olabilirlik - $P(D | \theta)$): Verinin, belirli bir parametre değeri altında ne kadar olası olduğunu gösterir.Posterior (Sonul Olasılık - $P(\theta | D)$): Veriyi analiz ettikten sonra güncellenmiş inancımızdır.Evidence (Kanıt - $P(D)$): Verinin toplam olasılığıdır (normalleştirme sabiti).

Bernoulli Denemeleri ve Binomial DağılımBayesçi modellemede en sık kullanılan temel "veri üretme" sürecidir.Bernoulli Denemesi: Sadece iki sonucu olan (Başarı/Hata, Tura/Yazı) bağımsız olaylardır.Binomial Dağılım: Belirli sayıdaki ($n$) Bernoulli denemesinde elde edilen başarı sayısının dağılımıdır. Bayesçi güncellemede "likelihood" olarak sıkça karşımıza çıkar.

Eşlenik Önsel Dağılımlar (Conjugate Priors)
Matematiksel işlemleri kolaylaştırmak için kullanılan bir yöntemdir.

Eğer seçtiğiniz Prior ile veriden gelen Likelihood birbiriyle "eşlenik" ise, Posterior da aynı dağılım ailesinden çıkar.

Örnek: Bernoulli verisi için Beta dağılımı bir eşlenik önseldir. Bu sayede karmaşık integraller yerine sadece toplama yaparak güncel parametreleri bulabilirsiniz.

HPD (Highest Posterior Density) Aralığı
Bayesçi çıkarımda parametrenin nerede olduğunu söylemek için kullanılan güven aralığıdır.

Posterior dağılımı üzerindeki, olasılık yoğunluğunun en yüksek olduğu %95'lik (veya %90'lık) bölgeyi temsil eder.

Frekansçı istatistikteki "Confidence Interval"dan farkı, parametrenin gerçekten o aralıkta olma olasılığını doğrudan vermesidir.

Önsel İnancın Etkisi (Prior Influence)
Bayesçi çıkarımda sonucun (Posterior) nereye çekileceği, eldeki verinin gücü ile başlangıç inancının gücü arasındaki dengeye bağlıdır:

Güçlü Prior + Az Veri: Sonuç büyük oranda başlangıç inancına yakın kalır.

Zayıf Prior + Çok Veri: Veri baskın gelir ve başlangıç inancını "ezer".


1. Kumarbazın Yanılgısı (Gambler's Fallacy) vs. Bayesçi Mantık
Kumarbazın yanılgısı şudur: "Peş peşe 5 kez yazı geldi, o halde bir sonraki kesin tura gelmeli!"

Kumarbaz (Hatalı Mantık): "Tura gelme olasılığı arttı, çünkü denge kurulmalı." (Yanlış, çünkü her atış bağımsızdır).

Bayesçi (Mantıklı Yaklaşım): "Eğer peş peşe 5 kez yazı geldiyse, benim 'bu para adildir' şeklindeki Prior inancım sarsılmaya başlar. Belki de bu para hilelidir!"

Bayesçi ne yapar? Her yazı geldiğinde, "paranın hileli olma (yazı tarafı ağır basma)" olasılığını (Posterior) günceller. Bayesçi için 6. atışta yazı gelme ihtimali tura gelme ihtimalinden daha yüksektir, çünkü veri ona paranın bir tarafa meyilli olduğunu fısıldamaktadır.

Bayesçi çıkarım, dünyayı sabit bir yer olarak görmez; her yeni veri parçasıyla (ister bir kelime, ister bir para atışı olsun) resmi yeniden çizer.



