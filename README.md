# Julgrans-raddaren 🎄

Knoppens julspel: Tomtens slade har tappat alla dekorationer over tradgarden -
hjalp Knoppen fanga kulor, stjarnor och paket som dekorerar granen i realtid.
Undvik kolbitarna! 60 sekunder, 3 liv, combo-system och stor gran-final.

- Spelet: `www/index.html` (fristaende fil, ingen extern koda, fungerar offline)
- Demolank: https://holmkvist82.github.io/knoppens-julspel/

## Lagga in pa egen hemsida
Ladda upp `www/index.html` till din webbserver och embed:a den:

```html
<iframe src="/julspel.html"
        style="width:100%;max-width:960px;aspect-ratio:16/10;border:0;border-radius:16px"
        title="Knoppens julspel" loading="lazy"></iframe>
```

eller lanka direkt till sidan. Spelet anpassar sig automatiskt till bade
portrait och landskap, mus, peksarm och tangentbord.

## Bygga APK (frivilligt)
```
npm install && npx cap add android && npx cap sync
cd android && ./gradlew assembleDebug
```

## App-identitet
- App-ID: `se.knoppen.julspel`
- Namn: Julgrans-raddaren
