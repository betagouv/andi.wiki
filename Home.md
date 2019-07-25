# État actuel des réalisations:
* hébergement sécurisé sur OVH
* code publié en open-source sur le dépôt GitHub de beta.gouv.fr
* une stratégie d'évolution incrémentale du code qui inclut des tests automatisés et outils de d'audit de l'accessibilité à la base du projet
* domaine andi.beta.gouv.fr
* page d'inscription accessible ("landing page")
* une base de données relationnelles d'entreprises, avec critères de calcul de correspondance (matching), qui comporte déjà >25.000 entrées 

# les solutions logicielles mises en oeuvre sont:
* le framework de développement Gatsby, qui cumule les avantages suivants:
   * construction et itération rapide
   * site statique généré, très rapide même sur mobile (cf. [PWA: progressive web apps](https://developers.google.com/web/progressive-web-apps/))
   * utilise React, framework reconnu qui intègre directement des outils de contrôle de l'accessibilité
    * sécurité renforcée (contenu statique)
* un serveur VPS chez OVH, système d'exploitation Debian
* Matomo, outil de mesure de statistiques, d'audience et de comportement utilisateur
* Hotjar, outil d'analyse de session utilisateur
* backend mail (basin, https://usebasin.com)
* feuilles de calcul, base de données partagée (airtable, https://airtable.com)
* base de données relationnelle PostgreSQL, sur notre instance OVH
* des outils de récupération, traitement de et analyses de données (python)

