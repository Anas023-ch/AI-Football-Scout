# Données d'entrée

Le notebook charge les fichiers `players_clean.csv` et `matches_clean.csv` depuis `MyDrive/AI_Football_Scout/data/processed/` ou un ZIP unique contenant également les quatre fichiers de tests (voir [tests](../tests/README.md)).

- Joueurs : attributs FIFA historiques, ID, Name, Club, Position, Overall et compétences techniques (ShortPassing, Finishing, Dribbling, SprintSpeed, Interceptions, StandingTackle, Stamina).
- Matchs : Season, Date, HomeTeam, AwayTeam, FTHG, FTAG, FTR ; source historique annoncée : [Football-Data.co.uk](https://www.football-data.co.uk/).

Les CSV originaux ne sont pas inclus. Vérifier leur provenance, leur licence et leur cohérence avec les tests avant redistribution. Un ZIP de démonstration contenant des matchs simulés doit comporter `README_DEMO_IMPORTANT.txt` pour que le notebook signale explicitement la simulation. Ne jamais interpréter les scores simulés comme des performances historiques. Un import depuis Drive ne garantit pas à lui seul l'authenticité des données.
