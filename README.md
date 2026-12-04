# AI Football Scout ⚽

Système hybride d'aide à la décision pour la préparation de matchs de football : recommandation d'un onze titulaire, estimation des probabilités H/D/A, interprétation tactique et explications avec Gemini, interface Gradio.

**Projet académique — UIR, 4e année Big Data & AI, TP-C.**  
Riham EL OUDGHIRI & Anas CHENTOUF.

## Architecture

```mermaid
flowchart TD
  A[Consignes du coach] --> B[Gemini Interpret ou règles]
  B --> C[Position-fit scoring]
  P[Attributs des joueurs] --> C
  C --> D[Affectation optimale : Starting XI]
  M[Statistiques pré-match] --> E[StandardScaler + Logistic Regression]
  E --> F[Probabilités H / D / A]
  D --> G[Gemini Explain]
  F --> G
  D --> H[Interface Gradio]
  F --> H
  G --> H
```

Les deux branches numériques sont indépendantes : le onze recommandé n'est pas une variable du modèle de prédiction des matchs.

## Fonctionnalités

- Chargement, contrôles d'intégrité SHA-256 et analyse exploratoire des données.
- Starting XI : formations 4-3-3 et 4-4-2, score positionnel et tactique, optimisation avec SciPy.
- Match Prediction : six variables calculées sur les cinq rencontres précédentes de chaque équipe, entraînement 2022–2025, test 2025–2026.
- Baselines : top-11 Overall et classe majoritaire ; protocole Gemini seul.
- Gemini : interprétation structurée, explications fondées sur les résultats, cache et règles de secours.
- Évaluation : 22 cas Lab 8 et 42 cas étendus, dont deux refus ; protocole d'ablation Lab 9.
- Interface Gradio : démo hybride et test individuel des matchs sans Gemini.

## Démarrage

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Anas023-ch/AI-Football-Scout/blob/main/notebooks/AI_Football_Scout.ipynb)

1. Télécharger ou ouvrir le [notebook](notebooks/AI_Football_Scout.ipynb) dans Google Colab (pour un dépôt privé, autoriser l'accès GitHub dans Colab ou télécharger le fichier puis l'importer).
2. Télécharger le [ZIP de démonstration](data/AI_Football_Scout_DEMO_Inputs.zip). Il contient les six fichiers nécessaires et un avertissement de simulation. Les données de l'exécution de soutenance ne sont pas incluses.
3. Pour la démonstration, fournir le ZIP intact lorsque le notebook le demande (si les six fichiers sont déjà présents dans Drive, le notebook les privilégie). Ne pas importer les CSV simulés dans le dossier des données historiques de Drive : le marquage automatique de simulation dépend du ZIP.
4. Exécuter les cellules dans l'ordre. La clé `GEMINI_API_KEY` est facultative pour le Non-LLM : l'ajouter aux Secrets Colab si nécessaire. Le modèle configuré dans le notebook est `gemini-3.5-flash-lite` ; vérifier sa disponibilité avec son compte API.
5. Tester un match dans la section 7A, puis lancer Gradio. **Attention : le notebook original appelle `share=True` même lorsque `PUBLIC_SHARE=False`.** Pour partager un lien externe avec Gemini, activer `PUBLIC_SHARE=True` et choisir un mot de passe distinct de la clé API ; sinon, privilégier `share=False` si l'environnement le permet.
6. Les sections Gemini seul et ablation sont désactivées par défaut. Les activer seulement si l'API est opérationnelle et le quota suffisant.

## Résultats et limites

L'[exécution archivée du notebook fourni](results/archived_demo_summary.json) utilisait des matchs **simulés** : 20/20 compositions valides contre 0/20 pour la baseline, et 10/20 prédictions correctes contre 10/20 pour la classe majoritaire. Ces chiffres ne constituent pas une mesure de précision sur des matchs historiques réels.

La présentation fusionnée de soutenance correspond à une autre exécution (5/20 prédictions correctes contre 10/20 pour la baseline ; provenance des données à confirmer). Ne pas mélanger les résultats. Les évaluations Gemini seul et ablation n'étaient pas exécutées dans le notebook archivé. Les notes FIFA sont des instantanés historiques ; la validité structurelle d'une composition ne prouve pas sa performance sportive.

## Organisation

```text
AI-Football-Scout/
├── README.md
├── notebooks/
│   └── AI_Football_Scout.ipynb
├── data/
│   ├── AI_Football_Scout_DEMO_Inputs.zip
│   ├── processed/
│   │   ├── players_clean.csv
│   │   └── matches_clean.csv
│   ├── MANIFEST_DEMO.json
│   ├── README_DEMO_IMPORTANT.txt
│   └── README.md
├── tests/
│   ├── lab8_test_cases.json
│   ├── lab8_test_cases.sha256
│   ├── extended_test_cases.json
│   ├── extended_test_cases.sha256
│   └── README.md
├── results/
│   └── archived_demo_summary.json
├── docs/
│   ├── Rapport_Soutenance.docx
│   ├── Presentation_Finale.pptx
│   ├── Presentation_Finale.pdf
│   ├── Discours_Oral.pdf
│   ├── Project_Charter.docx
│   └── README.md
├── requirements.txt
└── .gitignore
```

## Livrables

- [Rapport de soutenance](docs/Rapport_Soutenance.docx)
- [Présentation PowerPoint](docs/Presentation_Finale.pptx) · [PDF](docs/Presentation_Finale.pdf)
- [Discours oral](docs/Discours_Oral.pdf)
- [Charte de projet](docs/Project_Charter.docx)

Les documents et les six fichiers de démonstration sont inclus. Les sorties et métadonnées de session du notebook ont été retirées ; aucune clé API ni cache Gemini n'est inclus. Les fichiers déposés ont été rangés sans modification de leur contenu.
