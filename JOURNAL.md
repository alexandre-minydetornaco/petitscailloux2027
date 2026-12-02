# Journal du site

Ce qui change sur petitscailloux2027.com, dans l'ordre, le plus récent en haut.
Les illustrations viennent de Canva, à partir de nos photos.

## 29 novembre 2026

### Le premier bloc rassemble tous les pictogrammes
Les douze dessins (chevaux, chiens, kitesurf, paddle, galette, moules, huîtres,
coquille, oursins, vélo, voiliers au couchant) ne sont plus dispersés section par
section : ils descendent en cascade de chaque côté du premier bloc, à des tailles
et des inclinaisons irrégulières. Les autres sections sont nettoyées.

### Le couple à vélo remplace le scooter
Même dessin, mêmes visages, mêmes vêtements : Alexandre pédale, Margaux est assise
en amazone sur le porte-bagages avec sa planche sous le bras et le voile au vent.

### La carte de l'île est dessinée à l'aquarelle
L'ancien tracé vectoriel laisse la place à une carte peinte. Le contour réel de la
commune a servi de modèle à Canva, puis la carte a été recalée au pixel sur les
coordonnées d'origine : les points des lieux tombent toujours au bon endroit.
Les points eux-mêmes ont gagné un anneau crème, un cœur clair et une ombre portée.

### La route du phare ferme la page
Le dessin du vélo sur la route côtière, repris d'une photo, est devenu le dernier
bloc, après la liste de mariage. Son bord est fondu dans le papier de la page.

### Comment venir : deux étapes au lieu de quatre
« Rejoindre l'Île d'Yeu » rassemble Nantes, Fromentine et la traversée.
« Prendre un vélo sur l'île » reste tel quel.

### Photos des lieux : les nôtres à la place des anciennes
- Le bourg de Saint-Sauveur : la ruelle aux volets bleus, la table dehors.
- Plage des Vieilles : la remorque « J'aime Yeu » devant la mer, ajoutée.
- Port-Joinville : le voilier rouge dans le port.
- La Pointe du But : le chemin de sable et la Méhari.
- La Trinquette : nous deux au couchant, et le soleil sur la grande table.

### Détails
- Le paragraphe de crédits photo en pied de page est retiré.
- Les pictogrammes sont désormais des calques détourés par Canva, en haute
  définition : plus de rectangle de papier crème autour des dessins.

## Reste à faire
- Le lien de la liste de mariage (le bouton affiche « Lien à venir »).
- Les quatre photos de lieux reçues le 29 novembre font 360 × 480 : si tu les
  renvoies en pleine résolution, elles seront nettes en grand.

### Le Grand Phare quitte la carte, un bouton RSVP arrive
Quinze lieux au lieu de seize. Le premier bloc porte maintenant un bouton de
réponse à l'invitation, inactif tant que l'adresse du Typeform n'est pas posée
dans `LIEN_RSVP`, en bas du fichier, juste au-dessus de `LIEN_CAGNOTTE`.

### Le dessin du vélo passe à gauche du texte
Il ne barre plus toute la largeur sous le premier bloc : il est réduit à environ
200 px et posé à gauche du titre et du texte d'accueil. Sous 860 px de large,
il repasse au-dessus du texte.

### Le lien de réponse et l'icône d'onglet
Le bouton du premier bloc mène au formulaire Tally. L'icône qui s'affiche dans
l'onglet du navigateur n'est plus une épingle générique : c'est l'île elle-même,
en sable sur la mer, dessinée depuis le contour réel de la commune.

### Les pictogrammes sur téléphone
Sous 1080 px de large il n'y a plus de marges où les semer : la cascade se replie
en frise, trois rangées au bas du premier bloc, juste avant « comment venir ».
Les tailles et les inclinaisons restent irrégulières.

Chaque dessin existe maintenant en deux tailles. Un téléphone ne télécharge plus
les fichiers de 640 px pour les afficher en 47 px : la page passe de 1 Mo à 550 Ko,
dont 186 Ko de dessins au lieu de 655 Ko. Les grands écrans gardent les grands
fichiers.

### Sur téléphone, la frise prend la place du dessin
Le couple à vélo ne s'affiche plus sous 860 px : la frise de pictogrammes remonte
à sa place, entre le faire-part et le titre, en trois rangées de quatre. Le dessin
reste intact sur tablette et sur grand écran, où la cascade dans les marges ne
bouge pas. Le téléphone ne télécharge plus le fichier du vélo.

