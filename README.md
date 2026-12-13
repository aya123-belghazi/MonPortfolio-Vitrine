# MonPortfolio — Générateur de portfolios en ligne

> Application web qui permet de **créer, consulter, modifier et supprimer des portfolios** en ligne, sans compétence technique.
> Projet pratique de fin de module d'apprentissage de **PHP**, réalisé en **2025**.

🔒 **Le code source est privé.** Ce dépôt présente le projet (fonctionnalités, technologies, captures d'écran). Une démonstration ou un accès au code peut être organisé sur demande : voir la section [Contact](#contact).

---

## Aperçu

MonPortfolio est une plateforme où chaque utilisateur peut présenter son profil, ses compétences et ses projets en remplissant simplement un formulaire. Les portfolios sont enregistrés dans une base de données **MySQL**, affichés dans une liste, consultables en détail et exportables en PDF.

L'objectif pédagogique du projet : comprendre comment **relier PHP à une base de données MySQL**, avec des **relations entre les tables**, une authentification et un CRUD complet.

## Captures d'écran

<table>
  <tr>
    <td><img src="screenshots/01-accueil.png" alt="Page d'accueil" width="400"></td>
    <td><img src="screenshots/02-connexion.png" alt="Page de connexion" width="400"></td>
  </tr>
  <tr>
    <td align="center">Accueil</td>
    <td align="center">Connexion</td>
  </tr>
  <tr>
    <td><img src="screenshots/03-creer-portfolio.png" alt="Formulaire de création" width="400"></td>
    <td><img src="screenshots/04-creer-portfolio-suite.png" alt="Projets et contacts du formulaire" width="400"></td>
  </tr>
  <tr>
    <td align="center">Création d'un portfolio</td>
    <td align="center">Projets, contact et envoi</td>
  </tr>
  <tr>
    <td><img src="screenshots/05-liste-portfolios.png" alt="Liste des portfolios" width="400"></td>
    <td><img src="screenshots/06-detail-portfolio.png" alt="Détail d'un portfolio" width="400"></td>
  </tr>
  <tr>
    <td align="center">Liste des portfolios</td>
    <td align="center">Détail d'un portfolio</td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="screenshots/07-detail-contact-pdf.png" alt="Contact et export PDF" width="400"><br>Contact, modification et export PDF</td>
  </tr>
</table>

> Les données personnelles visibles dans la démonstration (noms, adresses e-mail) ont été masquées.

## Fonctionnalités

### 🔐 Authentification
- Inscription et connexion par nom d'utilisateur et mot de passe
- Lien « Mot de passe oublié »
- Bouton de déconnexion et menu **Actions** (créer, afficher)

### 📝 Création d'un portfolio
- Formulaire guidé : nom complet, **image de profil** (JPG, PNG, GIF), titre d'emploi, à propos, compétences
- **Ajout de projets** avec description
- Coordonnées : e-mail de contact, LinkedIn et GitHub

### 🗂️ Gestion des portfolios (CRUD)
- **Liste** des portfolios sous forme de cartes (photo, titre, compétences, description)
- **Consultation détaillée** : à propos, compétences et contact
- **Modification** d'un portfolio existant
- **Suppression** d'un portfolio

### 📄 Export
- **Impression et enregistrement en PDF** du portfolio

### 🎨 Interface
- Page d'accueil avec accroche et bouton « Créer mon portfolio »
- Bouton de bascule de thème

## Technologies

| Domaine | Technologies |
|---|---|
| Back-end | PHP |
| Base de données | MySQL (avec relations entre les tables) |
| Front-end | HTML, CSS |

## Ce que ce projet m'a permis de pratiquer

- Relier **PHP** à une base de données **MySQL**
- Concevoir des tables avec des **relations**
- Mettre en place une **authentification** et la gestion de sessions
- Développer un **CRUD** complet (créer, lire, modifier, supprimer)
- Gérer l'**envoi de fichiers** (image de profil)

## Contact

**BELGHAZI Aya** — Développeuse Full Stack

- LinkedIn : [linkedin.com/in/aya-belghazi](https://linkedin.com/in/aya-belghazi/)
- E-mail : ayabelghazi263@gmail.com

---

© 2026 — Tous droits réservés. Le contenu de ce dépôt (textes et images) ne peut pas être réutilisé sans autorisation.