# GHL Mailleri — Kurma Sırası

Bu klasördeki dosyalar GHL workflow'una **numara sırasıyla** eklenecek şekilde
düzenlenmiştir. `01_...` ilk mail, `02_...` ikinci mail, vb.

- Dosya adı formatı: `SIRA_GUN_ad.html` (ör. `06_gun4_a_case_bugce.html`)
- Tüm detaylar (tag mantığı, token→merge field, workflow adımları): `../gunluk_oto_seminer_GHL.md`
- Tek dosya önizleme: `../aiscale_mail_sistemi.html`

Şablonlardaki token'lar: `{{isim}}` → `{{contact.first_name}}`,
`{{zoom_link}}` → kişisel Zoom custom field, `{{img_topluluk}}` → GHL'de görsel,
`{{unsubscribe_link}}` → GHL native. (Görüşme ve video linkleri gömülü/hazır.)

---

## Flow_A_Seminere_Getir/ — kayıt olup katılmayanlar (16 mail)

CTA: kişisel Zoom linki → "bu akşam 19:00". Çıkış: `attended` / `purchased` / unsubscribe.

| Sıra | Gün | Dosya | Konu |
|------|-----|-------|------|
| 01 | gun0 | `01_gun0_oto_welcome.html` | Kaydın Onaylandı — Videoyu İzle ve Akşam 19:00'de Gel |
| 02 | gun0-1800 | `02_gun0-1800_oto_1hour.html` | Başlamamıza 1 Saat Kaldı — Akşam 19:00 |
| 03 | gun0-1850 | `03_gun0-1850_oto_10min.html` | 10 Dakika Sonra Başlıyoruz — Hemen Katıl |
| 04 | gun1 | `04_gun1_oto_fu1.html` | Dün Seni Göremedim — Bu Akşam 19:00'de Tekrar Buradayım |
| 05 | gun2 | `05_gun2_oto_fu2.html` | Hâlâ Yerin Duruyor — Bu Akşam 19:00 |
| 06 | gun4 | `06_gun4_a_case_bugce.html` | Buğçe fitness uygulamasını 200.000$'a nasıl ölçekledi? |
| 07 | gun6 | `07_gun6_a_kazananlar.html` | Gerçek öğrenciler, gerçek sonuçlar |
| 08 | gun8 | `08_gun8_a_merak.html` | Yapay zeka işleri ele geçiriyor — ama asıl soru bu değil |
| 09 | gun10 | `09_gun10_a_case_saadet.html` | Saadet'in başına gelenleri dinlemelisin |
| 10 | gun12 | `10_gun12_a_topluluk.html` | Bu fotoğraftaki insanların ortak noktası ne? |
| 11 | gun14 | `11_gun14_a_itiraz.html` | "Teknik bilgim yok" diyorsan bunu oku |
| 12 | gun16 | `12_gun16_a_case_ahmet.html` | Ahmet 3 ay önce senin olduğun yerdeydi |
| 13 | gun18 | `13_gun18_a_ters.html` | Belki de bu sana göre değil |
| 14 | gun21 | `14_gun21_a_otorite.html` | Rakamlar yalan söylemez |
| 15 | gun24 | `15_gun24_a_hikaye.html` | Sana hiç anlatmadığım bir şey var |
| 16 | gun27 | `16_gun27_a_soncagri.html` | Bu diziyi kapatıyorum (son mailim) |

---

## Flow_B_Satisa_Cevir/ — katılıp satın almayanlar (13 mail)

Trigger: `attended` tag'i. CTA: `aiscale.app/firsat` (ekiple görüşme). Çıkış: `purchased` / unsubscribe.

| Sıra | Gün | Dosya | Konu |
|------|-----|-------|------|
| 01 | gun0 | `01_gun0_b_tesekkur.html` | Katıldığın için teşekkürler — sıradaki adımın burada |
| 02 | gun2 | `02_gun2_b_case_bugce.html` | Buğçe görüşmeden 6 ay sonra: 200.000$ |
| 03 | gun4 | `03_gun4_b_kazananlar.html` | Hepsi aynı adımla başladı |
| 04 | gun6 | `04_gun6_b_case_saadet.html` | Saadet de seminerden sonra kararsızdı… |
| 05 | gun8 | `05_gun8_b_garanti.html` | "Ya param boşa giderse?" — açık konuşalım |
| 06 | gun10 | `06_gun10_b_topluluk.html` | Yalnız başlamak zorunda değilsin |
| 07 | gun12 | `07_gun12_b_case_ahmet.html` | Ahmet'in ilk sorusu seninkiyle aynıydı |
| 08 | gun14 | `08_gun14_b_sss.html` | Aklındaki 3 soruya cevap vereyim |
| 09 | gun16 | `09_gun16_b_analoji.html` | Ev almakla iş kurmak arasındaki fark |
| 10 | gun18 | `10_gun18_b_aciliyet.html` | Görüşme takvimimiz doluyor |
| 11 | gun21 | `11_gun21_b_ters.html` | Dürüst olacağım: bu herkese göre değil |
| 12 | gun24 | `12_gun24_b_mektup.html` | Sana yazdığım kişisel bir mektup |
| 13 | gun27 | `13_gun27_b_soncagri.html` | Son davetim |
