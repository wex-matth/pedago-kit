# Guide de Démarrage Formateur : Installer et Utiliser Pedago-Kit

**Pedago-Kit** suit le standard ouvert **Agent Skills**. Il est directement compatible avec les trois principaux assistants IA utilisés en France : **Mistral (Vibe Work)**, **Claude** et **ChatGPT**.

---

## Principe de base : 1 Projet IA = 1 Formation

Pour chaque nouvelle formation que vous concevez, créez un **Projet dédié** dans votre application IA. Ce Projet regroupe :
1. **Le Skill & le kit (`pedago-master` + fichiers `KIT-*`)** : le moteur méthodologique, les 6 référentiels et les 12 modèles vierges.
2. **Vos livrables validés (`PROD-*`)** : les documents générés au fil des 10 étapes, qui assurent la mémoire de votre formation d'une étape à l'autre.

---

## Installation en 3 minutes selon votre plateforme

### Option A : Sur Mistral Vibe Work (chat.mistral.ai)
Mistral prend en charge nativement l'import complet d'un dossier **Agent Skill** :

1. **Télécharger le Skill :**
   - Téléchargez et décompressez le dossier complet `pedago-master/` (qui contient `SKILL.md` ainsi que les sous-dossiers remplis `references/` et `assets/`).
2. **Importer le Skill dans Mistral :**
   - Allez dans **Context > Skills** et importez directement le dossier **`pedago-master/`** (les sous-dossiers `references/` et `assets/` et leurs 18 fichiers `KIT-*` sont reconnus automatiquement).
3. **Lancer votre formation :**
   - Créez un **Projet** dédié à votre formation, ouvrez une discussion et tapez : **`@pedago-master statut`**.

### Option B : Sur Claude (claude.ai)
Claude prend en charge nativement les **Projets** et le format **Agent Skills** :

1. **Importer le Skill (au niveau du compte) :**
   - Allez dans **Paramètres > Fonctionnalités > Skills** et importez le dossier `pedago-master/` (ou l'archive `pedago-master.zip`).
2. **Créer le Projet de formation :**
   - Cliquez sur **Projets** > **Nouveau projet** (ex. : *Formation Management 2026*).
   - Si vous n'utilisez pas les Skills globaux, copiez le contenu de `pedago-master/SKILL.md` dans les *Instructions du projet* et glissez les 18 fichiers `KIT-*` dans les *Connaissances du projet*.
3. **Démarrer :** Ouvrez une discussion dans le projet et tapez **`statut`**.

### Option C : Sur ChatGPT (chatgpt.com)
1. Cliquez sur **Projets** (barre latérale gauche) > **Nouveau projet**.
2. Cliquez sur **Ajouter des fichiers** et importez les 18 fichiers `KIT-*` des dossiers `pedago-master/references/` et `pedago-master/assets/`.
3. Cliquez sur **Ajouter des instructions** et collez l'intégralité du fichier `pedago-master/SKILL.md` (en retirant les 4 premières lignes `--- ... ---`).
4. Lancez votre première discussion en tapant **`statut`**.

---

## Comment travailler au quotidien (La boucle en 3 gestes)

À chaque étape (de 1 à 10), l'assistant travaille selon le même rituel :

1. **Co-conception (Vous restez aux commandes) :** L'IA vous pose des questions ou vous soumet plusieurs pistes. Vous validez, modifiez ou imposez vos choix.
2. **Génération du livrable :** Une fois vos choix validés, l'IA génère un document propre dans le panneau latéral (**Canvas** sur Mistral et ChatGPT, **Artefact** sur Claude).
3. **Verrouillage de l'étape :**
   - Téléchargez le livrable généré sous le nom exact indiqué (ex. `PROD-01-cadrage.md`) ainsi que la mise à jour de `PROD-00-etat-projet.md`.
   - **Glissez ces fichiers dans les connaissances de votre Projet IA** (en remplaçant l'ancien `PROD-00-etat-projet.md`).
   - Tapez **`suivant`** dans le chat pour passer à l'étape d'après.

---

## Aide-mémoire des commandes rapides

- `statut` : Vérifie que les 18 fichiers du kit sont bien chargés, affiche l'avancement et propose la prochaine étape.
- `etape 1` à `etape 10` : Lance directement l'étape souhaitée.
- `suivant` : Passe automatiquement à l'étape suivante une fois le livrable précédent ajouté au Projet.
- `fiche formation` : Compile les livrables `PROD-01` à `PROD-10` dans la Fiche Formation finale (`PROD-11`).