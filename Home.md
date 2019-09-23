# État actuel des réalisations:
* Hébergement sécurisé sur OVH
* Code publié en open-source sur le dépôt GitHub de beta.gouv.fr
* Une stratégie d'évolution incrémentale du code qui inclut des tests automatisés et outils de d'audit de l'accessibilité à la base du projet
* Domaine andi.beta.gouv.fr
* Page d'inscription accessible (_landing page_)
* Une base de données relationnelle d'entreprises qui se situent dans le périmètre d'expérimentation d'ANDi, avec critères de calcul de correspondance (_matching_). Elle comporte  >1.5M entrées, géo-localisées, et le cas échéant avec données de contact (e-mail et téléphone)
* Une base de données relationnelle des personnes qui se sont inscrites sur le formulaire d'inscription d'ANDi

# Solutions logicielles mises en oeuvre sont:
* Framework de développement Gatsby, qui cumule les avantages suivants:
   * Construction et itération rapide
   * Dite statique généré, très rapide même sur mobile (cf. [PWA: progressive web apps](https://developers.google.com/web/progressive-web-apps/))
   * Utilise React, framework reconnu qui intègre directement des outils de contrôle de l'accessibilité
   * Sécurité renforcée (contenu statique)
   * Outils de validation a11y (alimentés par [axe](https://www.deque.com/axe/) ):
     * [React-axe](https://github.com/dequelabs/react-axe) outil d'audit d'accessibilité dans la console navigateur 
     * [Cypress-axe](https://vanslaars.io/post/introducing-cypress-axe/) validation d'accessibilité du site dans le pipeline CI/CD
* un serveur VPS chez OVH, système d'exploitation Debian
* Matomo, outil de mesure de statistiques, d'audience et de comportement utilisateur
* Hotjar, outil d'analyse de session utilisateur
* Backend mail formulaire d'inscription (basin, https://usebasin.com)
* Feuilles de calcul, base de données partagée (airtable, https://airtable.com)
* Base de données relationnelle PostgreSQL, sur notre instance OVH
* Outils de récupération, traitement de et analyses de données (python)

# Solutions logicielles développées pour les besoins d'ANDi
## Outil de matching:
Requête SQL (PostgreSQL) complexe accessible et paramétrable via un outil en ligne de commande (Python), intégré gGogle Drive, qui utilise la DB entreprises, des fiches de correspondance _ROME -> NAF_ établies d'après différentes sources et les critères propres au profil pour établir des groupes ordonnés d'entreprises qui répondent aux besoins formulés. Pour plus d'infos, voir la [documentation](https://github.com/betagouv/andi/blob/master/misc/matching/README.md).

### Sources utilisées pour écrire les fiches _ROME -> NAF_:
* fiches de correspondance ROME / NAF
  * http://www.pole-emploi.org/files/live/sites/peorg/files/documents/Statistiques-et-analyses/Open-data/ROME/Naf2008_Rome_V3.pdf
  * https://public.opendatasoft.com/explore/dataset/2015_juin_naf2008_rome_v8350487073607781973/table/?flg=fr
* Ressources code rome et autres rome associés
  * http://rome.adem.public.lu/fiches_rome/B1501.html
* tableaux codes naf
  * https://blog.easyfichiers.com/wp-content/uploads/2014/08/Liste-code-naf-ape.pdf
* Chiffres des embauches par code APE et code ROME:
  * https://www.data.gouv.fr/fr/datasets/nombre-dembauches-par-code-ape-et-code-rome/
  * https://raw.githubusercontent.com/StartupsPoleEmploi/labonneboite/master/labonneboite/common/data/rome_naf_mapping.csv


# Prochains développements:
* Interface de consultation, modification et recherche des données entreprises
* Perfectionnement de la page d'accueil et de son accessibilité technique
* Transfert gestion et stockage d'outils tiers sur notre propre instance 

