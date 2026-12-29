# Bursa Belediyesi Şikâyet Hattı — İçerik Deposu

- **Ana Birleştirme Deposu:** [Cinofi/bursa-sikayet-hatti](https://github.com/Cinofi/bursa-sikayet-hatti)
- **Canlı Uygulama:** [https://bursasikayet.xdeapp.com](https://bursasikayet.xdeapp.com)
- **Rol:** İçerik & Veri — Arda Kaçmaz (`222503074`)
- **Kapsam:** Ana depodaki tasarım ve model ile çakışmadan birleştirilmek üzere hazırlanan sentetik veri seti, Bag-of-Words sözlüğü ve arayüz metinleri.

## Dosyalar

- `data/sikayetler.json` — 115 adet kurgusal, KVKK uyumlu şikâyet örneği (`su`: 19, `yol`: 20, `temizlik`: 19, `ulasim`: 19, `park`: 19, `insana_birak`: 19; zorluk türleri: `normal`, `kisa`, `yazim_hatali`, `belirsiz`)
- `data/sozluk.json` — 5 birim için 25'er adet günlük kullanım kök/anahtar kelime ve yazım varyasyonu (`su`, `yol`, `temizlik`, `ulasim`, `park`)
- `docs/metinler.md` — Sayfa başlığı/açıklaması, 6 birim Türkçe ismi, "İnsana Yönlendirildi" uyarısı, 6 sunum örneği ve KVKK uyarısı

## KVKK ve Veri İlkesi

Veri setindeki tüm şikâyetler eğitim ve test amaçlı olarak kurgulanmıştır; gerçek vatandaşlara ait ad-soyad, T.C. kimlik numarası, telefon numarası veya açık ev adresi içermez.
