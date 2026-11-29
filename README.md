# Client-ServeurRDO

Client-serveur de transfert de fichiers en Java, basé sur des sockets TCP et un protocole texte.

## Fonctionnalités

- Connexion manuelle à un serveur, avec validation de l'adresse IPv4 et du port
- Un thread par client : plusieurs clients peuvent être connectés en même temps
- Enregistrement (`REGISTER`) avec remise d'un jeton de session, exigé par les autres commandes
- Liste des fichiers connus du serveur (`LS`)
- Lecture (`READ`) et écriture (`WRITE`) de fichiers texte, envoyés par fragments de 500 caractères encodés en Base64
- Validation des noms de fichiers : un nom contenant un chemin (par exemple `../`) est refusé, en lecture comme en écriture
- Protection des listes de configuration (`Files_list.txt`, `Peers_list.txt`) : `WRITE` ne peut pas les remplacer
- Redirection (`READ-REDIRECT`) : si le fichier n'est pas sur le serveur mais figure dans sa liste avec une adresse, le serveur indique l'adresse où le trouver

## Structure

```
ClientRDO/
  src/MainClient.java             Client en ligne de commande
  src/document.txt                Fichier d'exemple pour WRITE
Serveur_RDO/
  src/MainServer.java             Serveur (port 5000)
  src/utils/TokenGenerator.java   Génération des jetons
  config/                         Listes de configuration et fichiers servis
```

## Lancement

Un JDK est nécessaire. Chaque programme doit être lancé depuis son propre dossier, car les chemins sont relatifs.

Serveur :

```bash
cd Serveur_RDO
javac -encoding UTF-8 -d out src/MainServer.java src/utils/TokenGenerator.java
java -cp out MainServer
```

Client, dans un second terminal :

```bash
cd ClientRDO
javac -encoding UTF-8 -d out src/MainClient.java
java -cp out MainClient
```

## Utilisation

Dans le client, taper `E`, puis l'adresse du serveur (`127.0.0.1` en local) et le port `5000`. Taper ensuite `REGISTER`, qui affiche le jeton à réutiliser dans les commandes suivantes.

| Commande | Effet |
|---|---|
| `REGISTER` | Obtenir un jeton de session |
| `LS\|<jeton>\|` | Afficher la liste des fichiers |
| `READ\|<jeton>\|Lettre.txt\|` | Lire un fichier du serveur |
| `WRITE\|<jeton>\|document.txt\|` | Envoyer un fichier de `ClientRDO/src` vers le serveur |
| `E` | Changer de serveur (le client redemande `E`, l'adresse et le port) |
| `exit` | Quitter |

## Sécurité

Les deux failles suivantes ont été trouvées et réglées par IA (Claude) :

- `READ` et `WRITE` permettaient d'accéder à des fichiers hors du dossier `config` (traversée de répertoires)
- `WRITE` permettait de remplacer les listes de configuration du serveur

## Limites connues

- Le client ne suit pas encore la redirection : la réponse `READ-REDIRECT` est signalée comme inattendue.
- Après une reconnexion avec `E`, il faut retaper `REGISTER` pour obtenir un nouveau jeton.
- Les échanges ne sont pas chiffrés et n'importe quel client peut obtenir un jeton et remplacer les fichiers partagés de `config`. Le serveur est à utiliser uniquement sur une machine ou un réseau de confiance.
