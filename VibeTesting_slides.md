---
marp: true
theme: default
paginate: true
size: 16:9
header: "Atelier Vibe Testing"
footer: "Skills × Playwright MCP × Stratégie de tests"
style: |
  section {
    font-family: 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;
    background: #0f172a;
    color: #e2e8f0;
    padding: 56px 70px;
  }
  h1 { color: #38bdf8; font-size: 1.7em; }
  h2 { color: #a78bfa; }
  strong { color: #f472b6; }
  code { background: #1e293b; color: #7dd3fc; border-radius: 6px; padding: 2px 6px; }
  pre { background: #1e293b; border-radius: 10px; }
  table { font-size: 0.72em; }
  th { background: #1e293b; color: #38bdf8; }
  td { background: #111c33; }
  header, footer, section::after { color: #64748b; font-size: 0.55em; }
  section.lead { text-align: center; justify-content: center;
    background: linear-gradient(135deg, #0f172a 0%, #312e81 60%, #0e7490 100%); }
  section.lead h1 { font-size: 2.6em; color: #fff; }
  section.title-left { text-align: left; align-items: stretch; }
  section.title-left h1,
  section.title-left h2,
  section.title-left p { text-align: left; }
  section.accent { background: linear-gradient(135deg, #312e81, #0e7490); }
  .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; }
  .pill { display: inline-block; background: #1e293b; border: 1px solid #38bdf8;
    border-radius: 999px; padding: 4px 16px; margin: 4px; font-size: 0.75em; }
  section .floating-image {
    position: absolute;
    top: 6px;
    right: 6px;
    width: 20%;
    height: auto;
    margin: 0;
    z-index: 1;
  }
---

<!-- _class: lead title-left -->
<!-- _paginate: false -->
<!-- _header: "" -->
<!-- _footer: "" -->

# Vibe Testing
# ![alt text right](image/image1.png) ![alt text left](image/image2.png)
## Atelier pratique 

Créer, adapter et exploiter des **skills** pour piloter un projet de testing
![bg](image/image.png)
<img class="floating-image" src="image/image4.png" alt="Image flottante">

---

# 🎯 Ce que vous allez faire

<div class="cols"><div>

1. 🛠️ Créer un **skill** « stratégie de tests »
2. 🔍 **Explorer** l'application (Playwright MCP)
3. 📦 **Générer** documentation + présentation
4. ⚖️ **Comparer** les résultats

</div><div>

### À la clé
- Un skill **réutilisable**
- Une liste de fonctionnalités **priorisée**
- Une stratégie de tests **livrable**

</div></div>

---

# ⏱️Programme (30 min)

| Étape | Contenu | Temps |
|:-----:|---------|------:|
| 0 | Accueil & prérequis | 3 min |
| 1 | Création du skill | 9 min |
| 2 | Tests exploratoires | 8 min |
| 3 | Génération des livrables | 6 min |
| 4 | Comparaison & débrief | 4 min |
   ![bg right 80%](image/image3.png)

---

# ✅ Prérequis

- 🤖 Assistant IA compatible **skills**
- 🎭 **MCP Playwright** activé
- 📁 Dossier de travail `vibe-testing/`
- 🌐 URL cible : `https://sample-app-web.robertosalas10.workers.dev/` *(ou votre application)*

> Un souci ? Mettez-vous en **binôme**, on ne perd pas de temps.

---

<!-- _class: accent -->

# 1️⃣ Créer son skill

### De squelette quasi vide à assistant QA lead
<img class="floating-image" src="image/image4.png" alt="Image flottante">

---

# 🧩 Anatomie d'un skill

```markdown
---
name: test-strategy
description: Quand utiliser ce skill ?
---
# Skill : Stratégie de tests
## Rôle              → qui est l'IA ?
## Entrées attendues → de quoi a-t-elle besoin ?
## Méthode           → quelles étapes ?
## Règles            → quelles limites ?
## Format de sortie  → quels fichiers ?
```

**Skill = Rôle + Méthode + Règles + Format de sortie**

---

# ✍️ À vous : compléter et personnaliser

<div class="cols"><div>

### Compléter
- `description` (déclencheur)
- Rôle : QA 
- Méthode en 6 étapes
- Format de sortie

</div><div>

### Personnaliser (≥ 2)
- Standard : ISTQB, WCAG, RGPD
- Règle de priorisation métier
- Colonne « Automatisable ? »
- Section « Données de test »

</div></div>

📘 *Cahier participant — Étape 1* · ✅ **Plus aucun TODO**

---

<!-- _class: accent -->

# 2️⃣ Tests exploratoires

### Playwright MCP : l'IA observe l'application réelle
<img class="floating-image" src="image/image4.png" alt="Image flottante">

---

# 🔍 Exploration → Spécification

```text
Application : https://sample-app-web.robertosalas10.workers.dev/
Étape A : explore avec le MCP Playwright
puis génère ./livrables/specification.md
```

<span class="pill">navigate</span><span class="pill">snapshot</span><span class="pill">click</span><span class="pill">type</span><span class="pill">screenshot</span>

- 👀 Observez les **outils appelés**
- 📍 Chaque constat est **sourcé** (page/URL)
- ⚠️ Repérez les zones **non explorées**

---

# 📋 Fonctionnalités → Priorisation

<div class="cols"><div>

### B · Lister
`fonctionnalites.md`
`ID | Fonctionnalité | Écran | Description`

</div><div>

### C · Prioriser
`priorisation.md`
`P1 / P2 / P3` + justification métier

</div></div>

**Priorité = criticité métier × probabilité de défaut × impact utilisateur**

> 🧠 Relecture critique : oubli ? invention ? priorité défendable ?

---

<!-- _class: accent -->

# 3️⃣ Générer les livrables

### Un contenu, deux formats
<img class="floating-image" src="image/image4.png" alt="Image flottante">

---

# 📦 Documentation + Présentation

| | 📄 Documentation | 🖥️ Présentation |
|---|---|---|
| Fichier | `strategie_de_tests.md` | `strategie_de_tests_slides.md` |
| Public | Équipe projet | Comité de pilotage |
| Objectif | Précision | Décision |
| Format | Markdown | Marp (≈ 10 slides) |

💡 **Améliorez le skill, pas seulement le prompt**, puis régénérez.

---

<!-- _class: accent -->

# 4️⃣ Comparer les résultats

### Même méthode, résultats différents : pourquoi ?
<img class="floating-image" src="image/image4.png" alt="Image flottante">

---

# ⚖️ Grille de comparaison

| Critère | Moi | Binôme / Réf. |
|---------|:---:|:-------------:|
| Nb de fonctionnalités | | |
| Fonctionnalités uniques | | |
| Nb de P1 & justification | | |
| Clarté du document | | |
| Qualité des slides | | |
| Erreurs / inventions | | |

---

# 💬 Débrief

1. Différences dues au **skill** ou à **l'IA** ?
2. Quelle **règle** a le plus amélioré le résultat ?
3. Comment rendre la sortie **reproductible** ?
4. Quelles décisions restent **humaines** ?

---

# 🧭 Bonnes pratiques

- ✅ Skill = **rôle + méthode + règles + format**
- ✅ **Traçabilité** de chaque fonctionnalité
- ✅ **Itérer sur le skill**
- ✅ L'IA propose, **le testeur décide**
- ⚠️ Jamais de données réelles ou sensibles

---

# 🚀 Pour aller plus loin

- 🎭 Skill de **génération de scripts Playwright** à partir des P1
- ♿ Sections **accessibilité** et **performance**
- 🔗 Export vers **Jira / Xray / Azure DevOps**
- 👥 Partager et **versionner** le skill en équipe

---

<!-- _class: lead -->
<!-- _paginate: false -->

# Merci ! 🙌

### Repartez avec votre skill — et améliorez-le

*Questions · Feedback · Prochaine étape*
