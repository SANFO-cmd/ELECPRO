# ⚡ ELECPRO — Logiciel Installation Électrique Résidentielle

Application PWA de calcul électrique résidentiel conforme NF C 15-100 & IEC 60364.

## Fonctionnalités
- Calcul des besoins par pièce (gabarits S/M/L ou surface manuelle)
- Choix câbles & protections (sections, disjoncteurs, différentiels)
- Bordereau matériaux en FCFA avec comptage en rouleaux
- Module Mise à la Terre complet
- Normes embarquées (fonctionne hors ligne)
- Rapport technique complet

## Installation locale
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Déploiement Netlify
- Connecter ce repo sur netlify.com
- Build command: `npm run build`
- Publish directory: `dist`

## Normes intégrées
- NF C 15-100 (France / Afrique francophone)
- IEC 60364 (International)
- Prix en FCFA (marché Afrique de l'Ouest 2025)