## 30 novembre 2026

### Le fichier publié devient la source
`index.html` n'est plus généré depuis une copie restée sur le Mac : c'est lui la
référence, et rien ne l'écrase. On peut donc le modifier directement sur GitHub,
y compris depuis un téléphone. L'aperçu Claude, lui, est désormais dérivé de ce
fichier par `apercu.py`, et non l'inverse. Au passage, la balise qui ouvrait le
premier bloc traînait dans le `<head>` : elle est remise dans le corps.

### yeu.voyage en tête des trajets
Le site calcule l'itinéraire porte à porte depuis votre ville, train, car et
bateau compris. Il ouvre la section « comment venir » et passe devant les
compagnies maritimes dans les liens.

### Les visages du dessin
Le couple à vélo a été redessiné par Canva d'après une photo rapprochée : cheveux
bruns et barbe courte pour lui, cheveux longs ondulés et yeux clairs pour elle.

### Les visages, enfin ressemblants
Trois tentatives avaient échoué parce que Canva redessinait toute la scène : dans
un cadre de 2000 px, les deux têtes n'en occupaient que 250, et le modèle y mettait
des visages quelconques. La bonne méthode : découper les deux têtes seules, les
faire repeindre en gros plan d'après photo, puis recaler et recoller le résultat
dans le dessin. Le reste du dessin n'a pas bougé.

### Le vélo à droite du titre sur téléphone
Il réapparaît sous 860 px, flottant à droite du H1, le texte coulant à sa gauche.
La frise de pictogrammes reste au-dessus, en ouverture du bloc.

### La carte sur téléphone
Elle demandait de faire glisser du doigt pour voir la moitié est de l'île, et
ouvrait d'elle-même une vignette coupée par le bord du cadre. Sous 760 px :

- la carte occupe toute la largeur de l'écran, bords compris, et montre l'île
  entière ; plus rien à faire glisser ;
- les noms des lieux disparaissent, ils se chevauchaient à cette échelle ; les
  points restent, avec une zone tactile de 41 px ;
- un appui ouvre directement la vue plein écran, la vignette ne sert plus ;
- la liste des lieux apparaît sous la carte, groupée par catégorie et filtrée
  en même temps que les points. C'est elle qui sert à trouver un lieu par son nom.

Au passage, le bouton de fermeture de la vue plein écran était à l'intérieur du
bloc photo : il disparaissait pour le lieu du mariage, qui n'a pas de photo. Il
est remonté d'un cran.

### Deux retraits
Les distances à vol d'oiseau depuis le lieu du mariage disparaissent de la
vignette et de la vue plein écran, avec le calcul qui allait avec. Le crédit
photo reste, quand la photo en demande un.

La section « Trois détails qui comptent » est retirée, avec ses styles.

### Le programme, et des blocs qui se déplient
Une section « Le programme » s'ajoute avant la carte : jeudi, vendredi, samedi,
dimanche. Elle est aussi dans le sommaire du premier bloc.

Le programme et l'itinéraire partagent désormais le même pliage : un pictogramme,
le titre, la précision d'horaire, et le détail qui s'ouvre au clic. Samedi et
« Rejoindre l'Île d'Yeu » sont ouverts d'emblée, le reste se déplie. C'est du
`<details>` natif, donc ça marche au clavier et sans JavaScript.

Chaque étape porte un dessin de la planche : moules le jeudi, huîtres le vendredi,
coquille le samedi, galette le dimanche, les voiliers pour la traversée et le vélo
pour l'arrivée. Les versions légères sont servies, le pictogramme fait 50 px.

Le port de la Meule et l'église de Saint-Sauveur, cités dans le programme, ouvrent
leur fiche au clic.

### Pictogrammes et textes du programme
Les deux chiens ouvrent le jeudi, le paddle marque le samedi, la galette reste
au dimanche et les huîtres au vendredi. Chaque jour dit maintenant un peu plus :
ce qu'on fait, où, et ce qu'il faut en attendre. La colonne des pictogrammes a
une largeur fixe, pour que les titres restent alignés même avec deux dessins.

### Un troisième chien
Dessiné par Canva d'après sa photo, dans le style de la planche : terrier hirsute,
selle sombre sur le dos, collier jaune. Il rejoint les deux autres sur le jeudi.
Les trois sont en ligne, légèrement chevauchants, dans une case de largeur fixe
pour que les titres des quatre jours restent alignés.

