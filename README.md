# MMPrestige — Landing Netlify (React + Tailwind + Serverless webhook)

## Déploiement express
1) Pousse ce dossier sur GitHub **ou** uploade le .zip directement dans Netlify.
2) Dans Netlify → Site settings → Environment variables :
   - `MAKE_WEBHOOK_URL` = URL de ton webhook Make (ou n8n Production URL)
3) Build command: `npm run build` — Publish dir: `dist` (déjà dans netlify.toml).

L’endpoint du formulaire est `/api/lead` (fonction Netlify) → relai vers ton webhook, donc pas de CORS ni d’URL exposée.

## Modifier les contenus
- **src/App.jsx** : identité (bloc QUICK CONFIG), services, photos, tarifs, avis.
- Photos: garde des URLs externes (Unsplash) ou mets tes images dans `/public` et référence `/images/monimage.jpg`.

## Dev local
- `npm i` puis `npm run dev`
- Ouvre http://localhost:5173

## Option cellule de contenu (facultatif)
Si tu veux ne plus toucher au code, demande-moi la variante `content.json` ou Google Sheets.
