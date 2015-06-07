__0.10__

* Move About menu in a Help menu like other software.
* First menu should be a file menu, with import/export.
* Ne pas afficher les balance/crédit/débit que pour les unités
* Attention à l'affichage des valeurs en fonction des référentiels

__Later__

* Preferences should have more elements and maybe tabs by categories.
* Big buttons for actions under communities
* Add a crud action menu on servers on the network page.
* If a home page really must be displayed before wallet, it should be the network page.
* Add graphs showing wallet stock evolution, members, monetary mass...
* Choose a standard for wallets, derivative wallets, accounts (with ucoin-android-apps)
* (French)

* Améliorer la vue WOT
* Changer de référentiel par la vue uniquement
* Penser à l'intégration de nouveau référentiel dans cutecoin
* A terme, ajouter des graphs sur les paramètres de la monnaie
* pylibscrypt frop pip works for windows, use it instead of the one in lib/
* qrcode + uri ucoin

__Architecture__
* Implements cutecoin with the form of "dependances injections"

bugs FMM5:
* builds windows ask for python dll, need to install python to work...
* affichage infos en quantitatif à somme null faux, voir www.metab.ucoin.io... qui a les bons
ne pas afficher à T mais T-1
* moyenne des DU fausse (doit être 10 et pas 11 à 10%)
* refs à somme nulle, la séparation par un tiret se confond avec le moins négatif. mettre un point virgule qui est la norme.
* sur la page portefeuille, votre part et sur la page infos.