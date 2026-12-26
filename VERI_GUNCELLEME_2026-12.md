# Veri güncellemesi — 26 Aralık 2026

Bu turda TCMB'den **yeni çekim yapılmadı**: çalışma ortamının ağı `evds3.tcmb.gov.tr` adresine kapalıydı. Ham veri 9 Kasım 2026 çekimidir (`VERI_GUNCELLEME_2026-11.md`). Yapılan, o verinin modele taşınması ve kırılan adımların onarılmasıdır.

## Taşınan

- `akis_model.py` artık son stok çeyreği için de matris yazar: `L_v2_2026-Q2`, `G_v2_2026-Q2`, `Lm_*_2026-Q2`. 2026-Q1 dosyaları durur; senaryolar onları taban alır.
- `sfc_islem_akis_matrisi.csv`, `matris_v2_zaman_serisi.csv`, `uyumsuzluk_U_enstruman.csv` 2026-Q2'ye uzadı. Varlık/yükümlülük oranı sekiz enstrümanda, stokta ve akımda 1,000.
- Adım 4 adres toplamı 19.361,9 → 20.266,1 milyar TL (2026-Q2). Adım 4, 4.5 ve maliyet metni buna göre yeniden yazıldı.

Net finansal pozisyon (trilyon TL):

| | H | F | B′ | K′ | D |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2026-Q1 (7 Ekim çekimi) | 21,395 | −30,108 | −0,481 | −6,440 | 15,635 |
| 2026-Q2 (9 Kasım çekimi) | 23,175 | −33,136 | −1,041 | −7,040 | 18,042 |

İki satır farklı çekimdir. Farkı çeyreklik değişim diye okumayın: TCMB Q1'i revize etti (firma net pozisyonu −30,108 → −30,767).

## Taşınmayan: değerleme paneli

Değerleme = S_t − S_(t−1) − işlem. Depodaki Q1 eski çekim, Q2 yeni çekim. Q1 revizyonu bu yüzden Q2 değerlemesine karışır:

| 2026-Q1 mevduat (milyar TL) | Depo | 9 Kasım | Fark |
| --- | ---: | ---: | ---: |
| Hane varlığı (ZP5) | 15.356,8 | 15.956,9 | +600,1 |
| D, EVDS etiketi ZP5 (panelde D yükümlülüğü) | 5.916,1 | 6.483,1 | +567,1 |

D mevduat yükümlülüğünde Q2 değerlemesi 690 milyar TL çıkıyordu; 567 milyarı revizyondu. Bu nedenle `temiz_stok_akis_paneli.csv` ve ona dayanan testler 2026-Q1'de bırakıldı (`DEGERLEME_SON`). Revize Q1 yeniden çekilince sınır ilerletilir.

## 2026-Q2 matrislerinin sınırı

TCMB kimden-kime tablosu (`veri_dis/fh_kimden_kime_uzun.csv`) 2026-Q1'de. Q2'de banka–TCMB kredi düzeltmesi yedek yoldan hesaplanır. Aynı yedek yol Q1'de 2,24 yerine 1,07 trilyon TL verir. B′ ve K′ içeren hücrelerdeki Q1→Q2 farkının bir kısmı bu yöntem farkıdır.

## Karar bekleyen: Adım 1 akış kilidi

Sektör mahsup oranı 2026-Q2'de 0,4112 çıkıyor. `test_bes_adim.py` ve `bes_adim.py` 2026-Q1 değeri 0,4210'u kilitli tutar; Q2 yazılınca beş adım koşusu durur. Kilit değiştirilmedi, `mahsup_sektor_evds.py` 2026-Q1'de tutuldu.

## Onarılan

9 Kasım güncellemesinde altı adım çevrimdışı çalışmıyordu:

- `kur_kanali`, `bilateral_D`, `kalibre_lambda`, `vadeli_kalicilik`, `akis_model`: bitiş tarihi değişmiş, anlık görüntü kaydedilmemişti. Tarih, kayıtlı görüntünün tarihine döndü. Kur, GSYH ve dış borç görüntüleri 2026-Q2'yi içerir.
- `adim4_adres_yonlendirme`: `adim4.csv` Q2'ye geçmiş, `MEVDUAT_ADRES_MILYAR` Q1'de kalmıştı.
- `para_arzi/test_enflasyon_etki.py`: sabit satır numarası bir satır kaymıştı.

## Bekleyen (EVDS erişimi ister)

Revize 2026-Q1 stok ve akımları, 2026-Q2 kimden-kime tablosu ve 9 Kasım sonrasında yayımlanan bütün aylık ve haftalık seriler.
