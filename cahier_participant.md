# 🧪 Atelier Vibe Testing — Cahier du participant

> **Durée : 30 minutes** · **Format : Atelier** · **Niveau : débutant à intermédiaire**
> Objectif : partir d'un skill quasi vide, l'enrichir, puis l'utiliser pour produire une stratégie de tests (documentation + présentation) sur une vraie application.

---

## 0. Avant de commencer (à vérifier en 3 min)

| ✔ | Prérequis | Vérification |
|---|-----------|--------------|
| ☐ | Un assistant IA compatible skills (GitHub Copilot, Claude Code, etc.) | L'assistant répond dans votre IDE |
| ☐ | Le **MCP Playwright** est installé et activé | Demandez : « Liste tes outils Playwright » |
| ☐ | Un dossier de travail vide `vibe-testing/` | Créé et ouvert dans l'IDE |
| ☐ | Une **application cible** (URL) | Voir ci-dessous |

**Application cible suggérée** (à remplacer par celle de votre projet si besoin) :
- `https://sample-app-web.robertosalas10.workers.dev/` (e-commerce de démonstration, comptes de test fournis sur la page)

**Configuration MCP Playwright (exemple)** :

```json
{
  "servers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["@playwright/mcp"]
    }
  }
}
```

> 💡 Notez votre URL cible ici : `______________________________`

---

## Plan de l'atelier

| Étape | Contenu | Temps | Livrable |
|------:|---------|------:|----------|
| 1 | Création du skill « stratégie de tests » | 9 min | `SKILL.md` complété |
| 2 | Tests exploratoires (Playwright MCP) | 8 min | Spécification + liste + priorisation |
| 3 | Génération des livrables | 6 min | Document + présentation |
| 4 | Comparaison des résultats | 4 min | Grille de comparaison |
| — | Accueil / clôture | 3 min | — |

---

## Étape 1 — Créer son skill orienté stratégie de tests (≈ 9 min)

### Concept en 30 secondes

Un **skill** est un fichier `SKILL.md` (avec un en-tête YAML) qui donne à l'IA un **rôle, une méthode, des règles et un format de sortie**. Plus il est précis, plus le résultat est reproductible.

### 1.1 Créer le fichier

Créez : `.github/skills/test-strategy/SKILL.md` (ou le dossier de skills de votre outil).

### 1.2 Coller le squelette (quasi vide)

```markdown
---
name: test-strategy
description: TODO — Quand utiliser ce skill ? (ex. "Utiliser pour construire une stratégie de tests à partir de l'exploration d'une application web")
---

# Skill : Stratégie de tests

## Rôle
TODO — Qui est l'IA ? (ex. "Tu es un QA lead senior…")

## Entrées attendues
- TODO

## Méthode
1. TODO
2. TODO
3. TODO

## Règles
- TODO

## Format de sortie
TODO
```

### 1.3 Compléter chaque section

Utilisez ces éléments comme **base**, puis **personnalisez** (ton, niveau de détail, vocabulaire de votre projet).

<details>
<summary>📌 Proposition — <code>description</code></summary>

```yaml
description: Construire une stratégie de tests à partir de l'exploration d'une application web (Playwright MCP) : spécification technique, liste des fonctionnalités, priorisation métier, risques et plan de tests. À utiliser quand on démarre ou audite un projet de testing.
```
</details>

<details>
<summary>📌 Proposition — <code>Rôle</code> et <code>Entrées</code></summary>

```markdown
## Rôle
Tu es un QA lead senior spécialisé en tests exploratoires et en stratégie de tests
basée sur les risques. Tu es factuel : tu n'affirmes que ce que tu as observé.

## Entrées attendues
- URL de l'application cible
- Contexte métier (utilisateurs, enjeux, contraintes) — s'il est absent, pose 3 questions maximum
- Périmètre à explorer (optionnel)
```
</details>

<details>
<summary>📌 Proposition — <code>Méthode</code></summary>

