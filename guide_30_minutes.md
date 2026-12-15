# 🎤 Guide de l'animateur — Atelier Vibe Testing (30 minutes)

> Documents associés : [cahier_participant.md](./cahier_participant.md) · [VibeTesting_slides.md](./VibeTesting_slides.md)

## Objectifs pédagogiques

À la fin de l'atelier, les participants sauront :
1. **Créer et adapter** un skill (rôle, méthode, règles, format de sortie).
2. **Utiliser le MCP Playwright** pour réaliser des tests exploratoires et obtenir une spécification, une liste de fonctionnalités et une priorisation métier.
3. **Générer automatiquement** une documentation et une présentation.
4. **Comparer et critiquer** les résultats pour améliorer le skill.

## Vue d'ensemble du timing

| Heure | Durée | Séquence | Slides | Mode |
|------:|------:|----------|:------:|------|
| 00:00 | 3 min | Accueil, objectifs, vérification des prérequis | 1–4 | Animateur |
| 00:03 | 9 min | **1. Création du skill** | 5–7 | Hands-on |
| 00:12 | 8 min | **2. Tests exploratoires** (Playwright MCP) | 8–10 | Hands-on |
| 00:20 | 6 min | **3. Génération des livrables** | 11–12 | Hands-on |
| 00:26 | 4 min | **4. Comparaison et débrief** | 13–15 | Binômes + groupe |
| 00:30 | — | Conclusion (slides 16–18 : bonnes pratiques, suite, merci) | 16–18 | Animateur |

> ⏱️ Prévoir **un tampon de 2 min** pris sur l'étape 3 si l'exploration déborde. L'étape 3 peut se limiter à un seul livrable (documentation) pour les groupes en retard.

---

## Préparation (avant la session, ≈ 30 min)

