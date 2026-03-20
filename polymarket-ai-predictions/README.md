# Polymarket AI Predictions

Analyse de marchés de prédiction sur [Polymarket](https://polymarket.com) assistée par IA (Claude).
Chaque prédiction est documentée avec ses sources, son raisonnement, et son résultat final.

---

## Méthodologie

Pour chaque marché analysé :

1. **Données collectées en temps réel** — prix actuel, news, contexte géopolitique/économique
2. **Analyse bayésienne** — base rates historiques + catalyseurs actuels
3. **Comparaison avec les cotes Polymarket** — identification des marchés mispriced
4. **Prédiction avec niveau de confiance** (sur 10)
5. **Suivi du résultat** après résolution du marché

---

## Structure du repo

```
polymarket-ai-predictions/
├── predictions/
│   ├── open/        → marchés encore actifs
│   └── closed/      → marchés résolus (avec résultat)
├── templates/
│   └── prediction_template.md
├── TRACKER.md       → tableau de bord global des performances
└── METHODOLOGY.md   → framework d'analyse détaillé
```

---

## Comment utiliser ce repo

### Soumettre un marché à analyser

Fournir à Claude :
- L'URL du marché Polymarket
- Les options disponibles (YES/NO ou multiples)
- Les cotes actuelles (%)
- La deadline

Claude se charge de :
- Rechercher les infos en temps réel
- Analyser le pricing
- Donner une prédiction documentée

### Interpréter les prédictions

| Confiance | Interprétation |
|---|---|
| 8-10/10 | Signal fort, edge clair identifié |
| 6-7/10 | Signal modéré, position taille normale |
| 4-5/10 | Incertain, position petite ou pass |
| < 4/10 | Pass recommandé |

---

## Performance globale

Voir [TRACKER.md](./TRACKER.md) pour le suivi complet.

---

## Avertissement

Ce repo est à des fins éducatives et analytiques uniquement.
Tout investissement comporte des risques. Ne pariez que ce que vous êtes prêt à perdre.