Il rejoint aussi la cascade du premier bloc, côté gauche, entre le westie et la
coquille. Treize motifs au lieu de douze : sur téléphone la frise passe à cinq
par rangée, sinon la dernière n'en comptait qu'un.

Les oursins sortent de la cascade : douze motifs de nouveau, et la frise mobile
revient à quatre par rangée.

### Tout replié, et Margaux à cheval
Les six blocs dépliants, programme et itinéraire, sont fermés au chargement :
plus rien n'est ouvert d'office.

Le pictogramme du cheval a été repeint d'après la photo de Margaux sur la plage :
cheval bai sombre, veste matelassée, cheveux longs. Même cadrage, même style, et
un bord fondu comme les autres vignettes.

### La Pointe du But passe à quatre photos
Le coucher de soleil sur les rochers, le monde assis à le regarder, nous deux
dessus, et le chemin de sable déjà là. La vignette s'ouvre sur le couchant, et
le texte du lieu dit maintenant qu'on y va voir le soleil tomber.

### Port-Joinville passe à six photos
Le voilier rouge dans le port, vous deux sur le quai, le café face aux bateaux,
la terrasse, les palourdes et l'assiette. Le texte du lieu finit maintenant par
les palourdes à la crème en terrasse.

### La plage des Conches passe à sept photos
Le ciel plein de kites vu du haut de l'escalier, l'aile posée sur le sable, le
couchant entre deux oreilles de cheval, le westie en combinaison, et les deux
anciennes. Le texte du lieu finit maintenant par les ailes dans le ciel.

### La côte sauvage et les Corbeaux
Sept photos réparties entre deux lieux. Le phare au soleil couchant va à la
Pointe des Corbeaux. Les six autres, à cheval, à vélo, en courant, le long des
falaises, vont au Port de la Meule, dont le sous-titre est déjà « Côte sauvage » :
il n'existe pas de point « côte sauvage » sur la carte, puisque c'est une côte
entière et pas un endroit. Son texte dit maintenant qu'elle court de part et
d'autre et qu'on la longe à pied, à vélo ou à cheval.

### Vingt photos à classer, sept identifiées
Les photos sont arrivées sans données GPS, le transfert les efface. L'identification
s'est donc faite à l'œil, en comparant avec les photos déjà classées du site :

- Port de la Meule : l'anse vue d'en haut, la même à marée basse, et la chapelle.
- Port-Joinville : le feu vert sur la jetée.
- Le bourg de Saint-Sauveur : la ruelle au soleil couchant.
- Plage des Sables Rouis : l'anse pleine de monde, et le vélo au-dessus.

Les treize autres sont des criques que rien ne permet de distinguer avec certitude :
elles attendent d'être nommées plutôt que d'être rattachées au hasard.

## 1er décembre 2026

### La carte remonte, sans titre
Elle vient maintenant juste après les pictogrammes, avant « comment venir », avec
une seule ligne : « Survolez ou cliquez sur la carte pour en savoir plus ». Le
sommaire du premier bloc suit le nouvel ordre.

### Les treize photos restantes, placées au jugé
Sans GPS, elles sont rattachées là où l'image le suggère le mieux :
- Anse des Soux : l'arche, la crique entre les rochers, le parasol, la remontée,
  la serviette sur l'épaule.
- Plage des Vieilles : le mouillage des voiliers.
- Plage des Sables Rouis : les copains sur le sable.
- Plage des Conches : la baignade depuis le bateau (mêmes bouées jaunes).
- Pointe des Corbeaux : le bateau avec le phare au loin, et le wakeboard.
- Plage des Sapins : les trois photos du cheval sous les cyprès, route du Marais Salé.

### Programme et vélos
Samedi : « cocktail, dîner, et la soirée s'enchaîne… ». Dimanche : brunch à midi.
Bi-Clown, notre loueur historique, ouvre la liste des loueurs de vélos.

### Titre, carte, puis texte
Nouvel ordre : faire-part, pictogrammes, titre et vélo, carte, et seulement
ensuite le texte d'accueil avec le RSVP et le sommaire. Le texte a quitté le
premier bloc pour sa propre section, juste sous la carte.

Sur la carte : la légende des couleurs est retirée, et la mer est passée du bleu
nuit à un bleu marin plus clair, cadre et cartouche compris. Deux fragments de
pointe en miroir, qui traînaient sur les bords gauche et droit, sont recouverts.