- [ ] Vérifier que chaque poste a : assistant IA + skills activés, **MCP Playwright** fonctionnel, Node.js, accès internet.
- [ ] Tester **vous-même** tout le parcours avec l'application cible (jouer l'atelier de bout en bout).
- [ ] Préparer un **jeu de référence** : `livrables/` complet généré par votre version du skill (sert à l'étape de comparaison).
- [ ] Distribuer le [cahier participant](./cahier_participant.md) à l'avance.
- [ ] Choisir l'application cible (par défaut `https://sample-app-web.robertosalas10.workers.dev/`) et préparer 3 besoins métiers fictifs.
- [ ] Avoir un **plan B** : captures d'écran / sorties pré-générées si le réseau ou le MCP tombe.
- [ ] Optionnel : installer *Marp for VS Code* pour afficher les slides générées.

---

## Déroulé détaillé

### ⏱️ 00:00 – 00:03 · Accueil et cadrage (3 min)

**Message clé** : « En 30 minutes, vous allez construire un assistant de stratégie de tests, puis lui faire produire un vrai livrable. »

| Action animateur | Détail |
|------------------|--------|
| Présenter le fil rouge | Skill → Exploration → Livrables → Comparaison |
| Annoncer les règles | Binômes conseillés, on avance au rythme de l'horloge, questions à tout moment |
| Vérification rapide | « Qui a le MCP Playwright opérationnel ? » — dépanner immédiatement |
| Donner l'URL cible | La noter au tableau / chat |

⚠️ **Piège** : passer trop de temps sur l'installation. Si > 2 min, mettre le participant en binôme.

---

### ⏱️ 00:03 – 00:12 · Étape 1 — Créer le skill (9 min)

**Message clé** : « Un skill = rôle + méthode + règles + format de sortie. »

| Minute | Activité |
|-------:|----------|
| 0–2 | Démo live : créer `SKILL.md` avec le squelette quasi vide |
| 2–7 | Participants complètent les sections `TODO` (propositions dépliables dans le cahier) |
| 7–9 | Personnalisation (≥ 2 éléments) + point de contrôle 1 |

**Points à souligner**
- La `description` YAML sert à **déclencher** le skill : elle doit dire *quand* l'utiliser.
- Les **règles** (traçabilité, pas d'invention) sont le meilleur levier anti-hallucination.
- Le **format de sortie** rend le résultat comparable entre participants.

**Questions pour relancer** : « Que se passe-t-il si vous retirez la règle "ne jamais inventer" ? »

**Point de contrôle** ✅ Plus aucun `TODO` ; l'IA liste bien le skill.

**Si ça coince** : fournir le skill complet (assemblage des propositions du cahier) en copier-coller.

---

### ⏱️ 00:12 – 00:20 · Étape 2 — Tests exploratoires (8 min)

**Message clé** : « Playwright MCP donne des yeux et des mains à l'IA : elle observe l'application réelle. »

| Minute | Activité |
|-------:|----------|
| 0–1 | Rappeler le prompt A (spécification) ; lancer en simultané |
| 1–4 | **Pendant l'exploration** : commenter les appels Playwright (navigate, snapshot, click, type) |
| 4–6 | Prompt B (liste des fonctionnalités) |
| 6–8 | Prompt C (priorisation avec 3 besoins métiers) + relecture critique |

**Points à souligner**
- Exploration = **observation**, pas exécution de tests scriptés.
- La priorisation dépend des **besoins métiers fournis** : changer les besoins change les P1.
- Relire : l'IA peut **oublier** des zones ou **inventer** une fonctionnalité.

**Point de contrôle** ✅ `specification.md`, `fonctionnalites.md`, `priorisation.md` existent ; chaque P1 est justifié.

**Si ça coince**
- MCP indisponible → distribuer la spécification pré-générée et poursuivre à partir de l'étape B.
- Exploration trop lente → restreindre le périmètre (« connexion + panier + paiement »).

---

### ⏱️ 00:20 – 00:26 · Étape 3 — Génération des livrables (6 min)

**Message clé** : « Le même contenu, deux formats : documentation pour la précision, présentation pour la décision. »

| Minute | Activité |
|-------:|----------|
| 0–3 | Prompt D : `strategie_de_tests.md` (documentation) |
| 3–5 | Prompt E : `strategie_de_tests_slides.md` (présentation Marp) |
| 5–6 | Aperçu rapide ; amélioration éventuelle du **skill** puis régénération |

**Points à souligner**
- On **améliore le skill**, pas seulement le prompt : c'est ce qui rend le résultat réutilisable.
- Les livrables sont générés à partir des **artefacts intermédiaires**, ce qui garantit la cohérence.

**Point de contrôle** ✅ Documentation + présentation présentes.

---

### ⏱️ 00:26 – 00:30 · Étape 4 — Comparaison et débrief (4 min)

**Message clé** : « Même méthode, résultats différents : c'est le skill et le contexte qui font la différence. »

| Minute | Activité |
|-------:|----------|
| 0–2 | Binômes : compléter la grille de comparaison (cahier, étape 4) |
| 2–3 | Comparer avec le **jeu de référence** de l'animateur |
| 3–4 | Débrief en groupe + conclusion |

**Questions de débrief**
1. Quelles différences viennent du skill, lesquelles de l'IA ?
2. Quelle règle a eu le plus d'impact ?
3. Comment rendre la sortie reproductible ?
4. Quelles décisions doivent rester humaines ?

**Conclusion (30 s)** : « L'IA accélère, le testeur garde la responsabilité de la stratégie. Repartez avec votre skill : versionnez-le, partagez-le, améliorez-le. »

---

## Grille d'observation de l'animateur

| Indicateur | Bon signe | Alerte |
|------------|-----------|--------|
| Skill | Sections complétées, ≥ 2 personnalisations | `TODO` restants à 00:10 |
| Exploration | Outils Playwright appelés, écrans cités | Aucune source dans la spécification |
| Priorisation | P1 reliés aux besoins métiers | Tout est P1 |
| Livrables | Cohérents avec les artefacts | Contenu non présent dans la liste de fonctionnalités |
| Comparaison | Analyse des causes d'écarts | Simple constat de différences |

## Gestion des imprévus

| Situation | Réaction |
|-----------|----------|
| Retard > 3 min à l'étape 1 | Distribuer le skill complet |
| Playwright MCP KO | Utiliser la spécification pré-générée (plan B) |
| Application cible inaccessible | Basculer sur une URL de secours (ex. `https://demo.playwright.dev/todomvc`) |
| Rate limit / lenteur de l'IA | Passer en binômes : un seul poste génère, l'autre relit |
| Fin anticipée | Proposer « Pour aller plus loin » (génération de scripts Playwright pour les P1) |

## Critères de réussite de l'atelier

- ≥ 80 % des participants ont un `SKILL.md` complété et personnalisé.
- ≥ 80 % ont obtenu fonctionnalités + priorisation.
- Au moins un livrable (documentation ou présentation) produit par participant.
- Chacun peut citer **une amélioration** apportée au skill suite à la comparaison.

## Après l'atelier

- Envoyer le cahier, les slides et le skill de référence.
- Recueillir un feedback (3 questions : utilité, rythme, prochaine étape souhaitée).
- Proposer une suite : skill de génération de scripts Playwright, intégration CI, tests d'accessibilité.
