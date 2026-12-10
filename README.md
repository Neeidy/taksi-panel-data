# taksi-panel-data

Yiğitcan'ın taksi paneli (https://yigit-taksi-plan.netlify.app/#gunluk-bulten) için **günlük bülten verisi**.
Panel bu dosyayı çalışma anında okur; günlük güncelleme için Netlify deploy'u **gerekmez**.

- `dailies.json` → `{ "schema": 1, "updatedAt": "...", "dailies": { "YYYY-MM-DD": { … gün … } } }`
  Gün şeması panelin `dailies.js` dosyasındaki `window.DAILIES` ile birebir aynı.
- Panel sırası: uzak `dailies.json` → (başarısızsa) localStorage önbelleği → (o da yoksa) panelin içindeki `dailies.js`.

Okuma adresi (CORS `*`, önbellek 5 dk):
`https://raw.githubusercontent.com/Neeidy/taksi-panel-data/main/dailies.json`

Yayınlama: panel kaynağındaki `/workspace/plan-tools/publish-daily.py` (doğrular, birleştirir, commit + push).
İçerik herkese açık etkinlik/hava bilgisidir; token, PIN, Kayıt verisi ya da kişisel veri konmaz.
