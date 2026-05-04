# Acele Kamulaştırma Riski — Claude Skill

> Türkiye'de gayrimenkul yatırımı yapmadan önce, lokasyon bazlı acele kamulaştırma riskini Resmi Gazete arşivi ve ilgili bakanlık kaynaklarından **canlı** tarayan bir Claude skill'i.

[Tapu.com](https://www.tapu.com) tarafından, teknoloji ve düşünce liderliği çalışmasının açık kaynaklı bir uzantısı olarak yayınlanmıştır.

---

## TL;DR

Bir gayrimenkul yatırımı yapmayı düşünüyorsunuz. Lokasyonu biliyorsunuz. Acele kamulaştırma riski olup olmadığını öğrenmek istiyorsunuz. Bu skill'i Claude'a yüklediğinizde, il/ilçe/mahalle bilgisini verirsiniz; Claude 1-2 dakika içinde Resmi Gazete, MAPEG, EPDK, TEİAŞ, BOTAŞ, KGM, TCDD, AFAD ve Çevre Şehircilik Bakanlığı kaynaklarını canlı tarar ve beş risk kategorisinde derlenmiş, Tapu.com markalı bir HTML rapor sunar.

Skill **karar vermez**. Resmi kaynaklarda bulduğu somut göstergeleri haritalandırır ve hangi kurumlara hangi sorguların yapılması gerektiğini söyler.

---

## Bu skill ne işe yarar?

Türkiye'de gayrimenkul yatırımının en az tartışılan ama en yıkıcı risklerinden biri **acele kamulaştırma**dır. 2942 sayılı Kamulaştırma Kanunu'nun 27. maddesi kapsamında devlet, kamu yararına yönelik projelerde mülke birkaç ay içinde el koyabilir. Bedel sonradan belirlenir; çoğu zaman piyasa değerinin altında kalır.

Yatırımcının ön inceleme aşamasında bilmesi gerekenler:

- Bölgede aktif **maden ruhsatı** veya işletme ruhsatı var mı? (MAPEG)
- **Enerji iletim koridorları** (TEİAŞ yüksek gerilim hatları, BOTAŞ doğalgaz/petrol boru hatları) parselin yakınından geçiyor mu?
- Bölgede **yenilenebilir enerji lisansı** (RES, GES, JES) çıkarılmış mı? (EPDK)
- Lokasyon **126 Sayılı Cumhurbaşkanlığı Kararnamesi** kapsamındaki deprem dönüşüm bölgelerinde mi?
- Planlanmış veya inşa halinde **altyapı koridorları** (KGM otoyol/yol, TCDD demiryolu/YHT) parselin etki alanında mı?

Bu skill, bu beş kategoride lokasyon bazlı risk göstergelerini canlı kaynaklardan derler.

---

## Kimler için?

- **Bireysel gayrimenkul yatırımcıları** — özellikle arsa, tarla ve gelişen bölge yatırımı yapanlar
- **Gayrimenkul yatırım danışmanları** ve **broker'lar** — ön ekspertiz öncesi risk filtresi olarak
- **Hukuk büroları** — gayrimenkul due diligence süreçlerinde başlangıç taraması olarak
- **Kurumsal yatırım birimleri** — yatırım komitesi öncesi ön risk değerlendirmesi olarak

Skill yatırım tavsiyesi vermez, **avukat veya ekspertizin yerini almaz**. Karar süreçlerinin başlangıç noktasıdır.

---

## Skill ne çıktı verir?

Her sorgu sonunda Tapu.com markalı, antetli bir **HTML rapor** üretilir. Rapor şunları içerir:

- **Yönetici özeti** — beş kategoride risk seviyesi (yeşil / sarı / kırmızı)
- **Kategori bazlı bulgular** — her risk kategorisi için somut kaynak referansları, tarih, ilgili Resmi Gazete sayıları
- **Kurum yönlendirmesi** — hangi kuruma, hangi soruyla, hangi belgeyle başvurulması gerektiği
- **Kapsam dışı ifadesi** — bu skill'in araştırmadığı konular (parsel-spesifik tapu kayıtları, imar planı detayları vb.)
- **Yasal uyarı** — yatırım tavsiyesi değildir

Tipik çalışma süresi: **1-2 dakika**. Bu süre, skill'in 8-12 ayrı canlı sorgu yapmasından kaynaklanır.

---

## Kurulum

Bu skill'i kullanmak için **Claude'a yüklü kullanıcı skill'leriniz** arasına eklemeniz yeterlidir.

### Claude Desktop / Claude Code

1. Bu repo'dan `SKILL.md` dosyasını indirin
2. Yerel kullanıcı skill klasörünüze yerleştirin:
   ```
   ~/.claude/skills/acele-kamulastirma-riski/SKILL.md
   ```
3. Claude'u yeniden başlatın
4. Skill, ilgili tetikleyici ifadeler kullanıldığında otomatik olarak devreye girer

### Claude.ai (web)

Claude.ai'de skill yükleme akışı için Anthropic'in güncel dokümantasyonuna bakın: [docs.claude.com](https://docs.claude.com)

> **Not:** Claude'un skill mekanizması güncellenebilir. En güncel kurulum talimatları için Anthropic dokümantasyonu esastır.

---

## Nasıl kullanılır?

Skill kurulduktan sonra Claude'a şu tarz bir ifadeyle hitap edin:

```
Muğla Bodrum Yalıkavak için acele kamulaştırma risk taraması yapar mısın?
```

Veya:

```
Bu lokasyonda kamulaştırma riski var mı: İzmir Çeşme Alaçatı?
```

Skill devreye girer, eksik bilgileri tamamlatır, beklenti yönetimi mesajını verir ve tarama sürecini başlatır.

### Tetikleme ifadeleri

Skill **selektif** çalışır — sadece bir lokasyon ismi geçtiği için otomatik tetiklenmez. Net olarak risk taraması talep edilmesi gerekir:

- "Acele kamulaştırma riski"
- "Kamulaştırma kontrolü"
- "Bu bölgede kamulaştırma var mı"
- "Yatırım öncesi risk taraması"
- "Bu parselde idari risk var mı"

### Tetiklenmediği durumlar

- Sadece bir lokasyon ismi geçmesi ("Çeşme'de bir arsa görüyorum")
- Genel gayrimenkul sohbeti (fiyat, getiri, kira)
- Tapu, imar veya mimari süreç soruları

---

## Skill ne yapmaz?

Şeffaf olmak şart. Bu skill:

- **Parsel-spesifik kontrol yapmaz** — ada/parsel sorgusu için TKGM sistemleri esastır
- **İmar planı analizi yapmaz** — ilgili belediye İmar Müdürlüğü esastır
- **Tapu kaydı sorgulamaz** — TKGM'nin "Web-Tapu" sistemi esastır
- **Yatırım kararı vermez** — sadece risk göstergelerini haritalandırır
- **Hukuki görüş bildirmez** — gayrimenkul avukatı esastır

---

## Yasal uyarı

Bu skill ve ürettiği raporlar **yatırım tavsiyesi değildir**. Sunulan bilgiler kamuya açık kaynaklardan derlenmiş ön inceleme materyalidir; profesyonel hukuki, mali veya teknik danışmanlığın yerini almaz. Yatırım kararlarınız öncesinde gayrimenkul avukatı, ekspertiz firması ve yetkili kurumlarla görüşmeniz esastır.

Kaynak verilerin doğruluğu kaynak kurumların sorumluluğundadır. Skill, kaynak kurumlardan dönen bilgilerin tarihsel veya operasyonel doğruluğunu garanti etmez.

---

## Tapu.com hakkında

[Tapu.com](https://www.tapu.com), Türkiye'nin işlem-merkezli gayrimenkul pazaryeridir — ilan listeleme yerine **alım-satım sürecinin tamamını** dijitalleştiren bir platformdur (Real Estate 2.0). Bu skill, Tapu.com'un yatırımcı eğitim içeriklerinin ve AI dönüşüm vizyonunun bir uzantısıdır.

Tapu.com'un yatırımcılara yönelik düşünce liderliği içeriklerini takip etmek için: [www.tapu.com](https://www.tapu.com)

---

## Geri bildirim ve katkı

Skill'i kullandıktan sonra geri bildirim vermek, hata bildirmek veya iyileştirme önermek için bu repo'da **issue açabilirsiniz**.

Skill'in yeni versiyonlarından, Tapu.com'un AI dönüşümünden ve gayrimenkul yatırımına yönelik diğer Claude skill'lerinden haberdar olmak için Tapu.com'u LinkedIn'de takip edebilirsiniz:

**Tapu.com** — Türkiye'nin işlem-merkezli gayrimenkul pazaryeri
[LinkedIn şirket sayfası](https://www.linkedin.com/company/tapucom/)

---

## Lisans

Bu skill MIT lisansı altında yayınlanmıştır. Detaylar için [LICENSE](./LICENSE) dosyasına bakın.

Lisans kullanım izni verir; ancak Tapu.com markası ve raporlardaki marka unsurları Tapu.com'a aittir. Skill'i türetmek veya değiştirmek serbesttir; Tapu.com markası ile yeni türevler yayınlamak için izin gereklidir.

---

## Sürüm

**v1.0** — Mayıs 2026

İlk açık kaynak yayını. Beş risk kategorisi (maden ruhsatı, enerji koridoru, yenilenebilir lisans, 126 Sayılı CBK deprem bölgesi, altyapı koridoru) için canlı tarama desteği ile.
