# État actuel des réalisations:
* Hébergement sécurisé sur OVH
* Code publié en open-source sur le dépôt GitHub de beta.gouv.fr
* Une stratégie d'évolution incrémentale du code qui inclut des tests automatisés et outils de d'audit de l'accessibilité à la base du projet
* Domaine andi.beta.gouv.fr
* Page d'inscription accessible (_landing page_)
* Une base de données relationnelles d'entreprises, avec critères de calcul de correspondance (_matching_), qui comporte déjà >25.000 entrées 

# Solutions logicielles mises en oeuvre sont:
* Framework de développement Gatsby, qui cumule les avantages suivants:
   * Construction et itération rapide
   * Dite statique généré, très rapide même sur mobile (cf. [PWA: progressive web apps](https://developers.google.com/web/progressive-web-apps/))
   * Utilise React, framework reconnu qui intègre directement des outils de contrôle de l'accessibilité
   * Sécurité renforcée (contenu statique)
* un serveur VPS chez OVH, système d'exploitation Debian
* Matomo, outil de mesure de statistiques, d'audience et de comportement utilisateur
* Hotjar, outil d'analyse de session utilisateur
* Backend mail formulaire d'inscription (basin, https://usebasin.com)
* Feuilles de calcul, base de données partagée (airtable, https://airtable.com)
* Base de données relationnelle PostgreSQL, sur notre instance OVH
* Outils de récupération, traitement de et analyses de données (python)

# Prochains développements:
* Interface de consultation, modification et recherche des données entreprises
* Base de données des personnes ayant manifesté un intérêt pour l'immersion en entreprise
* Algorithmes de recherche de correspondance (_matching_) entre candidats et entreprises
* Perfectionnement de la page d'accueil et de son accessibilité technique
* Transfert gestion et stockage d'outils tiers sur notre propre instance 

