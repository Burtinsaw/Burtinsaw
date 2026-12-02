# Oturum devri — 3 Aralık 2026 (claude.ai oturumu → lenburti Claude Code)

Bu dosya, claude.ai'da yapılan bir oturumun Claude Code'a devridir. Klasörü projenin köküne koy ve Claude Code'a şunu yaz:
"HANDOFF.md'yi oku, sonra kaldığımız yerden devam edelim."

Kullanıcı: Arif. Türkçe yazışır.

> Not: `roman/` ve `konsil/` dosyaları bu bulut oturumunda yoktu; claude.ai paketinden ayrıca kopyalanmalı. Docs bağlantıları aşağıda.

---

## 1. Konu: Kanal döngüsü araştırması (YouTube / Instagram)

**İstek:** Bir Instagram gönderisindeki gibi bir kanal döngüsü kurmak; short drama ya da çizgi film formatı.
**Gönderi:** https://www.instagram.com/p/DgSbcrbkV_D/ (razvanpb, 28 Kasım 2026). Carousel: "Claude ile 4 ayda aylık 10.000 $'lık yüzsüz YouTube kanalı", 10 prompt. Asıl amacı "TOOLS yaz" diyerek takipçi ve iletişim bilgisi toplamak; gelir rakamları doğrulanmadı, kanal adı ya da nişi gösterilmiyor.

**Gönderideki 10 prompt (özet):**
1. Niche Score: nişi 5 ölçüte göre 1–10 puanlar (RPM ve sponsor tavanı, arama hacmi, rekabet, ömür, tek kişiyle üretim zorluğu); toplam 50 üzerinden verilir.
2. Competitor DNA: lider kanalın formülünü çözer (format, başlık kalıbı, thumbnail stratejisi) ve bir içerik boşluğu bulur.
3. Title Generator: 10 başlık üretir (merak boşluğu, sayı, yüksek risk, hikâye, kontrast); en güçlüsünü seçer.
4. Hook Script Builder: ilk 60 saniye (0–5 sn şok edici bilgi, 5–20 sn tırmanış, 20–40 sn vaat, 40–60 sn ikinci kanca).
5. Script Ghostwriter: 4 aşamalı metin (kanca, kurulum 1–3. dk, çekirdek 3–9. dk, sonuç).
6. Thumbnail Brief: arka plan, ön plan, en fazla 4 kelimelik yazı, tek duygu, 2–3 hex renk, CTR riski, 2 A/B varyantı.
7. 30 Day Upload Planner: ilk 4 video temel atar; sonra SEO videoları ile viral denemeler dönüşümlü gelir.
8. Channel Identity: konumlanma, 3 ton sıfatı, hedef izleyici, 50+ bölümlük tekrar eden seri.
9. SEO Keyword Miner: 5 ana kelime, 10 uzun kuyruk, 5 soru kelimesi, 3 yükselen alt konu.
10. YouTube Partner Map: 0–1K, 1K–10K, 10K–100K abone aşamaları.

**Araştırma bulguları:**
- YouTube Temmuz 2026'da "inauthentic content" politikasını üç kategoriye ayırdı: (1) genel, tekrarlayan ya da şablon tabanlı içerik, (2) itici ya da rahatsız edici içerik (örnek: birbiriyle ilgisiz yapay zekâ kliplerinin hikâyesiz birleştirilmesi), (3) hassas konularda uzman gibi konuşan yapay zekâ karakterleri. Ocak 2026'da toplam 35M abonesi olan 16 kanal kapatıldı. Seri üretim yaklaşımı risk taşıyor.
- Aynı karakterlerle ilerleyen seriler, her bölümün ayrı bir hikâyesi olduğu sürece izinli. Yasak olan, karakterlerin hep aynı durumda aynı sonuca varması.
- Micro-drama: dikey, bölüm başına 60–120 sn, sezonlar 60–100 bölüm, her bölüm tek bir dramatik an ve sonunda bir kanca. Asıl zorluk karakter tutarlılığı.
- Animasyon hattı: tek sayfalık seri kitabı (premise, 3–5 karakter, 2–3 mekân, tek stil, bölüm formülü, 10 logline) → karakter kartları (birden çok açı) → referans olarak kaydetme (Kling Element Library, Google Flow, Runway Gen-4 References) → bölüm senaryosu → üretim → her karaktere sabit bir ses (ElevenLabs) → CapCut/DaVinci. Modeller: en ucuz giriş Google Flow; uzun sahne ve kalabalık kadro için Kling ve Seedance; Veo 3.1 doğrudan 9:16 üretiyor.
- **Öneri:** "Kartalın Taş Mührü" dünyasından (Kafkas tarihi ve efsaneleri, Şamil, Derbent) Türkçe bir animasyon ya da short drama serisi. Özgün, Türkçede rakibi az, romanın tanıtımına da yarar.
- **Açık:** Arif'e "drama mı, çizgi film mi?" diye soruldu, cevap gelmedi. Sonraki adım: 10 prompt'u Türkçeye uyarlamak ve ilk sezonun seri kitabını yazmak.

