Les routes sont formées de cette manière :
`url` *=>* description *=>* `nom`

---

- `/` *=>* page d'accueil *=>* `homepage`
- `/connexion` *=>* formulaire de connexion *=>* `connexion`
- `/deconnexion` *=>* déconnexion *=>* `deconnexion`
- `/supprimer/compte` *=>* suppression du compte *=>* `delete_account`
- `/userspace` *=>* redirection vers l'espace utilisateur *=>* `userSpace`
- `/inscription` *=>* choix entre inscription entreprise ou particulier *=>* `inscription`
- `/mail_verifie` *=>* l'email a été vérifié *=>* `mailVerified`
- `/verification/{id}` *=>* on attend que l'email du compte id soit vérifié *=>* `waitVerifEmail`
- `/verif/{id}` *=>* Mets l'email du compte id en vérifié *=>* `verifEmail`
- `/contact` *=>* nous contacter *=>* `contact`
- `/developpeurs` *=>* nous *=>* `developers`
- `/cookies` *=>* les cookies *=>* `cookies`
- `/confidentialite` *=>* des règles *=>* `confidentiality`
- `/conditions` *=>* des règles *=>* `conditions`
- `/voir/{type}` *=>* affiche les détails de type *=>* `show`
- `/mdp_oublie` *=>* quand on a oublié son mdp *=>* `mdpOublie`
- `/reinitialiser_mdp` *=>* pour réinitialiser son mdp *=>* `mdpReinitialiser`
- `/ajout/credits` *=>* Permet à l'auto-entrepreneur ou à l'employeur d'acheter des crédits *=>* `ajoutCredits`

---

## Partie Entreprise
- `/entreprise/inscription/employeur` *=>* inscription partie entreprise *=>* `entreprise_inscription_employeur`
- `/entreprise/inscription/employe` *=>* inscription partie entreprise *=>* `entreprise_inscription_employe`
- `/entreprise/mon_espace` *=>* espace utilisateur *=>* `entreprise_espace`
- `/entreprise/creer/CV` *=>* L'Employe créé son CV *=>* `entreprise_create_cv`
- `/entreprise/modifier/CV/{id}` *=>* L'Employe modifie son CV id *=>* `entreprise_modifier_cv`
- `/entreprise/supprime/CV/{id}` *=>* L'Employe supprime son CV id *=>* `entreprise_delete_cv`
- `/entreprise/cv/{id}` *=>* Montre les détails du cv id *=>* `entreprise_show_cv`
- `/entreprise/cvs` *=>* Liste des CVs *=>* `entreprise_cvs`
- `/entreprise/creer/offre_emploi` *=>* L'Employeur créé une OffreEmploi *=>* `entreprise_create_offre_emploi`
- `/entreprise/modifier/offre_emploi/{id}` *=>* L'Employeur modifie l'OffreEmploi id *=>* `entreprise_modify_offre_emploi`
- `/entreprise/supprime/offre_emploi/{id}` *=>* L'Employeur supprime son OffreEmploi id *=>* `entreprise_delete_offre_emploi`
- `/entreprise/offre_emploi/{id}` *=>* Montre les détails de l'OffreEmploi id *=>* `entreprise_show_offre_emploi`
- `/entreprise/contrats` *=>* Montre les contrats de l'utilisateur *=>* `entreprise_contrats`

---

## Partie Particulier
- `/particulier/inscription/particulier` *=>* inscription partie particulier *=>* `particulier_inscription_particulier`
- `/particulier/inscription/auto` *=>* inscription partie particulier *=>* `particulier_inscription_auto`
- `/particulier/mon_espace` *=>* espace utilisateur *=>* `particulier_espace`
- `/particulier/creer/carte` *=>* l'AutoEntrepreneur créé sa carte de visite *=>* `particulier_create_carte`
- `/particulier/modifier/carte/{id}` *=>* l'AutoEntrepreneur modifie sa carte de visite *=>* `particulier_modifier_carte_visite`
- `/particulier/supprimer/carte/{id}` *=>* l'AutoEntrepreneur supprime sa carte de visite *=>* `particulier_delete_carte`
- `/particulier/creer/annonce` *=>* le Particulier créé une annonce *=>* `particulier_create_annonce`
- `/particulier/modifier/annonce/{id}` *=>* Le Particulier modifie son annonce id *=>* `particulier_modifier_annonce`
- `/particulier/supprimer/annonce/{id}` *=>* Le Particulier supprime son annonce id *=>* `particulier_delete_annonce`
- `/particulier/annonces` *=>* Liste des annonces *=>* `particulier_annonces`
- `/particulier/annonce/{id}` *=>* Montre l'annonce id *=>* `particulier_show_annonce`
- `/particulier/carte/{id}` *=>* Montre les détails de la CarteVisite id *=>* `particulier_show_carte`
- `/particulier/cartes` *=>* Liste des CarteVisite *=>* `particulier_cartes`
- `/particulier/contrats` *=>* Montre les contrats de l'utilisateur *=>* `particulier_contrats`