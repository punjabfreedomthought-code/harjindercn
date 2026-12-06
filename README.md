# PB29 Live Ticker — GitHub Pages

ਇਹ ਪ੍ਰੋਜੈਕਟ OBS Browser Source ਲਈ ਦੋ HTML ਪੇਜਾਂ ਤੋਂ ਬਣਿਆ ਹੈ:

- `index.html` — OBS ਵਿੱਚ ਦਿਖਣ ਵਾਲੀ ਟਿਕਰ ਪੱਟੀ
- `control.html` — ਮੋਬਾਈਲ/ਲੈਪਟਾਪ ਤੋਂ ਟਿਕਰ ਕੰਟਰੋਲ ਕਰਨ ਲਈ

## GitHub ਉੱਤੇ ਅਪਲੋਡ ਕਰਨ ਦਾ ਤਰੀਕਾ

1. GitHub ਵਿੱਚ ਸਾਈਨ ਇਨ ਕਰੋ ਅਤੇ **New repository** ਦਬਾਓ।
2. Repository ਦਾ ਨਾਮ `pb29live-ticker` ਰੱਖੋ।
3. ਇਸ ZIP ਨੂੰ Extract ਕਰੋ।
4. ਫੋਲਡਰ ਦੇ ਅੰਦਰੋਂ `index.html`, `control.html`, `.nojekyll` ਅਤੇ `README.md` ਨੂੰ repository ਦੇ ਮੁੱਖ ਪੱਧਰ (root) ਉੱਤੇ ਅਪਲੋਡ ਕਰੋ। ਕਿਸੇ ਹੋਰ ਅੰਦਰਲੇ ਫੋਲਡਰ ਵਿੱਚ ਨਾ ਰੱਖੋ।
5. Repository ਵਿੱਚ **Settings → Pages** ਖੋਲ੍ਹੋ।
6. **Build and deployment** ਹੇਠਾਂ **Deploy from a branch** ਚੁਣੋ।
7. Branch ਵਿੱਚ `main` ਅਤੇ folder ਵਿੱਚ `/(root)` ਚੁਣ ਕੇ **Save** ਕਰੋ।
8. GitHub Pages ਵੱਲੋਂ ਦਿੱਤਾ URL ਖੁੱਲ੍ਹਣ ਲਈ ਕੁਝ ਸਮਾਂ ਦਿਓ।

## ਕਿਹੜਾ ਪੇਜ ਪਹਿਲਾਂ ਖੋਲ੍ਹਣਾ ਹੈ

ਮੰਨ ਲਓ ਤੁਹਾਡਾ Pages ਪਤਾ `https://YOUR-USERNAME.github.io/pb29live-ticker/` ਹੈ:

1. ਪਹਿਲਾਂ ਮੁੱਖ ਕੰਟਰੋਲ ਵਾਲੇ ਡਿਵਾਈਸ ਉੱਤੇ `https://YOUR-USERNAME.github.io/pb29live-ticker/control.html` ਖੋਲ੍ਹੋ। ਇਹ ਪੇਜ ਖੁੱਲ੍ਹਾ ਰੱਖੋ।
2. ਫਿਰ OBS ਵਿੱਚ Browser Source ਵਜੋਂ `https://YOUR-USERNAME.github.io/pb29live-ticker/` ਲਗਾਓ। ਇਹ `index.html` ਖੋਲ੍ਹੇਗਾ।
3. ਹੋਰ ਮੋਬਾਈਲਾਂ ਵਿੱਚ ਵੀ `control.html` ਵਾਲਾ ਲਿੰਕ ਖੋਲ੍ਹੋ। ਉਹ ਮੁੱਖ ਕੰਟਰੋਲ ਨਾਲ ਜੁੜਨ ਦੀ ਕੋਸ਼ਿਸ਼ ਕਰਨਗੇ।
4. Control ਪੇਜ ਉੱਤੇ **APPLY** ਦਬਾਉਣ ਨਾਲ ਸੈਟਿੰਗਾਂ ਜੁੜੇ ਹੋਏ ਡਿਸਪਲੇਅਾਂ ਨੂੰ ਭੇਜੀਆਂ ਜਾਣਗੀਆਂ।

## Room ID

ਦੋਵੇਂ HTML ਫਾਈਲਾਂ ਵਿੱਚ `ROOM_ID="HARJINDER"` ਇੱਕੋ ਜਿਹਾ ਹੈ। ਇਸਨੂੰ ਬਦਲਣਾ ਹੋਵੇ ਤਾਂ ਦੋਵੇਂ ਫਾਈਲਾਂ ਵਿੱਚ ਬਿਲਕੁਲ ਇੱਕੋ ਨਵਾਂ ID ਲਿਖੋ।

## ਜ਼ਰੂਰੀ ਗੱਲਾਂ

- ਇਹ ਸਿਸਟਮ PeerJS ਅਤੇ ਇੰਟਰਨੈੱਟ ਵਰਤਦਾ ਹੈ। PeerJS ਲਾਇਬ੍ਰੇਰੀ CDN ਤੋਂ ਲੋਡ ਹੁੰਦੀ ਹੈ।
- ਇੱਕੋ Room ID ਦਾ ਮੁੱਖ Control ਪੇਜ ਇੱਕ ਸਮੇਂ ਇੱਕ ਹੀ ਡਿਵਾਈਸ ਉੱਤੇ Host ਬਣ ਸਕਦਾ ਹੈ। ਉਸ ਡਿਵਾਈਸ ਦਾ Control ਪੇਜ ਖੁੱਲ੍ਹਾ ਅਤੇ ਇੰਟਰਨੈੱਟ ਨਾਲ ਜੁੜਿਆ ਰਹਿਣਾ ਚਾਹੀਦਾ ਹੈ।
- OBS ਦਾ `index.html` ਪੇਜ Host ਨਹੀਂ ਹੈ; ਇਹ Control Host ਨਾਲ ਜੁੜਦਾ ਹੈ।
- ਸੈਟਿੰਗਾਂ ਬ੍ਰਾਊਜ਼ਰ ਦੇ `localStorage` ਵਿੱਚ ਸਥਾਨਕ ਤੌਰ ਉੱਤੇ ਬੈਕਅੱਪ ਹੁੰਦੀਆਂ ਹਨ। Browser data clear ਕਰਨ ਨਾਲ ਉਹ ਬੈਕਅੱਪ ਮਿਟ ਸਕਦਾ ਹੈ। ਇਹ GitHub ਉੱਤੇ cloud backup ਨਹੀਂ ਹੈ।
- `HARJINDER` ਵਰਗਾ ਅਨੁਮਾਨ ਲਗਾਉਣ ਯੋਗ Room ID ਪਾਸਵਰਡ ਨਹੀਂ ਹੈ। ਜੇ ਨਿੱਜੀ ਕੰਟਰੋਲ ਚਾਹੀਦਾ ਹੈ ਤਾਂ ਵੱਖਰਾ authentication ਜੋੜਨਾ ਪਵੇਗਾ।
- GitHub Pages ਸਿਰਫ਼ static hosting ਦਿੰਦਾ ਹੈ; ਇਹ PeerJS signaling ਜਾਂ ਸਥਾਈ ਡਾਟਾਬੇਸ ਦੀ ਥਾਂ ਨਹੀਂ ਲੈਂਦਾ।

## ਫਾਈਲਾਂ ਦੀ ਸੂਚੀ

```text
pb29live-ticker-github/
├── index.html
├── control.html
├── .nojekyll
└── README.md
```
