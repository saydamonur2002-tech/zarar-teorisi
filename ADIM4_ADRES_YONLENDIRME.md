# Faz 4 — Adım 4: adres stoklarını ihraç / prim / çıkış ile bağlama (band)

Çalıştır: `python3 adim4_adres_yonlendirme.py`. Çıktı: `adim4_adres_yonlendirme.csv`, `adim4_adres_yonlendirme_sonuc.json`.

`adim4.csv` senet satırı `modellenmedi` kalır; `senet_kilit.txt` dokunulmaz. Burada kilidin dışında, üç ölçülmüş adres stoku üzerinde band kurulur: hiçbir sayı o satıra taşınmaz.

## Adresler (ölçüm)

| nesne | hazne | milyar TL | dönem |
| --- | --- | --- | --- |
| hane vadeli mevduat (VF.2 ZP8) | H | 9,082.9 | 2026-Q2 |
| firma vadeli mevduat (VF.2 ZP8) | F | 4,753.1 | 2026-Q2 |
| gerçek kişi YP mevduat (HPB tablo 2) | H | 6,430.1 | 2026-Q2 |
| TOPLAM | | 20,266.1 | |

## Kural (varsayım)

- İhraç_t = θ · 20,266.1 · Δu3_t; u3 K3 penceresi 2029-Q1..2029-Q4. θ ∈ [0.1, 0.25, 0.5].
- Vade 8 çeyrek; vadede (1−χ) mevduata döner, χ yenilenir; χ ∈ [0.0, 0.5].
- Prim π ∈ [0.02, 0.05] yıllık, stok üzerinden. Endeks (hedef) bacağı hesaplanmadı: hedef patikası depoda yok.
- İhraççı K′ (varsayım). SFC: tutucu VF.2↓ VF.3↑ (NFP 0); B′ F.2↓ rezerv↓ (0); K′ F.3↑ TCMB hesabı↑ (0); prim K′→tutucu transfer (ΣNL 0).
- Kredi itişi: B′ mevduat kaybı × 0.08 (tek_sistem_kademe sabiti) yıllık kredi daralması.

## Senaryo özeti (milyar TL)

| θ | χ | π | toplam ihraç | toplam çıkış | tepe stok | son stok 2031-Q4 | prim 2030 | prim 2031 | prim/duran faiz κ=0,5 (2031) | kredi itki azalt (tepe, yıllık) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.1 | 0.0 | 0.02 | 2,026.8 | 2,026.8 | 2,026.6 | 0.0 | 40.4 | 25.3 | 0.01 | 162.1 |
| 0.1 | 0.0 | 0.05 | 2,026.8 | 2,026.8 | 2,026.6 | 0.0 | 101.2 | 63.3 | 0.025 | 162.1 |
| 0.1 | 0.5 | 0.02 | 2,026.8 | 1,013.2 | 2,026.6 | 1,013.3 | 40.4 | 32.9 | 0.013 | 162.1 |
| 0.1 | 0.5 | 0.05 | 2,026.8 | 1,013.2 | 2,026.6 | 1,013.3 | 101.2 | 82.3 | 0.033 | 162.1 |
| 0.25 | 0.0 | 0.02 | 5,066.4 | 5,066.4 | 5,066.5 | 0.0 | 101.2 | 63.3 | 0.025 | 405.3 |
| 0.25 | 0.0 | 0.05 | 5,066.4 | 5,066.4 | 5,066.5 | 0.0 | 253.2 | 158.3 | 0.063 | 405.3 |
| 0.25 | 0.5 | 0.02 | 5,066.4 | 2,533.2 | 5,066.5 | 2,533.3 | 101.2 | 82.3 | 0.033 | 405.3 |
| 0.25 | 0.5 | 0.05 | 5,066.4 | 2,533.2 | 5,066.5 | 2,533.3 | 253.2 | 205.8 | 0.081 | 405.3 |
| 0.5 | 0.0 | 0.02 | 10,133.2 | 10,133.2 | 10,133.0 | 0.0 | 202.8 | 126.7 | 0.05 | 810.6 |
| 0.5 | 0.0 | 0.05 | 10,133.2 | 10,133.2 | 10,133.0 | 0.0 | 506.8 | 316.7 | 0.125 | 810.6 |
| 0.5 | 0.5 | 0.02 | 10,133.2 | 5,066.4 | 10,133.0 | 5,066.5 | 202.8 | 164.7 | 0.065 | 810.6 |
| 0.5 | 0.5 | 0.05 | 10,133.2 | 5,066.4 | 10,133.0 | 5,066.5 | 506.8 | 411.7 | 0.163 | 810.6 |

## Ne denmez

- 'Senet modellendi' denmez; `adim4.csv` satırı `modellenmedi`, kilit duruyor. Burası band: θ, χ, π, vade, ihraççı varsayım.
- HEKİS senedi (TÜFE endeksli, reel kupon 0) ile eşitlenmez; endeks bacağı burada hesaplanmadı.
- Prim / duran faiz oranı karşılaştırmadır; Faz 3 κ varsayımına bağlıdır, iki sayı toplanmaz.