Sur téléphone, la liste des quinze lieux sous la carte est repliée d'office :
ouverte, elle repoussait le texte et le RSVP 1 400 px plus bas.

### Sept repères peints sur la carte
En tout petit, pour donner des points clefs sans charger : le Grand Phare à
l'ouest, la navette au large de Port-Joinville, un voilier au mouillage du sud,
un cheval vers les Conches, un vélo dans les terres, un chien côté côte sauvage,
et une aile de kite à l'est. Dessinés par Canva sur une même planche, placés par
leurs coordonnées comme les lieux, glissés sous les points pour ne rien gêner.

### La section « Venir, c'est déjà beaucoup » est retirée
Avec elle partent le bouton de la liste de mariage, son lien dans le sommaire,
le script du lien et les styles associés. La page se termine sur le programme,
puis le dessin de la route du phare.

### Le vélo à droite du titre, partout
Sur grand écran aussi, le dessin du couple passe à droite du titre, comme sur téléphone.

### Cinq repères de plus sur la carte
L'ancre devant Port-Joinville, le petit phare des Corbeaux, un voilier au large des Sapins, un autre côté grand large, et un vélo sur la route de l'est. Douze en tout, aucun ne touche un point ni un nom.

### Le pré de Rumki
Rumki, c'est le cheval. Son pré devient un lieu de la carte, placé à la plage du
Marais Salé (coordonnées relevées, pas estimées). Les trois photos prises au pré
quittent la plage des Sapins, qui retrouve ses deux photos de plage.

### Le vélo entier, et contre le titre
Le dessin lui-même était coupé : il manquait 42 px de roue avant à droite et
quelques pixels sous les deux roues, depuis la reprise des visages. Les roues
sont prolongées avec leurs propres arcs intacts, tournés autour du moyeu, et
l'intérieur de la roue avant est rebouché en crème. Les visages ne bougent pas.
Sur grand écran, le bloc du titre se resserre sur ses lignes (le titre sur deux
lignes laissait 80 px de vide), et le vélo vient à 10 px du titre. Sur
téléphone, le dessin prend toute la place que le titre lui laisse : 14 px
d'écart au lieu de 41, et il est plus grand.

### Le chemin des douaniers
Un sentier, pas un point : un pointillé crème longe la côte sud, de la Pointe des
Corbeaux au port de la Meule. Son tracé est relevé sur le trait de côte de
l'aquarelle elle-même, puis décalé vers les terres, pour qu'il colle à la carte
peinte. On le survole ou on le clique comme un lieu, et il a son point entre la
Meule et les Soux. Sa fiche : « le meilleur run et la plus belle balade de la
côte sauvage, à pied ou avec Rumki ». Les six photos de la côte sauvage (course,
Rumki) quittent le port de la Meule pour le sentier. Dans le programme du jeudi,
« côte sauvage » ouvre cette fiche. Le nom de l'anse des Soux passe sous son
point pour laisser la place.

### Le sentier en rouge
Le pointillé crème ne se voyait pas sur le sable de la carte. Le chemin des
douaniers passe en tirets rouge balisage sur un ruban blanc, plus épais sur
téléphone où la carte est trois fois plus petite.

### Le nom écrit le long du sentier
« Chemin des douaniers » s'écrit en petit, en rouge, le long du trait, côté
terre, sur la portion dégagée entre la pointe sud et la plage des Vieilles. Le
nom posé à côté du point, devenu doublon, est retiré. Sur téléphone le nom
écrit est masqué, comme tous les noms de la carte : il ferait 4 px de haut.

### Plus de vignette ouverte d'office
La vignette « Le lieu du mariage » s'ouvrait toute seule au chargement et
masquait la moitié est du sentier et la fin de son nom. La carte s'ouvre
maintenant dégagée ; les vignettes n'apparaissent qu'au survol ou au clic.

### Les petits dessins de la carte, un peu plus grands
Sur grand écran, les douze repères peints (phares, voiliers, vélos, cheval,
chien, kite, ancre, navette) sont agrandis de 30 %. Aucun ne touche un point,
un nom ou un autre dessin. Sur téléphone, rien ne change.

