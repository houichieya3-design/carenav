# CareNav

Projet collaboratif d'équipe hébergé sur GitHub : `https://github.com/houichieya3-design/carenav`

---

## Comprendre Git et GitHub en 30 secondes

Si vous n'avez jamais utilisé Git ou GitHub, voici les 4 mots essentiels à connaître :
* **Git** : le logiciel installé sur votre ordinateur qui sauvegarde l'historique de vos modifications.
* **GitHub** : le site web (dans le cloud) qui rassemble le travail des 5 membres de l'équipe.
* **Branche (`branch`)** : votre espace de travail personnel pour coder votre partie sans casser le code des autres.
* **Pull Request (`PR`)** : la demande que vous envoyez sur GitHub pour que la cheffe de projet (`@houichieya3-design`) vérifie et valide votre travail avant de l'ajouter au projet principal (`main`).

---

## Règles de fonctionnement de l'équipe

1. **Ne jamais envoyer de modifications directement sur `main`** (la branche principale `main` est protégée).
2. **Une tâche = une branche dédiée** (`git checkout -b nom-de-la-tache`).
3. **Toute modification passe par une Pull Request (PR)** sur GitHub.
4. **Validation obligatoire :** aucun membre ne clique sur *Approve* ou *Merge* — seule `@houichieya3-design` relit, approuve et fusionne dans `main`.

---

## Guide pas à pas pour les membres de l'équipe

### Étape 1 : Installation initiale (à faire une seule fois)

1. ** accepter l'invitation GitHub :**
   *  ouvrez `https://github.com/houichieya3-design/carenav` en étant connecté(e) et cliquez sur le bouton **Accept invitation** tout en haut.
2. **Installer Git sur votre ordinateur :**
   * Téléchargez et installez Git depuis [git-scm.com](https://git-scm.com) (laissez toutes les options par défaut pendant l'installation).
3. **Ouvrir un terminal :**
   * Sous **Windows** : faites un clic droit dans le dossier où vous voulez mettre le projet > **Ouvrir dans le Terminal** (ou ouvrez le terminal intégré dans **VS Code** avec `Ctrl + ù` / menu *Terminal > New Terminal*).
4. **Configurer votre identité Git** (tapez ces 2 lignes en remplaçant par votre nom et l'adresse e-mail de votre compte GitHub) :
   ```bash
   git config --global user.name "Votre Prenom Nom"
   git config --global user.email "votre.email@exemple.com"
