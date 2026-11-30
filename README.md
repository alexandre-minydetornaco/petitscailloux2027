# petitscailloux2027.com

Le site du mariage d'Alexandre et Margaux, Île d'Yeu, 11, 12 et 13 juin 2027.

Un seul fichier HTML, aucune dépendance, aucun build. Tout est dans `index.html` :
le style, la carte de l'île et le script. Les images sont dans `photos/`.

## Modifier

`index.html` est la source : c'est le fichier servi en ligne, et il n'est généré
par rien. Rien ne l'écrase. On peut donc le modifier de deux façons.

**Depuis le navigateur**, le plus simple pour une phrase :
https://github.com/alexandre-minydetornaco/petitscailloux2027/edit/main/index.html
puis « Commit changes ». Sur la page du dépôt, la touche `.` ouvre un éditeur
complet. Les deux marchent depuis un téléphone.

**Sur son ordinateur**, dans un éditeur de texte, puis `git push`.

| Ce que vous voulez changer | Où |
|---|---|
| Le lien de réponse à l'invitation | `var LIEN_RSVP` dans le script, en bas |
| Le lien de la liste de mariage | `var LIEN_CAGNOTTE` juste au-dessus |
| Un lieu de la carte, son texte ou sa photo | le tableau `LIEUX`, dans le script |
| Les couleurs | le bloc `:root` en haut du `<style>` |
| Les horaires, loueurs, conseils | directement dans le HTML |

Chaque lieu de la carte est décrit par ses vraies coordonnées GPS (`lat`, `lon`).
Sa position sur la carte en est déduite, il n'y a rien à repositionner à la main.
`lblDx`, `lblDy` et `anchor` ne servent qu'à décaler l'étiquette pour éviter
qu'elle en recouvre une autre.

## Vérifier avant de pousser

Les images sont chargées par chemin relatif : ouvrir le fichier en double-cliquant
ne suffit pas, il faut un vrai serveur.

    python3 -m http.server 8000

puis http://localhost:8000

## Mettre en ligne

Pousser sur `main`. Le site se met à jour tout seul.
