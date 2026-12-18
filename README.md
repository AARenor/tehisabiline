# Tehisabiline

Live: https://tehisabiline.ee/

Tehisabiline OÜ on Viimsi vallas registreeritud Eesti küberturbeettevõte. Pakume ettevõtetele [veebirakenduste ja API-de turvateste](https://tehisabiline.ee/pentestimine/) ning [küberauditeid](https://tehisabiline.ee/kuberaudit/). [Tekstimudeli demo](https://tehisabiline.ee/mudelid/#demo) on avalik. Privaatne turvaassistent on eraldi uurimisprojekt. Selle avalikku API-t ega piloodikohti me ei paku.

Tehisabiline OÜ is registered in Viimsi Parish, Estonia. We provide web application and API security testing and cybersecurity audits. Our private security assistant is a research project, separate from the public text model demo. We do not offer a public API or pilot places.

This branch contains an earlier version of the website. For current services and company details, see the [company fact sheet](https://tehisabiline.ee/ai_info/).

## Arendus

Paigalda sõltuvused ja genereeri Tailwind CSS:

```bash
npm install
npm run build:css
```

SEO kontroll:

```bash
npm run test:seo
```

IndexNow teavitus pärast muudatusi (kõik või valitud URL-id):

```bash
npm run submit:indexnow
npm run submit:indexnow https://tehisabiline.ee/nis2/
```

Peamised failid:

- `index.html`, `index.js`, `index.css`: avaleht
- alamkataloogid: staatilised sisulehed
- `tailwind.config.js`: Tailwindi seadistus
- `tools/seo-check.mjs`: indekseeritavate lehtede kontroll
- `vercel.json`: varasem seadistus. Vercel ei avalda enam `master`-haru muudatusi automaatselt.

Kohalikuks eelvaateks võib kasutada näiteks `python3 -m http.server 4173` projekti juurkaustas.