### Le dessin de fin : la sortie de la mairie
Le vélo vers le phare, en bas de page, laisse la place à la sortie de la mairie
sous les pétales, redessinée par Canva à l'aquarelle d'après la photo, dans le
style des autres dessins. Détourée avec des bords qui s'estompent, elle est
affichée plus large (700 px au lieu de 420) parce que la scène est en largeur
et pleine de monde. L'ancien dessin (`photos/dessins/phare.webp`) reste dans le
dépôt, il n'est plus appelé par la page.

### Les visages du dessin de la mairie, repris en gros plan
Même méthode que pour le vélo : les deux têtes sont recadrées dans le dessin,
redessinées par Canva en gros plan d'après la photo du jour (coiffures,
expressions) et deux portraits (traits du visage), puis recalées et fondues
dans le dessin. Le reste de la scène n'a pas bougé.

### Pied de page allégé
La ligne « Horaires et tarifs de traversée à vérifier auprès des compagnies. »
est retirée. Il reste les prénoms, les dates et le lieu.

### « Comment venir » : une phrase en moins
La phrase « Comptez une demi-journée depuis Paris, une bonne journée depuis
Bruxelles. » est retirée de l'en-tête de la section. Il reste « Pas de pont :
on arrive par la mer. »

### Plage des Sables Rouis : une phrase en moins
« Minuscule et très prisée. » est retiré de la fiche. Il reste : « Une anse de
sable clair coincée entre les rochers de la côte ouest, à deux pas du Vieux
Château. »

### Plage des Sables Rouis : nouveau texte
La fiche devient : « Magnifique plage sur la côte sauvage. On recommande une
balade sur cette partie de la côte (en passant par le Vieux Château), avec un
pique-nique aux Sables Rouis ou à la Belle Maison : les deux plages sont à
côté. » Texte d'Alexandre, orthographe corrigée et une répétition de « côte
sauvage » allégée.

