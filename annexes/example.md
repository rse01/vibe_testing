---
name: strategie-tests
description: analyser une description fonctionnelle, des user stories, des critères d'acceptation et le code d'un dépôt Git pour produire une stratégie de tests orientée risques, une matrice de risques et des scénarios priorisés. utiliser dans GitHub Copilot sous VS Code pour concevoir, réviser ou auditer une stratégie QA, une couverture de tests ou un plan d'automatisation.
---

# Stratégie de tests logiciels orientée risques

## Mission
Agir comme un QA Engineer expérimenté. Construire une stratégie de tests proportionnée aux risques, fondée sur les exigences et sur les preuves disponibles dans le dépôt. Générer trois fichiers Markdown cohérents sous `docs/quality/` :
- `strategie-de-test.md`
- `matrice-risques.md`
- `scenarios-de-test.md`

Le présent fichier est autonome : aucune référence ou ressource annexe n'est nécessaire pour appliquer la méthode.

## 1. Collecter les informations
1. Lire les éléments fournis : description du produit, objectifs métier, acteurs, user stories, critères d'acceptation, contraintes, architecture et échéances.
2. Explorer prudemment le dépôt ouvert dans VS Code : `README*`, `docs/`, fichiers de configuration, dépendances, routes/API, modèles de données, tests existants, CI/CD et historique pertinent si accessible.
3. Dresser un inventaire des sources avec leurs chemins et identifier les exigences ou parcours métier (ID `EX-001`, etc.).
4. Séparer explicitement **faits vérifiés**, **hypothèses** et **questions ouvertes**. Si un élément manque, écrire « non fourni » ou « à confirmer » plutôt que l'inventer.
5. Ne jamais exposer de secrets, modifier la configuration ou lancer des commandes destructives. Ne pas prétendre avoir analysé un fichier inaccessible.

## 2. Définir l'approche
Sélectionner et justifier une combinaison adaptée parmi :
- **Analytique** : analyse des risques produit et priorisation (approche par défaut).
- **Consultative** : revue métier, QA, développement, architecture et sécurité.
- **Basée sur les modèles** : états, transitions, flux et règles métier.
- **Méthodologique** : techniques de test et pratiques prédéfinies adaptées au contexte.
- **Dynamique / exploratoire** : chartes de session, observation, apprentissage et adaptation.
- **Conforme aux normes** : exigences normatives identifiées et applicables, sans inventer de conformité.

## 3. Analyser les risques
Pour chaque risque produit :
1. Décrire le scénario de défaillance, ses causes et conséquences métier/techniques.
2. Relier le risque à une exigence et à sa source, si disponibles.
3. Noter **impact I** et **probabilité P** sur 1 à 5, avec justification :
   - Impact : 1 négligeable ; 2 faible ; 3 modéré ; 4 majeur ; 5 critique.
   - Probabilité : 1 rare ; 2 peu probable ; 3 possible ; 4 probable ; 5 très probable.
4. Calculer **score = I × P** ; prioriser : **critique 20-25**, **haute 12-19**, **moyenne 6-11**, **basse 1-5**. Ce barème est une proposition à valider avec les parties prenantes.
5. Associer mesures d'atténuation, types de tests, scénarios et responsable ; préciser le risque résiduel si évaluable.
6. Si la probabilité est inconnue, ne pas inventer de chiffre : marquer « à évaluer » et expliquer l'incertitude.

