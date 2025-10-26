# Le Hub des Prospectus - Blog Statique

## Description

Ceci est un blog statique épuré, réactif et optimisé pour le SEO, construit avec du HTML et du CSS purs. Le blog sert de hub de contenu pour le site web principal, [cataloguethisweek.com](https://cataloguethisweek.com/), fournissant des analyses techniques, des stratégies d'achat intelligentes et des guides approfondis sur les prospectus de supermarchés du monde entier.

Le projet est conçu pour être léger, rapide et facile à maintenir, sans aucune dépendance à JavaScript ou à des frameworks externes. Le thème actuel est **"Tech / Futuristic"** avec un ton **"Tech / Futuristic"**, et le contenu est rédigé en **français**.

## Fonctionnalités

-   **Entièrement Réactif:** Conception "mobile-first" qui s'affiche parfaitement sur tous les appareils.
-   **Thème Tech / Futuristic:** Un design sombre et moderne avec une palette de couleurs contrastées, la police 'Fira Code', et des éléments d'interface high-tech pour créer une expérience utilisateur immersive.
-   **Optimisé pour le SEO:** Utilise des balises HTML sémantiques (`<article>`, `<nav>`, `<aside>`), une structure de titres appropriée et des balises méta uniques pour chaque page afin d'assurer une haute visibilité sur les moteurs de recherche.
-   **HTML & CSS Purs:** Pas de JavaScript, garantissant des temps de chargement rapides et une simplicité de maintenance.
-   **Interface Utilisateur Cohérente:** Un en-tête, une mise en page et un pied de page unifiés sur toutes les pages pour une expérience utilisateur professionnelle et technique.

## Structure des Fichiers

-   `index.html`: La page d'accueil principale du blog.
-   `styles.css`: Un seul fichier CSS contenant tous les styles pour l'ensemble du site.
-   `offers.html`: Une sous-page offrant un aperçu des flux de données d'offres disponibles sur le site principal.
-   `about.html`: Une sous-page détaillant la mission du Hub des Prospectus.
-   `contact.html`: Une sous-page avec les informations de contact.
-   `*.html` (par exemple, `ca-walmart-flyer.html`): Pages d'articles individuelles. Chaque page est un fichier HTML autonome.

## Comment Ajouter un Nouvel Article

1.  **Créer un Nouveau Fichier HTML:** Dupliquez un fichier d'article existant (par exemple, `ca-walmart-flyer.html`) pour l'utiliser comme modèle. Nommez-le de manière descriptive en utilisant le format `pays-marque-sujet.html`.
2.  **Mettre à Jour les Métadonnées:** Dans la section `<head>`, modifiez le `<title>`, la `<meta name="description">` et les `<meta name="keywords">` en français pour refléter le contenu du nouvel article.
3.  **Mettre à Jour l'En-tête de l'Article:** Changez le titre `<h1>` et le paragraphe `.article-meta` (date de publication, lien de catégorie).
4.  **Rédiger le Contenu:** Remplacez le contenu dans la `div .article-content` par votre nouvel article en français. Utilisez les balises `<h2>`, `<h3>`, `<p>`, `<ul>`, et `<ol>` pour une structure appropriée.
5.  **Mettre à Jour l'Appel à l'Action (CTA):** Modifiez le lien et le texte dans la section `.cta-section` pour pointer vers la page pertinente sur cataloguethisweek.com.
6.  **Mettre à Jour les Barres Latérales:** Pour améliorer le maillage interne, ouvrez toutes les autres pages d'articles et ajoutez un lien vers votre nouvel article dans le widget "Analyses Connexes" de la barre latérale `<aside>`.
7.  **Lier depuis la Page d'Accueil:** Ouvrez `index.html` et ajoutez un nouveau bloc `<article class="article-card">` dans la section `.articles-grid`, en le liant à votre nouveau fichier HTML. N'oubliez pas de mettre à jour le titre (en français) et l'extrait.
