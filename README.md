# taksi-panel-data

Yiğitcan'ın taksi paneli (https://taksi.yigitcan.uk/) için **günlük ve haftalık bülten verisi**.
Panel bu dosyayı çalışma anında okur; güncelleme için site deploy'u **gerekmez**.

- `dailies.json` → `{ "schema": 1, "updatedAt": "...", "dailies": { "YYYY-MM-DD": { … gün … } } }`
  Gün şeması panelin `dailies.js` dosyasındaki `window.DAILIES` ile birebir aynı.
- `bulletins.json` → `{ "schema": 1, "updatedAt": "...", "bulletins": { "YYYY-MM-DD" (haftanın Pazartesi'si): { … hafta … } } }`
  Hafta şeması panelin `bulletins.js` dosyasındaki `window.BULLETINS` ile birebir aynı. Uzakta olan hafta, gömülü kopyadaki aynı haftanın yerine geçer.
- Panel sırası: uzak `dailies.json`/`bulletins.json` → (başarısızsa) localStorage önbelleği → (o da yoksa) panelin içindeki `dailies.js`.

Okuma adresi (CORS `*`, önbellek 5 dk):
`https://raw.githubusercontent.com/Neeidy/taksi-panel-data/main/dailies.json`

Yayınlama: panel kaynağındaki `/workspace/plan-tools/publish-daily.py` (doğrular, birleştirir, commit + push).
İçerik herkese açık etkinlik/hava bilgisidir; token, PIN, Kayıt verisi ya da kişisel veri konmaz.
