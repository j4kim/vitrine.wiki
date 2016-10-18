# Connections client serveur
| Activité      | Client-Serveur        | Réponse  |
| ------------- |:-------------:        | --------:|
| Login         | sendInfoLogin         | isLoginOK|
| Abonnement    | getListAbo(name)      | listAbo|
| Contribuer    | getListVitrines(GPS)  | listVitrines|
| CreerVitrine  | sendInfoCreate        | isCreateOK|
| Decouvrir     | getListNear           | listVitrinesNear|
| Vitrine       | getPictures           | listPictures|


# Base de donnée
## Tables
### User
* id
* username
* password

### Vitrine
* id
* name
* position
* range
* lastPostDate

### Picture
* id
* path

## Relations
* User n, n Vitrine     (un utilisateur est abonné a n vitrine)
* User 1, n Picture     (un utilisateur poste n photos)
* Vitrine 1, n Picture  (une vitrine est composée de n photos)