### Le Vieux Château : nouveau texte
La fiche devient : « Stop indispensable lors de la balade sur la côte
sauvage ! » (texte d'Alexandre). L'ancienne description, « Forteresse médiévale
plantée sur un éperon rocheux, qu'on rejoint par une passerelle. La plus belle
balade de l'île. », est retirée.

### Port de la Meule : nouveau texte
La fiche devient : « Petit port de pêcheurs magique : on adore aller se baigner
là-bas, ou alors se poser à côté du phare et regarder la mer. Il y a aussi un
chouette restau avec une belle vue sur le port. » Texte d'Alexandre,
orthographe corrigée. L'ancienne description est retirée ; le coucher de soleil
reste cité dans le programme du jeudi.

### Chemin des douaniers : le tour de l'île
Ajout en fin de fiche : « Pour les plus sportifs : le tour de l'île (30 km !). »

### Anse des Soux : nouveau texte
La fiche devient : « Sans aucun doute une des plus belles plages de l'île !
Eau turquoise, crique au beau milieu des falaises… » (texte d'Alexandre).
L'ancienne description (la grotte à marée basse, les bateaux au mouillage) est
retirée.

### Plage des Vieilles : nouveau texte
La fiche devient : « THE plage quand on était jeunes, tous en chaudrons… On
vous la recommande hors saison : il y a moins de monde et elle est
magnifique ! » (texte d'Alexandre, ponctuation ajustée). L'ancienne description
est retirée ; le sous-titre « La plus proche du mariage » reste.

### Plage des Vieilles : « jeunes » entre guillemets
Dans la fiche : « THE plage quand on était « jeunes », tous en chaudrons… »

### Le lieu du mariage : « MORE TO COME !!! »
La fiche du lieu du mariage ne dit plus que « MORE TO COME !!! » (texte
d'Alexandre). L'ancienne description (le grand pré bordé de chênes verts, au
sud de Saint-Sauveur) est retirée.

### La maison de Margaux : nouveau texte
La fiche devient : « N'hésitez pas à nous faire un coucou ! On vous accueillera
avec grande joie. » (texte d'Alexandre, orthographe corrigée). L'ancienne
description (le chemin de terre bordé de ronces) est retirée.

### Le pré de Rumki : nouveau texte
La fiche devient : « Rumki, c'est notre cheval de famille, qui vit sa retraite
paisible à l'Île d'Yeu. Il est au pré avec d'autres chevaux : c'est le beau
brun. N'hésitez pas à lui faire une petite caresse ;) » (texte d'Alexandre,
orthographe et ponctuation ajustées). L'ancienne description est retirée.

### Le bourg de Saint-Sauveur : nouveau texte
La fiche devient : « Saint-Sauveur, c'est le bourg au milieu de l'île, où il y
a quelques commerces et le charmant marché ! On aime aussi prendre des petits
verres de vin à la Dilettante à l'apéro, ou une petite bière chez Tintin…
Comment bien commencer la soirée ! » (texte d'Alexandre, orthographe corrigée).
L'ancienne description (ruelles, murs blancs et volets bleus) est retirée.

### Plage des Conches : nouveau texte
La fiche devient : « Plage de toutes les activités ! Balade à cheval, kite
surf, wing surf, beach-volley, raquettes… Les plages « côté continent » sont de
grandes et longues plages, moins peuplées : on s'y rend pour une journée plus
dynamique que de lézarder aux Vieilles et aux Soux… » Texte d'Alexandre,
orthographe corrigée ; la fin de phrase (« pour des plages plus dynamiques »)
est tournée en « pour une journée plus dynamique ». L'ancienne description est
retirée.

### La plage des Conches remise du bon côté
Le point était posé sur la côte sud, près des Corbeaux. Les Conches sont en
réalité sur la côte nord-est, côté continent, dans le prolongement du Marais
Salé (le pré de Rumki). Coordonnées relevées (Petite Conche et Grande Conche),
puis point posé sur le rivage peint entre les deux. Le sous-titre passe de
« Sud-est » à « Côté continent ». Le petit cheval peint descend un peu pour
laisser la place au nom.

### La plage des Sapins quitte la carte
Son point, son nom et sa fiche sont retirés ; il reste seize lieux. Les deux
photos restent dans le dépôt, elles ne sont plus appelées. La fiche de la
Trinquette dit toujours « à deux pas de la plage des Sapins ».

### La Pointe du But : nouveau texte
La fiche devient : « LES PLUS BEAUX COUCHERS DE SOLEIL DE L'ÎLE ! Pas le plus
proche, mais on s'installe sur les rochers avec un pique-nique apéro et on
profite du beau coucher de soleil ! » (texte d'Alexandre, orthographe
corrigée). L'ancienne description est retirée. À noter : le programme du jeudi
dit encore que le port de la Meule « offre le meilleur coucher de soleil de
l'île ».

### La Pointe des Corbeaux : nouveau texte
La fiche devient : « L'autre pointe de l'île : la Pointe des Corbeaux. Le
soleil se couche de l'autre côté, mais personnellement j'adore l'atmosphère au
coucher du soleil : les lumières sont magnifiques, c'est plus local et
l'ambiance est géniale, avec les personnes qui prennent l'apéro devant les
cabanons de plage. » Texte d'Alexandre, orthographe corrigée (« l'autre point »
lu comme « l'autre pointe »). L'ancienne description est retirée.

### Port-Joinville : nouveau texte
La fiche devient : « Le port de l'Île d'Yeu, là où tout est concentré, entre
commerces, marché et loueurs de vélos. C'est là que nous avons vécu nos
meilleures soirées, avec sa ribambelle de bars… À ne pas manquer : les
palourdes, les moules, ou encore un classique, la galette complète chez
TINTIN ! » Texte d'Alexandre, orthographe corrigée. L'ancienne description est
retirée. À noter : « chez Tintin » apparaît aussi dans la fiche du bourg de
Saint-Sauveur.

### Texte d'accueil : une seule taille de police
La phrase d'accroche (« L'Île d'Yeu, magnifique paradis sauvage… ») était plus
grande (18,9 px) et plus large que le paragraphe qui la suit (16 px). Les deux
passent à la même taille (17,6 px) et à la même largeur de colonne.

### « Comment venir » : nouvelle phrase d'intro
« Pas de pont : on arrive par la mer. » devient « On vous explique tout ici !
Spoiler : c'est bien une île. » (texte d'Alexandre).

### Alerte bateau : « on ne vous recommande pas la nage »
Dans le bandeau « Réservez le bateau maintenant », « et sans bateau on ne vient
pas » devient « et on ne vous recommande pas la nage » (texte d'Alexandre).

### « Comment venir » : cinq retouches d'Alexandre
- Bandeau bateau : « Les vélos dans la foulée. » est retiré.
- Étape « Rejoindre l'Île d'Yeu » : le sous-titre « une demi-journée depuis
  Paris » est retiré ; le titre se centre sur son pictogramme.
- « 2 h de TGV depuis Montparnasse » devient « depuis la Gare Montparnasse ».
- « jusqu'à Fromentine, sur la commune de La Barre-de-Monts » devient « jusqu'à
  Fromentine la Barre-de-Monts ».
- La fin passe à la ligne : « De Fromentine, vous prenez le bateau et en 30
  minutes vous êtes à l'Île d'Yeu ! », à la place de « De là, trente minutes de
  bateau jusqu'à Port-Joinville. » (qui aurait dit deux fois la même chose).

### Programme : deux retouches d'Alexandre
- L'intro commence maintenant par « Le mariage est le samedi 12 juin ! Mais
  nous avons la chance de vous voir arriver plus tôt : voici ce que nous
  proposons. » à la place de « Le mariage, c'est le samedi. » La suite du
  paragraphe est inchangée.
- Samedi : « au cœur du village » est retiré après l'église de Saint-Sauveur.

### Programme et trajet : trois retouches d'Alexandre
- Intro du programme : « Le reste est là pour ceux qui peuvent étirer le
  week-end, et rien n'est obligatoire. Les lieux exacts suivront avec le
  faire-part définitif. » est retiré. Il reste la phrase sur le samedi 12 juin.
- « Rejoindre l'Île d'Yeu » : retour à la ligne avant « De Nantes, comptez… ».
  Le trajet se lit maintenant en trois lignes : Nantes, Fromentine, le bateau.

### Trajet : les deux compagnies de bateaux
Après la phrase sur Fromentine : « (Il existe deux compagnies de bateaux : Yeu
Continent ou Compagnie Vendéenne.) », chaque nom pointant vers son site.

### Programme : « si nous avons la chance »
L'intro devient : « Le mariage est le samedi 12 juin ! Mais si nous avons la
chance de vous voir arriver plus tôt, voici ce que nous proposons. »

### Accueil : « notre mariage, et nous avons si hâte ! »
La phrase d'accroche devient : « L'Île d'Yeu, magnifique paradis sauvage, vous
accueille les bras ouverts pour notre mariage, et nous avons si hâte ! » à la
place de « …pour une fête épique. » (texte d'Alexandre, virgule ajoutée).

### Trajet : les billets de train
Après la phrase sur le TGV : « (billets à prendre sur la SNCF) », « SNCF »
étant un lien vers SNCF Connect. Placé dans le paragraphe du train, même si le
commentaire était accroché au paragraphe suivant (Nantes-Fromentine), puisque
c'est le train qu'on réserve sur la SNCF.

### Alerte bateau : « les traversées en bateau »
Le bandeau dit maintenant : « Mi-juin, les traversées en bateau se remplissent
des mois à l'avance, et on ne vous recommande pas la nage. » Le commentaire
disait « en bateaux » sans préciser l'endroit ; placé après « traversées », au
singulier.

### Trajet : « (billets à prendre sur la SNCF) » retiré
La mention ajoutée après la phrase sur le TGV est supprimée, ainsi que son lien
vers SNCF Connect.

### Trajet : « (billets à prendre sur la SNCF) » à sa place
Cette fois dans le paragraphe Nantes-Fromentine, avant le point : « …jusqu'à
Fromentine la Barre-de-Monts (billets à prendre sur la SNCF). » Sans lien.

### Samedi : 17h30 à la ligne
Le programme du samedi se lit en trois lignes : « 15h, célébration à l'église de
Saint-Sauveur. » ; « À partir de 17h30 : cocktail suivi d'un dîner et de la
soirée. » ; « Fin annoncée à 7h du matin… ». Texte d'Alexandre, point final
ajouté ; remplace « 17h30, cocktail, dîner, et la soirée s'enchaîne… ».

### Relecture orthographique de tout le site
Texte visible, textes alternatifs des images, fiches des seize lieux et
balises de partage relus. Quatre retouches : « GitHub » (majuscule du H),
« kitesurf » en un mot (comme dans le texte alternatif du pictogramme), « West
Highland terrier » dans un texte alternatif, et une apostrophe courbe remise
droite comme partout ailleurs. Rien d'autre à corriger. Points laissés tels
quels, car ce sont des choix d'écriture : « Fromentine la Barre-de-Monts »,
« chaudrons », « TINTIN » en capitales, « 2 h » à côté de « 15h ».

### Jeudi : « Les chiens sont de la partie. » retiré
Le paragraphe du run se termine sur « …avant que tout le monde arrive. » Les
trois chiens du pictogramme du jeudi restent.