```markdown
## Méthode
1. **Explorer** l'application avec le MCP Playwright : pages, parcours, formulaires,
   rôles, messages d'erreur, états vides. Capturer l'URL et le titre de chaque écran.
2. **Spécifier** : rédiger une spécification technique (écrans, composants, flux,
   données, règles de gestion observées, dépendances).
3. **Lister** les fonctionnalités : une ligne par fonctionnalité, avec un identifiant (F01, F02…).
4. **Prioriser** selon les besoins métiers : criticité métier × probabilité de défaut × impact utilisateur.
5. **Définir la stratégie** : niveaux de tests, types de tests, données, environnements,
   automatisation vs manuel, critères d'entrée/sortie.
6. **Synthétiser** : risques, hypothèses, questions ouvertes.
```
</details>

<details>
<summary>📌 Proposition — <code>Règles</code> et <code>Format de sortie</code></summary>

```markdown
## Règles
- Ne jamais inventer une fonctionnalité non observée ; marquer « à confirmer » si doute.
- Chaque fonctionnalité doit citer sa source (page/URL observée).
- Priorités : P1 (critique), P2 (important), P3 (confort). Justifier chaque P1.
- Ne pas saisir de données sensibles ni de vraies données personnelles.
- Écrire en français, ton professionnel et concis.

## Format de sortie
Produire les fichiers dans `./livrables/` :
1. `specification.md` — spécification technique observée
2. `fonctionnalites.md` — tableau : ID | Fonctionnalité | Écran/URL | Description
3. `priorisation.md` — tableau : ID | Priorité | Valeur métier | Risque | Justification
4. `strategie_de_tests.md` — document complet (documentation)
5. `strategie_de_tests_slides.md` — présentation (≈ 10 slides, format Marp)
```
</details>

### 1.4 Personnalisez (à vous de jouer !)

Ajoutez au moins **2 éléments** qui reflètent votre contexte :

- ☐ Un **vocabulaire** ou un standard (ISTQB, ISO 25010, RGPD, accessibilité RGAA/WCAG…)
- ☐ Une **règle de priorisation** propre à votre projet (ex. « tout ce qui touche au paiement est P1 »)
- ☐ Un **format de sortie** spécifique (ex. ajouter une colonne « Automatisable ? »)
- ☐ Une **section** supplémentaire (ex. « Tests de non-régression », « Données de test »)

> ✅ **Point de contrôle 1** : votre `SKILL.md` ne contient plus aucun `TODO`, et l'IA le reconnaît (« Quels skills as-tu ? »).

---

## Étape 2 — Tests exploratoires avec Playwright MCP (≈ 8 min)

### 2.1 Lancer l'exploration

Dans le chat de l'assistant, utilisez le prompt suivant (remplacez l'URL) :

```text
Application cible : https://sample-app-web.robertosalas10.workers.dev/
Contexte métier : boutique en ligne

Étape A : explore l'application avec le MCP Playwright (navigation, formulaires,
connexion, erreurs, panier…) puis génère ./livrables/specification.md.
Ne produis rien d'autre pour l'instant.
```

**Pendant que l'IA explore, observez :**
- Les outils Playwright appelés (navigate, snapshot, click, type…)
- Les écrans réellement découverts
- Les éventuelles zones non explorées

### 2.2 Lister les fonctionnalités

```text
Étape B : à partir de specification.md, génère ./livrables/fonctionnalites.md
(tableau ID | Fonctionnalité | Écran/URL | Description). Sois exhaustif.
```

✅ **Point de contrôle 2** : chaque fonctionnalité a un ID et une source.

### 2.3 Prioriser selon les besoins métiers

```text
Étape C : priorise les fonctionnalités selon ces besoins métiers :
1. <besoin métier 1, ex. maximiser la conversion des achats>
2. <besoin métier 2, ex. sécuriser les comptes clients>
3. <besoin métier 3, ex. garantir la disponibilité du catalogue>
Génère ./livrables/priorisation.md (P1/P2/P3 + justification).
```

✅ **Point de contrôle 3** : chaque P1 est justifié par un besoin métier explicite.

### 2.4 Votre relecture critique (1 min)

| Question | Réponse |
|----------|---------|
| Une fonctionnalité évidente manque-t-elle ? | |
| Une fonctionnalité est-elle inventée ? | |
| La priorisation est-elle défendable face à un métier ? | |

