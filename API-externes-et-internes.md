ANDi utilise les API suivantes

### externes:
- Pour le géocodage des adresses saisies: [geo.api.gouv.fr](https://geo.api.gouv.fr/adresse)
- Pour la qualification des entreprises (donnée BOE): [la-bonne-boite-v1](https://www.emploi-store-dev.fr/portail-developpeur/detailapicatalogue/la-bonne-boite-v1)

### internes:
- Le service ANDi repose sur une API propre, documentée sur [andi.beta.gouv.fr/api/docs](https://andi.beta.gouv.fr/api/docs)
- Un backoffice met à disposition une API GraphQL pour les pages React: https://andi.beta.gouv.fr/gql/
- Sans être des API, le service matching utilise comme sources d'information pour l'utilisateur Google et [entreprise.data.gouv.fr](https://entreprise.data.gouv.fr/)

### obsolètes:
Dans les différentes phases de son expérimentation, ANDi à utilisé les API suivantes:
* https://labonneboite.pole-emploi.fr/suggest_job_labels pour la suggestion metier / rome
* Google Drive
* Airtable
* Zapier