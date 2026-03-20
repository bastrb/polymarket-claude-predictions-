# Méthodologie d'Analyse

## 1. Collecte de données

Avant toute prédiction, collecter :

- **Prix actuel** de l'actif ou état actuel du sujet
- **News récentes** (< 7 jours) sur le sujet
- **Contexte macro** (géopolitique, économique, sectoriel)
- **Cotes Polymarket** au moment de l'analyse
- **Volume et liquidité** du marché

## 2. Analyse du pricing

Comparer la probabilité implicite des cotes avec notre estimation :

```
Edge = Estimation_Claude (%) - Cote_Polymarket (%)
```

| Edge | Action |
|---|---|
| > +15% | Forte opportunité YES |
| +8% à +15% | Opportunité modérée YES |
| -8% à +8% | Marché correctement pricé |
| < -8% | Opportunité NO |

## 3. Facteurs d'ajustement

### Facteurs haussiers
- Choc géopolitique soudain
- Rupture de résistance technique clé
- Catalyseur fondamental fort (rapport EIA, décision Fed, etc.)
- Momentum fort récent

### Facteurs baissiers
- Désescalade rapide possible
- Production en hausse (OPEC+, shale US)
- Demande faible (Chine, récession)
- Résistance technique majeure à franchir

## 4. Niveau de confiance

```
Confiance = f(qualité des données, clarté du catalyseur, délai restant)
```

- **Données récentes + catalyseur clair + délai court** → confiance haute
- **Données incertaines + multiple scénarios + délai long** → confiance basse

## 5. Domaines de prédiction

| Domaine | Fiabilité IA | Raison |
|---|---|---|
| Crypto (BTC, ETH) | Haute | Patterns on-chain bien documentés |
| Pétrole / Commodités | Haute | Facteurs macro mesurables |
| Politique US | Haute | Historique électoral riche |
| Économie (Fed, CPI) | Haute | Modèles bien établis |
| Géopolitique | Moyenne | Incertitude élevée par nature |
| Sports récents | Moyenne | Dépend de la fraîcheur des stats |
