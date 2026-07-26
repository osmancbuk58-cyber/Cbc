# Hemogram · Cep — Tam Kan Sayımı

Yaşa göre **tam kan sayımını** tek ekranda değerlendiren pediatrik cep aracı: eritrosit, lökosit ve trombosit serisi birlikte girilir; altında türetilmiş indeksler ve **seriler arası patern** çıkar. Tek dosyalık statik web uygulaması; GitHub Pages'te çalışır, iPhone'da "Ana Ekrana Ekle" ile tam ekran açılır.

![Hemogram · Cep](assets/kapak.png)

## Tek ekran mantığı

Yaş bir kez girilir; üç serinin tüm değerlerini aynı ekranda yazarsın. Her satır yaşa göre işaretlenir (**Düşük / Normal / Yüksek**), sol kenar rengi durumu gösterir. Altta iki katman toplanır: **türetilmiş indeksler** ve **seriler arası patern**. Bu, ayrık sekmeler yerine tam sayımı bütün olarak okumanı sağlar.

## Seriler ve referanslar

- **Eritrosit** (Hb, Hct, RBC, MCV, MCH, MCHC, **RDW**, Retikülosit) — Dallman Tablo A1.8. Tablo ortalama + alt sınır verir; üst sınır ortalama+2SD ile **hesaplanmıştır** (satırda "~" ile gösterilir).
- **Lökosit** (total + Nötrofil, Lenfosit, Monosit, Eozinofil, Bazofil) — Dallman, Rudolph 1977:1178. **Mutlak / Yüzde** giriş modu. Monosit/eozinofil için Dallman aralık vermez; bunlar aşağıda mutlak sayı üzerinden değerlendirilir.
- **Trombosit** (Plt, MPV) — yaşdan bağımsız pediatrik referans (150-450 ×10⁹/L).

## Türetilmiş indeksler

- **Mutlak retikülosit** = retikülosit% × RBC.
- **Retikülosit üretim indeksi (RPI)** — payda **yaşa uygun ortalama Hct** (erişkin 45 değil); süt çocuğunda doğru okur.
- **Mentzer indeksi** — yalnız MCV yaşa göre düşükken yorumlanır (uyarı verir).
- **Bessman sınıflaması** — MCV (yaşa göre mikro/normo/makro) × RDW (homojen/heterojen) ızgarası; hastanın kutusu vurgulanır, her kutunun ayırıcı tanısı yazar.
- **ANC + nötropeni derecesi** (1 yaş üstü uyarısıyla).
- **Mutlak lenfosit + lenfopeni** — süt çocuğunda **ALC < 2500/µL → SCID/immün yetmezlik** uyarısı.
- **Mutlak eozinofil + derece** (hipereozinofili ≥ 1500).
- **Mutlak monosit + monositoz**.
- **Trombosit derecelendirme** — trombositopeni (hafif/orta/ağır/çok ağır) ve trombositoz (hafif→ekstrem); MPV ile yıkım/üretim ayrımı.

## Seriler arası patern (öğretici çerçeve)

Birden fazla seri girildiğinde otomatik işaretlenir:

- **Pansitopeni** (üç seri düşük) → kemik iliği yetmezliği/infiltrasyonu çerçevesi.
- **Bisitopeni** (iki seri düşük).
- **Anemi + trombositopeni** → mikroanjiyopati (HÜS/TTP/DİK) hatırlatıcısı: perifere bak (şistosit?), retikülosit/LDH/haptoglobin/koagülasyon.
- **Lökositoz + sitopeni** → lösemiyi dışla (perifer yayması, blast?).
- **İzole trombositoz** (çocukta ~%99 reaktif) ve **yüksek Hb/Hct** (yenidoğan polisitemi) notları.

Bu katman **tanı koymaz, tedavi ya da yatış eşiği vermez** — çerçeve ve hatırlatıcıdır. Klinik ve perifer yaymasıyla birlikte yorumla.


## Periferik yayma entegrasyonu

CBC ile yayma iki yönlü bağlıdır:

- **CBC → yaymada neye bak:** girdiğin değerlere göre "bak" ipucu çıkar (mikrositozda hedef hücre/bazofilik noktalanma, anemi+trombositopenide şistosit, makrositozda hipersegmentasyon, hemolizde sferosit/polikromazi/ısırık hücresi...).
- **Gördüğünü işaretle → ilişkili tanı:** 23 morfoloji bulgusu (eritrosit/lökosit/trombosit/diğer) çip olarak; seçince her birinin ayırıcı tanısı listelenir.
- **Yayma + CBC birleşimi:** ikisi örtüşünce patern katmanında güçlenmiş yorum çıkar — şistosit+anemi+trombositopeni → MAHA (HÜS/TTP/DİK, ADAMTS13); sferosit+anemi → HS vs AIHA (DAT/Coombs); hedef/bazofilik noktalanma+mikrositoz → talasemi lehine; hipersegmentasyon+makrositoz → megaloblastik; ısırık hücresi+anemi → G6PD/oksidatif; gözyaşı+nRBC → lökoeritroblastik; kümelenme+trombositopeni → psödotrombositopeni; blast/Auer → akut lösemi; Howell-Jolly → aspleni.

Yayma katmanı da **bulgu→ilişki referansı ve hatırlatıcıdır** — tanı koymaz, tedavi kararı vermez.

## Klinikte hatırlatmalar

- Eritrosit alt sınırı −2 SD: sağlıklı çocukların ~%2,5'i altında. 2. ayda fizyolojik nadir (Hb alt sınır 9,0).
- Nötrofil-lenfosit çaprazlaşması: nötrofil hâkimiyeti ~1. haftaya kadar, lenfosit ~5 yaşa dek.
- Trombositopenide önce psödotrombositopeniyi (kümelenme) perifer yaymasıyla dışla.
- Veriler eski (Dallman) ve US popülasyonu; kendi laboratuvarının aralıklarıyla birlikte kullan.

## Kurulum (GitHub Pages)

1. Public repo (ör. `hemogram-cep`) — daha önce oluşturduysan dosyaları bu sürümle değiştir.
2. Tüm dosyaları (`index.html`, `manifest.webmanifest`, `.nojekyll`, `assets/`) yükle.
3. Settings → Pages → Deploy from a branch → `main` / `root`.
4. `https://KULLANICIADIN.github.io/hemogram-cep/` açılır.

## Sorumluluk reddi

Klinik karar destek aracıdır, tıbbi tavsiye yerine geçmez. Referans aralıkları laboratuvara ve popülasyona göre değişir.

## Lisans

MIT — bkz. [LICENSE](LICENSE).
