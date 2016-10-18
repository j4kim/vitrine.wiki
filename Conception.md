# Planning
![planning](http://i.imgur.com/smCbUfl.png)
# Points chauds
* Communication client-serveur
* Affichage map (boutons cliquables autour d'un point)
* Récupérer une photo
* Position GPS

# Maquettes et cycle de vie
![Maquettes](http://i.imgur.com/YYiOWzw.jpg?1)

1. Entrée du programme, teste si un utilisateur est déjà connecté (fichier de config ?)
2. LoginActivity : si le test à échouer (par exemple, au premier lancement), cette activité propose de s'authentifier ou de s'inscrire. _Nice to have : authentification avec l'[API facebook](https://developers.facebook.com/docs/facebook-login/android) ? ou/et [Twitter](https://dev.twitter.com/web/sign-in/mobile-browser) ?_
3. SubscriptionsActivity : Activité principale, contient la liste des vitrines auxquelles l'utilisateur est abonné, triés par date de dernière contribution.
L'utlisateur peut faire un "swipe left" sur un élément pour se désabonner d'une vitrine.
Le menu d'onglets permet la navigation entre les 4 écrans principaux (3, 4, 5 et 6).
4. ContributeActivity : Dans un premier temps, appel de l'application camera par défaut pour obtenir une photo.
_Nice to have : Accéder au capteur directement dans l'application ([Building a Camera App](https://developer.android.com/guide/topics/media/camera.html#custom-camera)), ça permettrait une prise de vue plus rapide._
5. DiscoverActivity : Affiche une carte qui montre l'emplacement et le périmètre des vitrines autour de l'utilisateur. Les zones dessinés sur la carte sont cliquables et ouvrent la VitrineActivity correspondante. Un bouton flottant ouvre une liste des vitrines les plus proches.
6. SettingsActivity : Pourrait à l'avenir contenir des réglages de personnalisation. _Activité secondaire, ne fait pas partie des fonctionnalités de base..._
7. ConfirmPictureActivity : Permet de confirmer ou non une prise de vue.
8. SelectVitrineActivity : Liste les vitrines dans lesquelles l'utilsateur peut contribuer. Si la position du client n'est contenu dans le périmètre d'aucune vitrine, il devra en créer une.
9. Envoi de la photo au serveur
10. CreateVitrineActivity : Création d'une vitrine. Une vitrine a besoin d'un nom.
11. DiscoverListActivity : Affiche la liste des vitrines triés par distance avec le client. Cliquer sur élément de la liste ouvre l'activité VitrineActivity. L'utilisateur peut s'abonner ou se désabonner à une vitrine par le même système qu'au point 3 (swipe left). 
_Nice to have : Un outil de recherche_
12. VitrineActivity : Permet de visualiser les photos d'une vitrine une par une. 
13. La photo affichée change soit au click, soit après un certain délai.
14. VitrineEndActivity : Une fois toutes les photos de la vitrine passées, l'utilisateur peut s'abonner ou se désabonner s'il le souhaite. _Fonctionnalité secondaire_