# Awesome Free Seller Tools

[English](README.md) | [简体中文](README.zh-CN.md) | **Français** | [Deutsch](README.de.md)

Outils gratuits pour vendeurs indépendants et opérateurs e-commerce transfrontaliers : paliers gratuits vérifiés, limites strictes, notes de workflow concrètes et les pièges rencontrés quand on fait tourner une petite boutique.

Compilé par [IndieSellerStack](https://indiesellerstack.com). Cette liste se concentre sur des outils capables de couvrir une vitrine ou une landing page, des funnels et e-mails, le print-on-demand, les données de marché, l’analytics et le travail SEO avec un budget logiciel de $0. « Gratuit » signifie ici un palier logiciel à $0, pas un coût total de $0 — domaines, hébergement, livraison, frais de paiement, publicité et dépassements restent de l’argent réel. Utile que vous utilisiez Shopify, WooCommerce ou une vitrine statique.

## Comment lire cette liste

- Chaque fiche indique la date de vérification des limites dans les tarifs ou la documentation de l’éditeur. Les quotas peuvent changer, pensez à les vérifier avant de vous engager.
- **Le statut pratique est explicite.** « Early testing » (tests précoces) signifie qu’un compte gratuit a été ouvert mais qu’un workflow de bout en bout n’est pas terminé. « Untested by us » (non testé par nous) signifie que les limites viennent uniquement de la documentation officielle — aucune affirmation pratique. Pas de notes, d’estimations de revenus ni de volumes inventés.
- `†` marque un lien affilié ; la divulgation sur une seule ligne figure en petits caractères en bas.

## Sommaire

- [Automatisation & opérations](#automatisation--opérations)
- [Vitrine, funnels & e-mail](#vitrine-funnels--e-mail)
- [Print-on-demand](#print-on-demand)
- [Données produit & marché](#données-produit--marché)
- [Analytics & performance de recherche](#analytics--performance-de-recherche)
- [SEO & recherche de mots-clés](#seo--recherche-de-mots-clés)
- [Infrastructure gratuite & back-office](#infrastructure-gratuite--back-office)
- [Contribuer](#contribuer)
- [Licence](#licence)

## Automatisation & opérations

### Make †

**Ce qu’il fait :** automatisation visuelle no-code sur plus de 3 500 applications. Flux vendeur typiques : nouvelle commande → Google Sheets, checkout abandonné → e-mail, soumission de formulaire → CRM/notification.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** $0 : 1 000 crédits/mois (1 opération de module standard = 1 crédit ; certains modules IA coûtent plus), max 2 scénarios actifs, intervalle minimum de 15 minutes entre les exécutions planifiées, durée max d’un scénario 5 minutes, taille de fichier max 5 Mo, transfert de données 512 Mo, rétention des journaux d’exécution 7 jours, pas d’accès à l’API Make. [Tarifs](https://www.make.com/en/pricing) officiels · [guide des crédits](https://help.make.com/credits-and-operations).

**Convient / à éviter :** convient pour 1–2 flux simples planifiés ou déclenchés à faible volume. À éviter si vous avez besoin de sondages sous 15 minutes, de plus de 2 scénarios actifs, d’un accès API ou de boucles lourdes sur le gratuit — n8n auto-hébergé ou un palier payant convient mieux.

**Note de workflow :** commencez par un déclencheur (nouvelle commande ou « rechercher des lignes » planifié), ajoutez un Router juste après pour écarter les enregistrements sans SKU ou pays de livraison, puis ajoutez les lignes propres à Google Sheets. Un scénario par tâche et un mappage explicite des champs.

**Piège :** les crédits sont facturés par exécution de module, pas par scénario : un flux à 6 modules toutes les 15 minutes fait 576 exécutions de module/jour, donc 1 000 crédits durent moins de 2 jours. L’intervalle minimum de 15 minutes exclut aussi les alertes de commande urgentes sur le gratuit.

**Pratique :** Early testing — compte gratuit ouvert en déc. 2026 ; workflows vendeur de bout en bout encore en cours ([premières observations](https://indiesellerstack.com/reviews/make/)).

**Liens :** [Tarifs officiels](https://www.make.com/en/pricing) · [Guide des crédits](https://help.make.com/credits-and-operations) · [Lien court affilié](https://go.indiesellerstack.com/make?src=github-fr)†

### n8n (auto-hébergé, non affilié)

**Ce qu’il fait :** automatisation de workflows auto-hébergée avec nœuds visuels, nœuds de code, webhooks, déclencheurs cron et intégrations HTTP/base de données.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** Community Edition gratuite, auto-hébergée, sans quota d’exécution imposé par l’éditeur — vous payez le serveur et votre temps de maintenance. La Sustainable Use License autorise un usage gratuit interne à l’entreprise, personnel ou non commercial ; revendre n8n ou l’héberger en tant que service pour d’autres n’est pas autorisé. La Community Edition omet SSO, environments, external secrets, external binary storage, log streaming, multi-main mode, team projects et Git version control (le queue mode est inclus). [Tarifs](https://n8n.io/pricing/) officiels · [licence](https://docs.n8n.io/sustainable-use-license/) · [fonctionnalités Community](https://docs.n8n.io/deploy/host-n8n/community-edition-features).

**Convient / à éviter :** convient aux vendeurs techniques qui ont besoin de plus de 2 workflows, de planifications à la minute ou de logique HTTP personnalisée, et qui peuvent maintenir un VPS. À éviter si vous voulez un service managé, avez besoin de SSO/partage d’équipe, ou ne pouvez pas assumer mises à jour, sauvegardes et sécurité des webhooks.

**Note de workflow :** faites tourner n8n derrière un reverse proxy HTTPS, persistez dans Postgres (ou SQLite pour les petits setups), sauvegardez la clé de chiffrement et les exports de workflows, et gardez les identifiants dans le credential store de n8n plutôt que dans des en-têtes codés en dur. Utilisez des workflows d’erreur et des réglages de retry sur chaque déclencheur webhook/cron.

**Piège :** « gratuit » reporte le coût sur l’exploitation : mises à jour, sauvegardes, TLS et alerting sont à votre charge. La licence interdit de proposer n8n en service hébergé, et les fonctions Community manquantes (SSO, external secrets, log streaming) deviennent bloquantes dès qu’une équipe ou un audit de conformité s’ajoute.

**Pratique :** Untested by us — tarifs, licence et documentation officiels vérifiés le 2026-12-26.

**Liens :** [Tarifs officiels](https://n8n.io/pricing/) · [Fonctionnalités Community](https://docs.n8n.io/deploy/host-n8n/community-edition-features) · [Licence](https://docs.n8n.io/sustainable-use-license/)

### Order Check (non affilié)

**Ce qu’il fait :** Compare les commandes et les expéditions par numéro de commande et par SKU dans le navigateur. Additionne les envois partiels et signale les lignes manquantes et les écarts de quantité.

**Palier gratuit & limites strictes (vérifié 2026-12-27) :** Gratuit sans compte. Un fichier CSV ou TSV en UTF-8 de chaque côté, limité à 5 Mo, 25 000 lignes de données et 150 colonnes. Quantités entières de 0 à 999 999 999.

**Convient / à éviter :** Utile pour vérifier un lot de commandes. À éviter pour la synchronisation en temps réel ou la suppression automatique des doublons.

**Note de workflow :** Gardez les numéros de commande au format texte pour conserver les zéros initiaux. Sélectionnez **To review**, puis **Lines** pour retrouver les lignes sources.

**Piège :** Deux lignes identiques de deux unités comptent pour quatre. Vérifiez les bons de livraison avant de supprimer une ligne.

**Pratique :** Live use par le développeur de l’outil avec des fichiers fictifs. Malgré un total de huit unités de chaque côté, il manquait une unité à la commande `001` et la commande `1` en avait une de trop.

**Liens :** [Limites d’importation](https://github.com/Lz020316/order-check#compare-your-own-files) · [Exemple de 40 unités](https://lz020316.github.io/order-check/#sample)

## Vitrine, funnels & e-mail

### Systeme.io †

**Ce qu’il fait :** constructeur de funnels tout-en-un avec landing pages, campagnes e-mail, règles d’automatisation, checkout, blog et cours.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** $0 à vie, sans carte bancaire : jusqu’à 2 000 contacts, 3 funnels de vente, 1 règle d’automatisation, 1 campagne e-mail, 1 domaine personnalisé, 1 blog, 1 cours, 1 programme d’affiliation, 500 étudiants, envois d’e-mails illimités, 0 % de frais de transaction plateforme. [Tarifs](https://systeme.io/pricing) officiels. Startup coûte $17/mois pour 5 000 contacts, 10 funnels et 5 cours.

**Convient / à éviter :** convient à un vendeur solo qui valide un lead magnet ou un funnel produit avec une séquence de suivi simple. À éviter si vous avez besoin de plusieurs règles d’automatisation ou campagnes e-mail actives, de plus de 3 funnels, ou de plus de 2 000 contacts sans passer au payant.

**Note de workflow :** gardez un funnel pour le lead magnet et une règle d’automatisation qui tague le contact et envoie l’e-mail de livraison. Ajoutez votre domaine personnalisé, terminez la vérification domaine/DNS et envoyez un test seed avant d’importer une liste.

**Piège :** les limites sont des plafonds durs, pas de simples avertissements : 1 règle d’automatisation, 1 campagne e-mail, 1 domaine personnalisé, 3 funnels. « E-mails illimités » est une limite d’envoi, pas une garantie de boîte de réception — des domaines non authentifiés et des listes sales nuisent toujours à la délivrabilité.

**Pratique :** Early testing — compte gratuit ouvert en déc. 2026 ; séquence funnel/e-mail encore en cours ([premières observations](https://indiesellerstack.com/reviews/systeme-io/)).

**Liens :** [Tarifs officiels](https://systeme.io/pricing) · [Lien court affilié](https://go.indiesellerstack.com/systeme-io?src=github-fr)†

### Astro + Cloudflare Pages (non affilié)

**Ce qu’il fait :** générateur de site static-first (Astro) plus hébergement statique piloté par Git (Cloudflare Pages) pour landing pages, blogs, docs et pages catalogue/SEO.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** Astro est sous licence MIT et gratuit ([licence](https://github.com/withastro/astro/blob/main/LICENSE)). Cloudflare Pages Free : sites, sièges, requêtes statiques et bande passante illimités ; 500 builds/mois par compte (1 build concurrent, timeout de 20 minutes), 20 000 fichiers par site, taille max 25 MiB par fichier, 100 domaines personnalisés par projet. Les requêtes d’assets statiques sont gratuites et illimitées ; les Pages Functions comptent sur Workers Free (100 000 requêtes/jour, 10 ms CPU). [Limites](https://developers.cloudflare.com/pages/platform/limits/) officielles · [tarifs Functions](https://developers.cloudflare.com/pages/functions/pricing/).

**Convient / à éviter :** convient aux vendeurs techniques qui veulent des pages SEO statiques rapides et des déploiements via Git. À éviter si vous avez besoin d’un éditeur visuel clic, d’un site de plus de 20 000 fichiers ou d’assets individuels de plus de 25 MiB (déplacez les gros médias vers R2 ou un hébergeur d’images).

**Note de workflow :** connectez le dépôt avec la commande de build `npm run build` et le dossier de sortie `dist` ; définissez le domaine personnalisé ; utilisez `_headers` pour le cache statique ; regroupez les commits de contenu pour rester sous 500 builds/mois ; gardez les images sous 25 MiB.

**Piège :** 500 builds/mois et un build concurrent s’appliquent à tout le compte, donc « build à chaque push » épuise vite le quota. Les requêtes statiques sont illimitées, mais les Pages Functions sont bornées par Workers Free : 100k/jour et 10 ms CPU.

**Pratique :** Untested by us — docs et licence officielles vérifiées le 2026-12-26.

**Liens :** [Licence Astro](https://github.com/withastro/astro/blob/main/LICENSE) · [Limites Pages](https://developers.cloudflare.com/pages/platform/limits/) · [Tarifs Pages Functions](https://developers.cloudflare.com/pages/functions/pricing/)

## Print-on-demand

### Printful †

**Ce qu’il fait :** production et fulfillment en print-on-demand avec intégrations boutique, Design Maker et générateur de mockups.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** $0/mois, aucun frais mensuel pour créer des produits ou connecter une boutique ; vous payez par commande le coût de base du produit et le fulfillment/livraison. Le plan gratuit inclut 635 produits personnalisés, production interne avec contrôles qualité automatiques, boutiques illimitées, 10 Quick Stores, Design Maker et Mockup Generator gratuits, et 20+ intégrations plateformes/marketplaces e-commerce. Growth coûte $24,99/mois et devient gratuit à $12K/an de ventes, avec jusqu’à 33 % de réduction sur les prix produits. [Tarifs](https://www.printful.com/pricing) officiels.

**Convient / à éviter :** convient aux vendeurs qui testent le POD sans stock ni frais mensuels de plateforme, avec un petit catalogue. À éviter si vous avez besoin de prix unitaires plus bas en volume sans plan, ou si votre marché principal exige d’abord un setup impression/livraison validé par un échantillon.

**Note de workflow :** calculez la marge par SKU avant publication : prix de vente − coût de base du produit − livraison vers la destination − frais de paiement − taxes. Connectez d’abord une boutique, synchronisez les variantes et utilisez le Mockup Generator gratuit pour les images de listing.

**Piège :** le compte est gratuit, les commandes non. Coût de base plus livraison peut effacer la marge sur les articles à petit prix, et le plan gratuit n’inclut pas les réductions produits Growth. « Boutiques illimitées » est distinct du plafond de 10 Quick Stores — commandez un échantillon avant de passer à l’échelle.

**Pratique :** Early testing — compte gratuit ouvert en déc. 2026 ; commande d’échantillon et marge réelle encore en cours ([premières observations](https://indiesellerstack.com/reviews/printful/)).

**Liens :** [Tarifs officiels](https://www.printful.com/pricing) · [Lien court affilié](https://go.indiesellerstack.com/printful?src=github-fr)†

## Données produit & marché

### Monid †

**Ce qu’il fait :** couche d’API de données à l’usage pour agents IA (MCP, Skill, CLI ou REST), avec des endpoints pour les données sociales (Reddit, TikTok, YouTube), la recherche de personnes/LinkedIn et d’autres sources.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** les nouveaux comptes démarrent avec $1 de crédit gratuit. Free Social API : 50 appels/heure, 200 appels/jour sur Reddit/TikTok/YouTube (réinitialisation à 00:00 UTC). Free People API : 30 appels gratuits/jour par endpoint, jusqu’à 600 personnes ; les appels échoués ne sont pas facturés. Plafond global de 300 appels/jour sur tous les outils gratuits. Les endpoints payants sont en pay-as-you-go par appel ou par résultat — ni abonnement ni contrat enterprise. [Docs tarifs](https://docs.monid.ai/guide/pricing.html) officiels · [Free Social API](https://monid.ai/lp/free-social-api) · [Free People API](https://monid.ai/lp/free-people-api).

**Convient / à éviter :** convient aux développeurs et workflows d’agents IA faisant de la recherche sociale légère, du scraping d’avis ou de la construction de listes de prospects avec un petit budget. À éviter si vous avez besoin d’un dashboard, d’un forfait mensuel fixe illimité ou d’un scraping haut volume prévisible.

**Note de workflow :** utilisez `monid discover` et `monid inspect` pour lire le prix de chaque endpoint avant de l’exécuter ; commencez par les endpoints `/free/...`, plafonnez les items par appel et stockez la clé API dans une variable d’environnement. Journalisez le `cost` réel renvoyé dans chaque réponse de run pour que le budget ne dérive pas.

**Piège :** « sans abonnement » n’est pas « gratuit » : le crédit de $1 s’épuise à mesure que les endpoints payants tournent, et le prix varie selon l’endpoint (par appel vs par résultat). Les appels gratuits s’arrêtent aux plafonds horaire/journalier, et une boucle de retry d’agent peut dépenser le crédit sans surveillance.

**Pratique :** Untested by us — pages officielles de tarifs et d’endpoints gratuits vérifiées le 2026-12-26.

**Liens :** [Docs tarifs](https://docs.monid.ai/guide/pricing.html) · [Free Social API](https://monid.ai/lp/free-social-api) · [Free People API](https://monid.ai/lp/free-people-api) · [Lien court affilié](https://go.indiesellerstack.com/monid?src=github-fr)†

## Analytics & performance de recherche

### Microsoft Clarity (non affilié)

**Ce qu’il fait :** heatmaps gratuites, enregistrements de sessions et métriques de dashboard ; la Data Export API tire des insights live agrégés dans vos propres scripts.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** gratuit à vie, sans limite de trafic sur le produit. Data Export API : 10 requêtes par projet et par jour ; données limitées aux 1–3 derniers jours (24/48/72 dernières heures) ; au maximum 3 dimensions par requête ; 1 000 lignes par réponse sans pagination ; horodatages UTC ; réponses 429 quand la limite quotidienne est dépassée. [Clarity](https://clarity.microsoft.com/) officiel · [docs Data Export API](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api).

**Convient / à éviter :** convient pour des vérifications rapides de funnel/UX et un petit snapshot quotidien de métriques. À éviter si vous avez besoin de backfill historique, de monitoring haute fréquence ou d’exports lignes par session via l’API.

**Note de workflow :** planifiez un pull étroit à heure UTC fixe chaque jour, stockez le JSON dans Google Sheets ou une base, et ne gardez que les dimensions que vous chartez vraiment (max 3). Utilisez le dashboard pour les données plus anciennes et les enregistrements détaillés.

**Piège :** nous avons rencontré la fenêtre de 1–3 jours en pratique : ratez un pull quotidien ou besoin des chiffres du mois dernier, et l’API ne peut pas les récupérer. Le plafond de 10 appels/jour et la limite de 1 000 lignes sans pagination imposent des requêtes étroites et planifiées — les boucles de retry ne font que brûler le quota.

**Pratique :** Live use — la limite API de 1–3 jours est un piège issu de nos propres exécutions.

**Liens :** [Clarity](https://clarity.microsoft.com/) · [Docs Data Export API](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api)

### Google Analytics 4 (non affilié)

**Ce qu’il fait :** analytics web/app gratuits avec reporting événements et e-commerce, plus Data API et export BigQuery.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** GA4 standard est gratuit. Data API v1 (propriété standard) : 200 000 core tokens/propriété/jour, 40 000 tokens/propriété/heure, 14 000 tokens/projet/propriété/heure, 10 requêtes concurrentes ; les quotas quotidiens se réinitialisent à minuit PST. Rétention : 2 ou 14 mois pour les données utilisateur et événements (les propriétés Large/XL sont limitées à 2 mois). Limites de collecte : 25 paramètres d’événement par événement, 25 propriétés utilisateur, 50 dimensions personnalisées et 50 métriques personnalisées au niveau événement, 10 dimensions personnalisées au niveau article, 30 événements clés. Échantillonnage Explore : 10M événements par requête ; les explorations non échantillonnées ne sont pas disponibles en standard. Export BigQuery quotidien : 1M événements/jour ; export streaming : illimité (stockage/requêtes BigQuery facturés séparément). [Analytics](https://marketingplatform.google.com/about/analytics/) officiel · [limites de fonctionnalités](https://support.google.com/analytics/answer/11202874?hl=en) · [quotas Data API](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas) · [rétention](https://support.google.com/analytics/answer/7667196?hl=en).

**Convient / à éviter :** convient aux boutiques qui ont besoin d’une base analytics à $0 avec événements e-commerce et liens Google Ads/Search Console. À éviter si vous avez besoin de plus de 14 mois de rétention utilisateur, d’explorations massives non échantillonnées ou de stockage brut d’événements à long terme dans GA lui-même.

**Note de workflow :** définissez une petite taxonomie d’événements (purchase, view_item, add_to_cart, begin_checkout) avec `value`, `currency` et `items` ; restez sous 25 paramètres d’événement ; vérifiez dans DebugView. Ajoutez l’export BigQuery si vous avez besoin de données au-delà de 14 mois.

**Piège :** la rétention standard s’arrête à 14 mois et Explore est plafonné à 10M événements par requête, sans explorations non échantillonnées. Le quota de 200k tokens/jour descend plus vite avec de larges plages de dates et des filtres à forte cardinalité — cachez ou pré-agrégez les rapports récurrents.

**Pratique :** Untested by us — docs et limites officiels vérifiés le 2026-12-26.

**Liens :** [Analytics](https://marketingplatform.google.com/about/analytics/) · [Limites de fonctionnalités](https://support.google.com/analytics/answer/11202874?hl=en) · [Quotas Data API](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas)

### Google Search Console (non affilié)

**Ce qu’il fait :** données de performance Google Search (requêtes, pages, pays, appareils), rapports d’indexation, sitemaps et inspection d’URL.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** gratuit. Search Analytics API : 1 200 QPM par site et par utilisateur ; au niveau projet 30 000 000 QPD et 40 000 QPM. URL Inspection API : 2 000 QPD et 600 QPM par site ; projet 10 000 000 QPD et 15 000 QPM. Autres ressources : 20 QPS / 200 QPM par utilisateur, 100 000 000 QPD par projet. Rétention des données : 16 mois ; en cas de dépassement de load quota, attendre 15 minutes ou simplifier les requêtes. [Rapport de performance](https://support.google.com/webmasters/answer/7576553?hl=en) officiel · [limites API](https://developers.google.com/webmaster-tools/limits) · [note des 16 mois](https://support.google.com/analytics/answer/10737381?hl=en).

**Convient / à éviter :** convient à toute boutique avec un site public — c’est la seule source first-party pour les requêtes et pages Google qui ont réellement généré des impressions. À éviter pour la recherche de volume ou l’alerting temps réel ; il montre vos propres données de requêtes, pas les volumes du marché.

**Note de workflow :** vérifiez une propriété Domain avec un enregistrement DNS TXT, soumettez le sitemap et exportez Search Analytics par lots quotidiens vers Sheets/BigQuery avec les dimensions date, query, page, country et device nécessaires. Gardez les pulls query+page étroits pour éviter le load quota.

**Piège :** 16 mois d’historique sont plus courts que beaucoup de vendeurs ne le pensent — exportez des snapshots quotidiens si vous voulez un historique plus long. Des pulls `query` + `page` larges sur beaucoup de jours peuvent déclencher le load quota, et toutes les données sont retardées plutôt que live.

**Pratique :** Untested by us — docs et limites API officiels vérifiés le 2026-12-26.

**Liens :** [Guide du rapport de performance](https://support.google.com/webmasters/answer/7576553?hl=en) · [Limites API](https://developers.google.com/webmaster-tools/limits)

## SEO & recherche de mots-clés

### Google Keyword Planner (non affilié)

**Ce qu’il fait :** idées de mots-clés, estimations de volume mensuel et prévisions d’enchères/concurrence dans Google Ads.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** outil sans coût intégré à Google Ads. Nécessite la création d’un compte Google Ads et des informations de facturation ; aucune campagne active ni dépense publicitaire requise. Les comptes sans dépense active voient typiquement de larges fourchettes de volume ; lancer une campagne débloque des estimations mensuelles plus détaillées. Les prévisions s’actualisent chaque jour sur les 7–10 derniers jours, ajustées de la saisonnalité. [Page Keyword Planner](https://business.google.com/us/ad-tools/keyword-planner/) officielle · [guide d’aide](https://support.google.com/google-ads/answer/7337243?hl=en).

**Convient / à éviter :** convient pour les premiers contrôles de demande, les idées de listings et le brainstorming de mots-clés pour articles de blog. À éviter si vous avez besoin de volumes de niche exacts, d’un accès programmatique en masse ou de prévisions saisonnières depuis un compte sans dépense.

**Note de workflow :** saisissez 2–3 termes seed plus l’URL de votre page produit, filtrez sur le pays/langue cible et notez les longues traînes prometteuses. Recoupez le volume directionnel avec Google Trends et vos propres impressions Search Console avant de rédiger des pages.

**Piège :** sans dépense active, les volumes sont de larges bandes — utiles pour la direction, pas pour des calculs de revenus. La création de compte demande des infos de facturation même si aucune dépense n’est requise, et des prévisions basées sur les 7–10 derniers jours peuvent tromper sur des produits saisonniers.

**Pratique :** Untested by us — pages Google Ads officielles vérifiées le 2026-12-26.

**Liens :** [Keyword Planner](https://business.google.com/us/ad-tools/keyword-planner/) · [Utiliser Keyword Planner](https://support.google.com/google-ads/answer/7337243?hl=en)

### Google Trends (non affilié)

**Ce qu’il fait :** intérêt de recherche relatif dans le temps, par région, avec requêtes associées et montantes.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** interface web gratuite. Comparez jusqu’à 8 groupes de termes à la fois et jusqu’à 50 termes par groupe. Les valeurs sont un index normalisé 0–100 basé sur un échantillon de recherches Google — pas des volumes absolus. Il n’y a pas d’API publique généralement disponible pour l’interface gratuite ; prévoyez des exports CSV manuels. [Aide Trends](https://support.google.com/trends/answer/4365533?hl=en) officielle · [aide comparaison](https://support.google.com/trends/answer/4359550?hl=en).

**Convient / à éviter :** convient pour les contrôles de saisonnalité et comparer deux ou trois termes produit entre marchés. À éviter si vous avez besoin de volumes de recherche exacts ou d’un reporting automatisé sans construire votre propre exportateur.

**Note de workflow :** comparez votre terme principal à un substitut et à un terme de catégorie sur une fenêtre de 5 ans dans le pays cible ; ouvrez les requêtes « Rising » pour des idées de contenu ; exportez le CSV mensuellement et combinez-le avec les fourchettes de Keyword Planner.

**Piège :** l’index 0–100 est relatif aux termes, au lieu et à la fenêtre choisis, donc « 100 » dans une comparaison n’est pas « 100 » dans une autre. Des filtres différents ne se comparent pas naïvement, et les termes à faible volume peuvent afficher « not enough data ».

**Pratique :** Untested by us — aide Trends officielle vérifiée le 2026-12-26.

**Liens :** [FAQ Trends](https://support.google.com/trends/answer/4365533?hl=en) · [Comparer des termes](https://support.google.com/trends/answer/4359550?hl=en)

### Ahrefs Webmaster Tools (non affilié)

**Ce qu’il fait :** audit de site, Site Explorer et Web Analytics gratuits pour les sites que vous vérifiez en tant que propriétaire.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** gratuit pour un nombre illimité de sites vérifiés : Site Audit 5 000 crédits de crawl/mois par projet vérifié (seules les pages HTML en statut 200 consomment des crédits) ; Site Explorer affiche jusqu’à 1 000 backlinks et 1 000 mots-clés à la fois ; Web Analytics jusqu’à 1M événements par projet ; AI Content Helper 1 document gratuit/mois. [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools) officiel.

**Convient / à éviter :** convient pour les contrôles SEO techniques et le suivi des backlinks de vos propres sites. À éviter si vous avez besoin de recherche concurrentielle à grande échelle, d’exports complets de backlinks ou de plus de 1 000 lignes à la fois.

**Note de workflow :** vérifiez le site une fois, lancez Site Audit mensuellement, exportez les problèmes à fort impact (liens cassés, meta manquants, chaînes de redirection) et gardez la liste de correctifs dans GitHub Issues ou Obsidian. Utilisez Site Explorer sur votre site vérifié pour trouver les pages avec des backlinks mais un trafic faible.

**Piège :** 5 000 crédits de crawl/mois ne couvrent que les pages HTML en statut 200, donc les gros sites demandent des audits section par section sur plusieurs mois. Site Explorer plafonne la visibilité à 1 000 backlinks/mots-clés à la fois — pas un export complet de données.

**Pratique :** Untested by us — page officielle vérifiée le 2026-12-26.

**Liens :** [Ahrefs Webmaster Tools](https://ahrefs.com/webmaster-tools)

### Ahrefs Free Keyword Generator (non affilié)

**Ce qu’il fait :** générateur gratuit d’idées de mots-clés pour Google, Bing, YouTube et Amazon avec estimations de volume mensuel.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** outil web gratuit ; la page officielle annonce « 100+ keyword ideas » par requête, avec estimations de volume mensuel local et global et métriques SEO. Prend en charge Google, Bing, YouTube et Amazon plus la sélection de localisation. Pas d’API gratuite pour cet outil ; la page ne publie pas de plafond quotidien de requêtes. [Free Keyword Generator](https://ahrefs.com/keyword-generator) officiel.

**Convient / à éviter :** convient pour une expansion rapide de mots-clés pour pages produit, articles de blog et titres Amazon/YouTube. À éviter si vous avez besoin de bases exhaustives, de suivi de positions ou de pulls automatisés.

**Note de workflow :** lancez 3–5 termes seed avec la localisation cible choisie, notez les longues traînes pertinentes, puis recoupez volume et intention avec les fourchettes Keyword Planner et les impressions Search Console avant de valider le contenu.

**Piège :** 100+ idées sont une tranche supérieure, pas l’univers complet des mots-clés, et les estimations de volume tierces ne correspondent pas à Google Keyword Planner ni à vos données Search Console. Ne construisez pas un plan de contenu sur les chiffres d’un seul outil.

**Pratique :** Untested by us — page officielle vérifiée le 2026-12-26.

**Liens :** [Free Keyword Generator](https://ahrefs.com/keyword-generator)

## Infrastructure gratuite & back-office

### Cloudflare — DNS, CDN, SSL, DDoS (non affilié)

**Ce qu’il fait :** hébergement DNS, cache CDN, Universal SSL, protection DDoS illimitée et un managed ruleset gratuit pour vos domaines.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** plan $0 : DNS rapide, CDN, Universal SSL, protection DDoS illimitée et un managed ruleset gratuit. Cloudflare positionne Free pour les projets personnels ou hobby qui ne sont pas business-critical ; l’optimisation d’images sans perte n’est pas incluse sur Free. [Plans](https://www.cloudflare.com/plans/) officiels.

**Convient / à éviter :** convient à toute petite boutique qui veut DNS/CDN/SSL sans frais mensuels. À éviter si vous avez besoin d’un SLA contractuel pour du trafic business-critical ou d’une optimisation d’images intégrée sur le palier gratuit.

**Note de workflow :** déléguez les nameservers à Cloudflare, proxifiez l’enregistrement A/CNAME de la boutique, passez SSL/TLS en Full (strict) une fois le certificat origin valide, activez le managed ruleset gratuit et vérifiez les réponses avec `curl -I` (`cf-cache-status`). Excluez les chemins panier, checkout et compte du cache HTML.

**Piège :** Free est positionné pour des projets non business-critical. Un cache HTML agressif peut servir des prix ou stocks périmés, donc gardez les chemins dynamiques non cachés et purgez après les changements de catalogue ; déplacer le DNS vers Cloudflare signifie aussi que vos enregistrements y vivent — documentez-les pour le rollback.

**Pratique :** Untested by us — page de plans officielle vérifiée le 2026-12-26.

**Liens :** [Plans Cloudflare](https://www.cloudflare.com/plans/)

### Cloudflare Workers (non affilié)

**Ce qu’il fait :** fonctions edge pour redirections, contrôles d’auth, transformations de webhooks et petites API.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** Workers Free : 100 000 requêtes/jour sur tous les scripts Worker (UTC+0), 10 ms de temps CPU par requête, 128 Mo de mémoire, 50 subrequests/requête, 6 connexions sortantes simultanées, 64 variables d’environnement (5 Ko), 100 Workers, 5 Cron Triggers, 20 000 fichiers d’assets statiques par version de Worker, 25 MiB par asset. KV Free : 100 000 lectures/jour, 1 000 écritures/suppressions/listes/jour, 1 Go de stockage. [Limites](https://developers.cloudflare.com/workers/platform/limits/) officielles · [tarifs](https://www.cloudflare.com/plans/developer-platform/).

**Convient / à éviter :** convient pour des redirections edge légères, petits récepteurs de webhooks, portes d’auth et cron quotidiens. À éviter pour le travail lourd en CPU (génération d’images/PDF, gros parsing), plus de 100k requêtes/jour ou tout ce qui a besoin de files de jobs durables sur le gratuit.

**Note de workflow :** testez localement avec `wrangler dev`, stockez les secrets via `wrangler secret put` (jamais dans des vars en clair), utilisez Cron Triggers pour les tâches quotidiennes et cachez les réponses avec la Cache API pour rester sous 100k/jour. Surveillez le temps CPU — 10 ms sont serrés pour du gros JSON, des regex ou du travail de signature.

**Piège :** 10 ms CPU/requête est un plafond dur, et 100k requêtes/jour s’appliquent à tout le compte sur tous les scripts Worker. Les 50 subrequests et 6 connexions simultanées limitent le fan-out ; avec 1 000 écritures/jour, KV est un cache, pas une base de commandes.

**Pratique :** Untested by us — limites et tarifs officiels vérifiés le 2026-12-26.

**Liens :** [Limites Workers](https://developers.cloudflare.com/workers/platform/limits/) · [Tarifs Workers](https://www.cloudflare.com/plans/developer-platform/)

### Cloudflare Email Routing (non affilié)

**Ce qu’il fait :** route les e-mails entrants de votre domaine vers des boîtes destinataires vérifiées ou vers un Worker pour parsing.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** gratuit sur Workers Free et Paid : transférer les mails entrants vers des adresses de destination ou les traiter avec Workers. Sur Workers Free, l’Email Sending beta n’envoie qu’aux adresses de destination vérifiées de votre compte ; envoyer à tout autre destinataire nécessite Workers Paid. [Docs Email Routing](https://developers.cloudflare.com/email-routing/) officiels.

**Convient / à éviter :** convient pour le transfert support@/orders@, le parsing entrant et les alertes internes. À éviter pour l’e-mail transactionnel client (confirmations de commande, réinitialisations de login) sur Workers Free — utilisez un fournisseur d’e-mail dédié.

**Note de workflow :** ajoutez le domaine à Cloudflare, activez Email Routing, ajoutez et vérifiez une adresse de destination, puis créez une règle d’adresse personnalisée. Pour le parsing entrant vers un Worker, vérifiez SPF/DKIM/DMARC dans le DNS et envoyez un test depuis une boîte externe.

**Piège :** c’est un forwarder/processeur entrant, pas une boîte mail ni un expéditeur en masse. La restriction Workers Free Email Sending (destinations vérifiées uniquement) piège les équipes qui essaient d’envoyer des confirmations de commande par ce biais.

**Pratique :** Untested by us — docs officielles vérifiées le 2026-12-26.

**Liens :** [Docs Email Routing](https://developers.cloudflare.com/email-routing/)

### GitHub (non affilié)

**Ce qu’il fait :** hébergement de dépôts Git, Issues/Projects, Dependabot et Actions CI/CD.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** $0 : dépôts publics et privés illimités, mises à jour de sécurité et de version Dependabot, 2 000 minutes CI/CD/mois (gratuit pour les dépôts publics), 500 Mo de stockage Packages, Issues et Projects, support communautaire. [Tarifs](https://github.com/pricing) officiels.

**Convient / à éviter :** convient pour le code de vitrine, la documentation, le suivi d’issues et de petites pipelines CI. À éviter si vous avez besoin de SSO, de conformité enterprise ou d’une CI lourde sur dépôts privés au-delà de 2 000 minutes/mois sur Free.

**Note de workflow :** un dépôt par vitrine, protégez la branche par défaut, lancez lint/build sur les pull requests et déployez uniquement depuis `main` fusionné. Ajoutez `.env*` à `.gitignore`, activez Dependabot et faites tourner toute clé qui a jamais touché l’historique d’un dépôt public.

**Piège :** 2 000 minutes Actions/mois s’appliquent aux dépôts privés (les dépôts publics sont gratuits), donc rendre public du code boutique privé pour économiser des minutes est une fuite de données. Les 500 Mo de stockage Packages sont au niveau du compte et se remplissent vite avec de gros artefacts.

**Pratique :** Untested by us — tarifs officiels vérifiés le 2026-12-26.

**Liens :** [Tarifs GitHub](https://github.com/pricing)

### Obsidian (non affilié)

**Ce qu’il fait :** notes Markdown et base de connaissances local-first pour SOP, notes fournisseurs, recherche produit et brouillons.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** gratuit sans limites ; aucune inscription requise. Modules payants optionnels : Sync à partir de $4/utilisateur/mois facturé annuellement ($5 mensuel), Publish à partir de $8/site/mois facturé annuellement ($10 mensuel), licence Commercial $50/utilisateur/an (la FAQ officielle dit qu’elle n’est pas requise, encouragée pour les organisations), Catalyst $25 une fois. [Tarifs](https://obsidian.md/pricing) officiels.

**Convient / à éviter :** convient pour des wikis SOP personnels, la recherche fournisseur/produit et des brouillons de contenu qui doivent rester sur le disque. À éviter si vous avez besoin de collaboration multi-utilisateur temps réel intégrée ou d’une administration centralisée sans ajouter Sync payant ou Git auto-hébergé.

**Note de workflow :** utilisez un vault avec les dossiers `Products/`, `Suppliers/`, `SOPs/`, `Drafts/` et un template de note quotidienne ; gardez le vault dans Git (ou Syncthing) pour une sauvegarde versionnée ; ne stockez jamais d’identifiants ou de clés API en Markdown brut.

**Piège :** Free exclut la synchronisation multi-appareils et la publication web — ce sont des modules payants. Synchroniser via iCloud/Dropbox peut créer des fichiers de conflit ; choisissez un seul chemin de sync (Obsidian Sync ou Git) et gardez `.obsidian/workspace*.json` hors du contrôle de version.

**Pratique :** Untested by us — tarifs officiels vérifiés le 2026-12-26.

**Liens :** [Tarifs Obsidian](https://obsidian.md/pricing)

### Bitwarden (non affilié)

**Ce qu’il fait :** gestionnaire d’identifiants open source avec apps navigateur, mobile et bureau.

**Palier gratuit & limites strictes (vérifié 2026-12-26) :** toujours gratuit : appareils illimités et logins enregistrés illimités, apps navigateur/mobile/bureau, générateur d’identifiants, export chiffré, gestion des passkeys, partage gratuit avec un autre utilisateur et Bitwarden Send. Chaque compte inclut sécurité open source, chiffrement zero-knowledge, login en deux étapes et protection anti-phishing. Teams coûte $4/utilisateur/mois facturé annuellement pour les fonctions d’organisation partagées. [Tarifs](https://bitwarden.com/pricing/) officiels.

**Convient / à éviter :** convient à un vendeur solo ou une équipe de deux personnes qui stocke les logins boutique, fournisseurs et domaines. À éviter si vous avez besoin de plusieurs collections partagées, d’administration centrale, de SSO ou de journaux d’événements — sur Free, le partage est limité à un autre utilisateur.

**Note de workflow :** activez la 2FA sur le compte Bitwarden lui-même, stockez les codes de récupération hors ligne, organisez les entrées dans `Stores/`, `Suppliers/` et `Domains/`, et utilisez Bitwarden Send pour les remises ponctuelles d’identifiants à des prestataires. Gardez les clés API dans des variables d’environnement quand c’est possible.

**Piège :** le partage gratuit s’arrête à un autre utilisateur ; rôles d’équipe, SSO et journaux d’événements nécessitent un plan payant. Un gestionnaire d’identifiants ne protège que ce que vous y mettez — ne réutilisez pas la phrase maîtresse et gardez des codes de récupération hors ligne en cas de perte d’accès.

**Pratique :** Untested by us — tarifs officiels vérifiés le 2026-12-26.

**Liens :** [Tarifs Bitwarden](https://bitwarden.com/pricing/)

## Contribuer

Les suggestions sont bienvenues. Lisez [CONTRIBUTING.md](CONTRIBUTING.md) avant d’ouvrir une pull request — chaque entrée a besoin d’une URL source officielle, d’une date `checked YYYY-MM-DD`, de limites exactes, d’une note de workflow concrète, d’un piège et d’un statut pratique honnête.

Gardez la liste peu publicitaire et majoritairement non affiliée. Pas de placements payants, pas de détails de taux de commission, pas d’URLs affiliées brutes, pas de volumes ou notes inventés.

## Licence

Le texte de la liste est publié sous [MIT License](LICENSE). Les noms de produits, logos et pages liées appartiennent à leurs propriétaires respectifs.

<sub>† Liens affiliés : quatre entrées marquées † utilisent des liens courts `go.indiesellerstack.com` avec `src=github-fr` ; nous pouvons percevoir une commission sans coût supplémentaire pour vous. La plupart des outils de cette liste ne sont pas affiliés. <a href="https://indiesellerstack.com/disclosure/">Divulgation complète</a>.</sub>