---

## Étape 3 — Générer les livrables (≈ 6 min)

### 3.1 Documentation

```text
Étape D : génère ./livrables/strategie_de_tests.md à partir des fichiers précédents.
Plan : 1. Contexte et objectifs · 2. Périmètre · 3. Fonctionnalités · 4. Priorisation
5. Approche de test (niveaux, types, données, environnements) · 6. Automatisation
7. Risques et hypothèses · 8. Critères d'entrée/sortie · 9. Prochaines étapes.
```

### 3.2 Présentation

```text
Étape E : génère ./livrables/strategie_de_tests_slides.md au format Marp
(en-tête `marp: true`), 10 slides maximum, pour un comité de pilotage :
contexte, périmètre, fonctionnalités clés, matrice de priorisation, approche,
risques, plan d'action. Une idée par slide.
```

> 💡 **Visualiser les slides** : extension VS Code *Marp for VS Code* → aperçu ; ou `npx @marp-team/marp-cli strategie_de_tests_slides.md --html`.

### 3.3 Itérer (si le temps le permet)

Améliorez **le skill** (pas seulement le livrable), puis régénérez :
- Le résultat est trop long → ajoutez une règle de concision dans le skill.
- Il manque une section → ajoutez-la dans « Format de sortie ».

✅ **Point de contrôle 4** : 2 fichiers générés — documentation + présentation.

---

## Étape 4 — Comparer les résultats (≈ 4 min)

Mettez-vous en binôme (ou comparez avec l'animateur) et complétez la grille.

### Grille de comparaison

| Critère | Moi | Binôme / Référence | Commentaire |
|---------|:---:|:------------------:|-------------|
| Nombre de fonctionnalités listées | | | |
| Fonctionnalités uniques trouvées par l'un seulement | | | |
| Nombre de P1 | | | |
| Justification des priorités (1–5) | | | |
| Clarté du document (1–5) | | | |
| Qualité des slides (1–5) | | | |
| Fonctionnalités inventées / erreurs | | | |
| Temps total passé | | | |

### Questions de débrief

1. Quelles différences viennent **du skill** et lesquelles **de l'IA** ?
2. Quelle règle ajoutée au skill a le plus amélioré le résultat ?
3. Que feriez-vous pour rendre la sortie **reproductible** d'une exécution à l'autre ?
4. Quelles décisions doivent **rester humaines** (priorisation, risques acceptés) ?

---

## Récapitulatif

```text
SKILL.md ──► Exploration (Playwright MCP) ──► specification.md
                                           ├─► fonctionnalites.md
                                           └─► priorisation.md
                                                   │
                                                   ▼
                             strategie_de_tests.md + strategie_de_tests_slides.md
                                                   │
                                                   ▼
                                           Comparaison & amélioration du skill
```

## Bonnes pratiques à retenir

- ✅ Un skill = **rôle + méthode + règles + format de sortie**.
- ✅ Imposer la **traçabilité** (source de chaque fonctionnalité) pour limiter les hallucinations.
- ✅ **Itérer sur le skill**, pas seulement sur le prompt.
- ✅ L'IA propose, **le testeur décide**.
- ⚠️ Ne jamais utiliser de données de production ou personnelles pendant l'exploration.

## Pour aller plus loin

- Ajouter un skill de **génération de scripts Playwright** à partir des P1.
- Ajouter une section **accessibilité** (WCAG) et **performance**.
- Brancher la sortie sur un outil de gestion de tests (Jira/Xray, Azure DevOps).
- Partager le skill dans un dépôt d'équipe et le versionner.

## Dépannage rapide

| Problème | Piste |
|----------|-------|
| Le skill n'est pas détecté | Vérifier le chemin, le nom du dossier et l'en-tête YAML (`name`, `description`) |
| Playwright MCP ne répond pas | Redémarrer le serveur MCP ; vérifier `npx` et Node.js |
| L'exploration est trop superficielle | Préciser le périmètre et les parcours dans le prompt ; ajouter une règle « explorer au moins N écrans » |
| Résultats différents à chaque essai | Renforcer le format de sortie et les règles dans le skill |
