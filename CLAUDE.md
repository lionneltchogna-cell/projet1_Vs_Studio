# Instructions du projet

## Règles

### 1. Appuie-toi sur SPEC.md pour toutes tes décisions
[SPEC.md](SPEC.md) est la source de vérité du projet (application web de suivi de candidatures pour étudiants).
- Lis `SPEC.md` avant toute tâche de conception, de code ou de modification.
- N'implémente que ce que la spec décrit : 3 écrans, 4 entités (Étudiant, Candidature, Document, Offre), statuts envoyée / relancée / entretien / refusée / acceptée.
- Respecte strictement la section « Hors périmètre (version 1) » et ne commence pas « Prévu plus tard » sans demande explicite.
- Chaque étudiant ne voit que ses propres données.
- Si une demande contredit la spec ou si la spec ne tranche pas, signale-le et demande avant d'agir.
- Utilise le vocabulaire de la spec dans le code, l'interface et la documentation.

### 2. Uniquement HTML, CSS et JavaScript, sans framework et sans rien à installer
- HTML, CSS et JavaScript « vanilla » uniquement.
- Aucun framework ni bibliothèque (pas de React, Vue, Bootstrap, Tailwind, jQuery…), aucun CDN.
- Rien à installer : pas de npm, pas de `package.json`, pas de bundler, pas de serveur ni de base de données.
- L'application doit s'ouvrir directement dans un navigateur (ouvrir `index.html`).
- Les données sont donc stockées dans le navigateur (`localStorage`).
- Site responsive, utilisable sur téléphone.

### 3. À chaque demande, ajoute mon prompt à la fin de PROMPTS.md avec la date
- À chaque demande de l'utilisateur, ajoute son prompt **tel quel** à la fin de [PROMPTS.md](PROMPTS.md), avec la date (format `AAAA-MM-JJ`).
- Crée le fichier s'il n'existe pas. N'efface ni ne modifie jamais les entrées existantes.
- Format d'une entrée :

  ```markdown
  ## AAAA-MM-JJ
  <prompt de l'utilisateur, recopié sans modification>
  ```