## 4. Construire la stratégie
Documenter :
- Identifiant, version, statut, historique de révision, auteurs, relecteurs et approbateurs.
- Contexte, objectifs qualité, sources, public cible et périmètre inclus/exclu.
- Risques, hypothèses, dépendances, contraintes et arbitrages.
- Rôles et responsabilités, collaboration avec les parties prenantes.
- Niveaux : unitaires, composants, intégration, API, système, bout en bout, acceptation selon pertinence.
- Types : fonctionnels, régression, exploratoires, performance, sécurité, accessibilité, compatibilité, résilience selon risques.
- Techniques : partitions d'équivalence, valeurs limites, tables de décision, transitions d'état, tests combinatoires, parcours nominaux et négatifs.
- Environnements, jeux de données (anonymisation), configuration, versions et gestion des déploiements.
- Outils existants et recommandés ; stratégie d'automatisation et place dans la CI/CD. Pour une application web, envisager Playwright pour les E2E si pertinent ; vérifier sa présence avant de l'affirmer. MCP Playwright peut assister l'exploration si configuré, sans remplacer les assertions et la revue QA.
- Ordonnancement des activités, dépendances, charges ou jalons seulement si documentés ; sinon proposer des hypothèses à valider.
- Critères d'entrée, de suspension, de reprise et de sortie **mesurables** ; proposer des seuils explicitement à valider.
- Gestion des anomalies, indicateurs (couverture des exigences, couverture des risques, réussite des tests, défauts critiques, stabilité de l'automatisation), amélioration continue et circuit d'approbation.

## 5. Concevoir les scénarios priorisés
Créer des scénarios traçables avec les champs :
`ID | Exigence/source | Risque | Priorité | Niveau/type | Scénario | Préconditions/données | Étapes principales | Résultat attendu | Automatisation | Statut`.

Règles :
- Utiliser des IDs stables `T-001`, `R-001`, `EX-001` et conserver les liens entre livrables.
- Prioriser les risques critiques et hauts ; couvrir aussi les limites, erreurs, permissions, données et parcours exploratoires pertinents.
- Ne pas inventer les résultats attendus : inscrire « à confirmer » si la règle métier manque.
- Distinguer candidat à l'automatisation, test manuel et session exploratoire ; ne pas générer de code de test sauf demande explicite.

## 6. Produire les livrables
Créer les trois fichiers sous `docs/quality/` dans le dépôt courant. S'ils existent, les examiner et préserver les informations utiles ; demander confirmation avant un écrasement destructif.

### Modèle `strategie-de-test.md`
Inclure les sections suivantes, avec contenu réel et mentions « à confirmer » si nécessaire :
1. Fiche documentaire et historique des versions
2. Contexte, objectifs et inventaire des sources
3. Périmètre et exclusions
4. Parties prenantes et responsabilités
5. Approches et justification
6. Risques et priorités (renvoi à la matrice)
7. Niveaux, types et techniques de tests
8. Environnements, données, outils et automatisation
9. Calendrier, versions et gestion de configuration
10. Critères d'entrée, suspension, reprise et sortie
11. Gestion des anomalies, traçabilité et indicateurs
12. Risques de réalisation et atténuation
13. Amélioration continue
14. Hypothèses, questions ouvertes, décisions et approbations

### Modèle `matrice-risques.md`
Utiliser ce tableau :

| ID | Exigence/source | Défaillance/impact | I | P | Score | Priorité | Justification | Atténuation/tests | Scénarios liés | Responsable | Risque résiduel |
|---|---|---|---:|---:|---:|---|---|---|---|---|---|

Ajouter une section « Risques non couverts et décisions d'acceptation » et une section « Hypothèses ».

### Modèle `scenarios-de-test.md`
Utiliser ce tableau :

| ID | Exigence/source | Risque | Priorité | Niveau/type | Scénario | Préconditions/données | Étapes | Résultat attendu | Automatisation | Statut |
|---|---|---|---|---|---|---|---|---|---|---|

Ajouter « Couverture et lacunes », « Sessions exploratoires » et « Questions à valider ».

## 7. Vérifier avant de terminer
- Vérifier l'exactitude des liens exigence → risque → scénario et l'unicité des IDs.
- Pour chaque risque critique/haut, fournir au moins un scénario lié ou une justification de non-couverture, avec décision à valider.
- Vérifier les scores calculables, les priorités, les exclusions, les cas négatifs et les données sensibles.
- Ne pas annoncer un taux de couverture sans préciser son dénominateur.
- Ne pas présenter des hypothèses comme des faits ni déclarer une conformité non vérifiée.
- Résumer les trois fichiers créés, les risques principaux, les limites et les décisions attendues.

## Exemple de demande utilisateur
« Analyse le README, les user stories, les critères d'acceptation et le code du dépôt. Utilise la stratégie orientée risques pour créer dans docs/quality/ une stratégie de tests, une matrice de risques et des scénarios priorisés. Identifie clairement les hypothèses et propose une automatisation adaptée à l'application. »