---

## 2. Konu: "Kartalın Taş Mührü" konsil incelemesi

**İstek (Arif'in sözleriyle):** Mevcut içerik ve gidişat "yavan" geliyor. Daha dolgun, daha sürükleyici, okur mantığına oturan, daha gizemli, Dan Brown ve Ahmet Ümit serisi gibi daha çarpıcı bir anlatım ve mantığı daha derin bir kurgu için konsil incelemesi istedi. Önce görüş alınacak, sonra ilerlenecek.
**Not:** Arif bunu lenburti'deki (Tailscale) açık Claude Code oturumunda yapmak istemişti; claude.ai oturumu o makineye erişemedi. Konsil claude.ai'da 4 bağımsız alt ajanla yapıldı.

**Kaynak dokümanlar (Claude Docs):**
- Roman metni: https://claude.ai/artifact/8Dp1YYmcWTgagieFX1raPr (sekmeler: Sürüm 1, Sürüm 2 (Polat notlarıyla), Ara Bölümler)
- Roman Dosyası v3: https://claude.ai/artifact/CHbCjhpwzWzGHwpaPQPmNQ (sekmeler: Kurgu Mimarisi, Gizem Planı, Sır: Kuru Baş, Karakterler, Aslankaya, Teknoloji, Mitoloji ve Kaynaklar, Yazarlar ve Uygulama, **Kanon v4 = bağlayıcı**)
- **Konsil Raporu:** https://claude.ai/artifact/RqzBAv3csgR7fV3oDiWWM7

**Pakette olması gerekenler (claude.ai'dan ayrıca kopyalanacak):**
- `roman/metin_surum2_tam.txt`: Sürüm 2'nin düz metni (Bölüm 1–10, ara bölümler, AVCI bölümleri; 31.353 kelime). Kaynağı Docs; düz metne çevrilirken biçim kayboldu.
- `roman/kanon_v4.txt`: Kanon v4'ün düz metni (tablolar ` | ` ile ayrılmış).
- `konsil/BRIEF.md`: Konsil üyelerine verilen brif.
- `konsil/1_gerilim_mimari.md`: Dan Brown merceği.
- `konsil/2_ahmet_umit_gozu.md`: Ahmet Ümit merceği.
- `konsil/3_kurgu_mantigi.md`: tutarlılık, prosedür ve 13 maddelik metin–kanon çelişki listesi.
- `konsil/4_okur_editor.md`: okur nabzı tablosu, raf konumu, arka kapak taslağı.

**Ortak hüküm:** Yavanlık düzyazıdan değil, gerilimin yapısından geliyor. Okur hikâyeyi zekâsıyla takip ediyor ama endişe duymuyor.
- Korkulacak, yüzü olan bir karşı güç yok. Abramov ilk 10 bölümde hiç geçmiyor, en görünür katil (Avcı/Zelimhan) sevimli, Konrad 3. bölümden sonra kayboluyor.
- İşleyen bir saat yok.
- 15'ten fazla bulgu Timur'a telefonla ya da zarfla geliyor.
- Merkezi soru ("katil mührü neden Timur'a, neden dolaylı verdi?") cevapsız.
- Herkes aynı vecizeli ağızla konuşuyor. "bir şey demedi/söylemedi" 31 kez, "Bir an durdu" 22 kez geçiyor. "Bizans", "Tatavla" ve "1955" hiç geçmiyor (grep ile doğrulandı).

**Öncelikli değişiklikler:**
1. Karşı güce yüz ver. "Memur" katil (boyalı ayakkabı) en geç 3. bölümde Timur'la nefes mesafesine girsin. Abramov 6–8. bölümler arasında görünsün (para izi ya da İrina). Konrad sahnede kalsın ve bir son tarih koysun.
2. Saati kur. Dağ Barı geçitleri ilk karla kapanacak; bu 3–4. bölümde konsun. Bölüm başlarına gün etiketi gelsin.
3. Merkezi soru için "Kapı iki elle açılır" kuralı: mührü taşıyan soy (Andissav) ile harfi okuyan soy (Demirkapılı) aynı gece buluşur. Balat bekçilerin eski devir noktasıdır. Dmitriy satışı bu protokolün içinden kurar.
4. Rıza dosyası. Tetik: Dmitriy bekçi listesini de satmıştır, liste FSB'den Abramov'a, oradan Rıza'ya geçer. Çatışma: Rıza, Abramov'un yaşamasını istediği kişileri öldürür; finaldeki ihanet buradan çıkar. El: "memur". 1958 jandarma tohumu 9/III'e (Zaira) girsin.
5. Timur kendisi bulsun. Papa Yorgo'nun cesedini kendi gözüyle görsün. 8. bölümde silahsız Timur'a bir kovalamaca yazılsın; silah aynı gece geri gelmesin.
6. Bilgiyi bir kez ver. "Sarir, 842"den mızrak ritüeli çıksın (6/II'nin sürprizini harcıyor). 1/IV, 2/I, 4/III ve 9/II'deki bilgi yığınları üçte birine insin.
7. Sesleri ayır. Vecize yalnızca Cemil, Sarkis ve Hamzat'ta kalsın; Yavuz Erten argolu konuşsun. Her perdede Timur bir kez kırılsın: Nermin'le 2011 itirafı, Hamzat'ın ocağında Esma'ya yanlış cümlenin itirafı (6/II'den buraya taşınır).

**Korunacaklar:** Balat açılışı (yalnızca kısaltılsın), paça dikişi (5/I), Sarkis'in mektubu ve 9.7.1958 saatleri (7/I–II), Madam'ın duvarı (10/IV), Hamzat'a Avarca sorulan soru (9/II), Zaira (9/III), AVCI 3.

**Okur nabzı düşüşleri (2/5):** 1/IV, 2/IV, 4/III, 6/II. **Zirveler (5/5):** 1/I, 4/V, 5/IV, 7/I, 7/II, 9/III, 10/IV.

**Metin–kanon çelişkilerinden öne çıkanlar** (tamamı `konsil/3_kurgu_mantigi.md` §5'te):
- AVCI 2 ve AVCI 3 kanonla çelişiyor (Zelimhan bilerek mi verdi; Kemal'i kim öldürdü).
- 8/IV'te silah iadesi kanonla çelişiyor.
- Kanonun kendi içinde: Hamzat "akraba değil" ama "kardeşi Murad"; Alman ordusu 1942'de Dağıstan'a ulaşmadı (Kuzey Osetya ya da Kabarda olmalı); "Taşdelen" soyadı 1934'ten önceki kayıtlarda geçemez.
- Tarih hataları: 2/III'te akademi yılı, 10/II'de "cuma".

**Arif'in kararını bekleyen sorular:**
1. "Kapı iki elle açılır" kuralı kanona girsin mi?
2. "Memur" kim olsun: Rıza'nın tavla arkadaşı emekli bir polis mi, Abramov'un adamı mı?
3. Romanın adı: mühürde boğa var, kartal yok ("kartal" metinde yalnızca Kubaçi kemerinde ve Kunstkamera kartında süs olarak geçiyor). Kartal mühre ya da bir tamgaya mı girsin, yoksa ad mı değişsin?
4. Sıra: önce kanona 4 satır, sonra 1–5. bölümler (saat ve tehdit), "Sarir" kısaltması, sonra 6–10. bölümler (ses ve ipucu ayarı). Onaylanacak.

**Sonraki adım:** 1. ve 2. sorular cevaplanınca Kanon v4'e eklenecek satırlar yazılacak. Docs'a yazmak Claude Docs bağlantısını gerektirir; Code'da yoksa değişiklikler önce bu klasörde `kanon_v5_ek.md` olarak hazırlanabilir.

**Romanın sabit kararları (değişmez):** Timur hain değil. Esma hiç evlenmedi. Konrad Esma'nın kocası değil, doktora danışmanı. Avarca yalnızca kısa parçalar olarak, Türkçesi parantez içinde geçer. Okuyup eleştiren arkadaş: Polat Doğan.
