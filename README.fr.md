# Rapport hebdomadaire de la bourse américaine avec n8n

Un workflow [n8n](https://n8n.io) prêt à importer qui, chaque lundi matin, collecte les données de marché des **50 plus grandes sociétés du S&P 500**, calcule les indicateurs **par du code**, fait rédiger un résumé **en anglais simple** par une IA, et vous envoie par e-mail :

- un **rapport Word** : l'essentiel de la semaine, S&P 500 / Nasdaq / Dow Jones expliqués simplement, plus fortes hausses et baisses, valeurs les plus échangées, **fiches sociétés**, secteurs (GICS), actualités, « à surveiller », lexique, contrôle qualité ;
- un **fichier Excel mis en forme** : synthèse du marché, **une ligne par société avec ~25 indicateurs sur un mois glissant**, **évolution semaine par semaine sur 5 semaines (S, S-1, S-2, S-3, S-4)**, secteurs, cours quotidiens, onglet « Read me ».

Les rapports sont rédigés en anglais. 🇬🇧 Documentation principale : [README.md](README.md) · Exemples : [`examples/`](examples/)

> ⚠️ **Information uniquement — pas un conseil en investissement.** Le rapport ne dit jamais d'acheter, de vendre ou de conserver un titre ; un garde-fou retire les formulations de type conseil.

## Sources de données

| Donnée | Source |
|---|---|
| Membres du S&P 500, secteur GICS, siège, identifiant SEC (CIK) | Wikipédia « List of S&P 500 companies » |
| Capitalisations et poids dans le S&P 500 (choix des 50 plus grandes) | stockanalysis.com (secours : screener Nasdaq) |
| Cours et volumes quotidiens (1 an), dividendes, plus haut / plus bas sur 52 semaines | Yahoo Finance |
| Actualités | Flux RSS CNBC, MarketWatch, Nasdaq, Investing.com |

Yahoo Finance, stockanalysis.com et le screener Nasdaq sont des interfaces **non officielles** : elles peuvent changer ou devenir indisponibles. Les échecs sont signalés dans le contrôle qualité du rapport.

## Installation

1. **Lancer n8n** (Docker) : `docker compose up -d`, puis ouvrir <http://localhost:5678> et créer votre compte propriétaire.
2. **Importer le workflow** : *Workflows → Import from file* → [`workflows/us-stock-market.json`](workflows/us-stock-market.json).
3. **Clé OpenRouter** (gratuite) sur <https://openrouter.ai/keys>. Dans *Settings → Privacy*, autoriser les modèles gratuits. Dans n8n, sur les nœuds **Relevance filter** et **Write with LLM**, créer un identifiant **Header Auth** : nom `Authorization`, valeur `Bearer VOTRE_CLE`.
4. **E-mail (SMTP)** sur le nœud **Send email**. Gmail : hôte `smtp.gmail.com`, port `465`, SSL activé, **mot de passe d'application**, et laisser **Client Host Name vide**.
5. **Configuration** : dans le nœud **Config**, renseigner `emailFrom` et `emailTo` (et éventuellement le modèle et `topN`).
6. **Test** avec *Execute workflow* (envoie un vrai e-mail), puis activer le workflow.

Sans crédit acheté, OpenRouter limite les modèles gratuits à 50 requêtes par jour ; un rapport en utilise environ 7.

## Avertissement

Projet fourni « en l'état », à des fins éducatives et d'information. Ce n'est pas un conseil en investissement. Les données peuvent être retardées, incomplètes ou erronées ; vérifiez toujours les sources d'origine.
