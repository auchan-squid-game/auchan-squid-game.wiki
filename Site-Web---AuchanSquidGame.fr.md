# Information sur le site web

Le site web se composera de :
* 1 page de connexion.
* 1 page d’inscription.
* 1 homepage
* 1 page d’énigme (qui s'affichera via une pop-up depuis la homePage).
* 1 page de classement
* 1 page d’administration des énigmes
* 1 page de validation des réponses
* 1 page de récupération de mot de passe (a voir)


## Page de connexion
La page de connexion comportera :
* Un champ user
* Un champ mot de passe
* Un lien « j’ai oublié mon mot de passe » (a voir si nécessaire et comment faire)


## Page d’inscription
La page d’inscription comportera :
* Un champ user
* Un champ mot de passe
* Un champ adresse mail (a voir si nécessaire pour la récupération de mdp)


## HomePage
La homepage comportera une série de 18 vignettes grisées
Chaque jour, la vignette du jour se dégrise donnant l’accès à l’énigme via une pop-up.
Dans le cas ou l’utilisateur serait un admin, la page présentera un lien vers la zone d’administration des énigmes et un lien vers la page de validation des réponses.

Dans l'idée, le calendrier se présentera de cette manière
![homePage](https://resize.prod.docfr.doc-media.fr/s/1200/img/var/doctissimo/storage/images/fr/www/famille/diaporamas/le-top-des-calendriers-de-l-avent-pour-les-enfants/calendrier-avent-bois-becquet/7473215-7-fre-FR/Calendrier-de-l-Avent-en-bois-Becquet.jpg)
 

## Page d’énigme
La page d’énigme se composera de
-	une image et/ou d’un champ texte décrivant l’énigme 
-	une zone révélant la réponse à l’énigme. Cette zone ne s’affichera qu’au bout de 3 jours après la date de révélation de l’énigme.
-	une zone de réponse
-	Le nombre de point obtenue sur cette énigme.

Fond d'ecran : 
![enigme](https://m.media-amazon.com/images/I/71w8oA1cqgL._AC_SL1106_.jpg)



## Page de classement
La page de classement affichera le classement général.
Elle se présentera sous la forme d’un tableau 
|pseudo|Nombre de bonnes réponses|points totaux|  (a voir pour le nbre de bonnes réponses)


## Page d’administration des énigmes
La page d’administration des énigmes permettra de paramétrer les différentes énigmes a afficher pour un jour précis.
Elle se composera de :
-	Un calendrier ou une liste déroulante permettant de sélectionner la date de l’énigme. A la sélection, on rafraîchira la zone de texte avec les données en base.
-	Une zone de texte permettant de de positionner du texte, le mettre en forme, insérer des images
-	Si il n’est pas possible d’avoir une zone de texte qui permet d’insérer des images, ajouter un champ d’upload d’une image.
-	Un bouton Sauvegarder.

Si on change de date sans avoir sauvegarder, afficher un message de confirmation.


## Page de validation des réponses
La page de validation de réponse permettra d’avoir la liste des réponses « non validée par les admin » pour chaque énigme.
La page se présentera sous la forme :
* Enigme du 01/01/2021
  *  Pseudo : réponse : coche verte : croix rouge
  *  Pseudo : réponse : coche verte : croix rouge
  *  Pseudo : réponse : coche verte : croix rouge

* Enigme du 02/01/2021
   *  Pseudo : réponse : coche verte : croix rouge
   *  Pseudo : réponse : coche verte : croix rouge
   *  Pseudo : réponse : coche verte : croix rouge

Il sera possible d’enrouler/dérouler chaque énigme afin d’y afficher la liste des réponses.
Une fois une réponse « checkée » (si on clique sur la coche verte ou la croix rouge), elle ne réapparaitra plus au prochain affichage de cette page.

Au clic sur la coche ou la croix, le système calculera le nombre de point a affecter a l’utilisateur pour la réponse et sauvegardera ces point en base.
