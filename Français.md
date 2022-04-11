<img src="../blob/master/images/logo.png?raw=true" width="120" align="left" alt="" />
<p align="justify">
Ce plugin est à destination de la version PC de <a href="https://www.rocketleague.com">RocketLeague</a>, et requière <a href="https://bakkesmod.com">BakkesMod</a> pour fonctionner. Affichez par exemple votre MMR et vos parties gagnées, que ce soit en jeu ou sur un logiciel de streaming (grâce aux fichiers générés). La version 4 introduit les thèmes et la possibilité d'en créer de A à Z, uniquement à l'aide d'un fichier <a href="https://wikipedia.org/wiki/JavaScript_Object_Notation">JSON</a>.
<br /><br />
Rejoignez-nous sur <a href="https://discord.gg/weBCBE4">Discord</a> !
</p>

<table align="center">
  <tr>
    <td align="center" colspan="2"><b>Deux méthodes pour se procurer le plugin</b></td>
  </tr>
  <tr>
    <td align="center"><img src="https://bp-prod.nyc3.digitaloceanspaces.com/site-assets/static/bm-transparent.png" width="100" alt="" /></td>
    <td align="center"><img src="https://github.com/fluidicon.png" width="100" alt="" /></td>
  </tr>
  <tr>
    <td><a href="https://bakkesplugins.com/plugins/view/30">Télécharger avec BakkesMod</a></td>
    <td><a href="https://github.com/Arubinu/RocketStats/releases">Télécharger avec GitHub</a></td>
  </tr>
</table>

<div align="right">⟹<br />⟹<br />⟹<br />Consultez le menu de droite (ou en bas de page sur mobile) pour vous rendre à la partie qui vous intéresse.</div>

# Installation

## BakkesMod

<div align="center"><img src="../blob/master/images/install.png?raw=true" alt="" /></div>
<br />

Rendez-vous sur la page BakkesMod du plugin RocketStats en [cliquant sur ce lien](https://bakkesplugins.com/plugins/view/30).<br />
Cliquez simplement sur le bouton "__Install with BakkesMod__" de la page RocketStats du site de BakkesMod.<br />Si une demande de confirmation apparait, confirmez-la.

Une fenêtre noir s'ouvrira ensuite et procèdera à l'installation du plugin RocketStats. Vous pouvez la fermer une fois le processus terminé et profiter du plugin sans relancer votre jeu.

***Note:*** Pour que la procédure d'installation se passe comme expliqué ci-dessus, assurez-vous que BakkesMod est lancé.

## GitHub

### Télécharger le plugin

<div align="center"><img src="../blob/master/images/release.png?raw=true" alt="" /></div>
<br />

Sur la page principale du projet clique sur le lien indiqué par la flèche rouge, ou [cliquez sur ce lien](https://github.com/Arubinu/RocketStats/releases/latest).<br />
Cliquez ensuite sur le lien du premier ZIP (qui se nomme `RocketStats_v4.[...].zip`) dans la liste en bas de page pour le télécharger.

### Ouvrir le dossier de BakkesMod

<div align="center"><img src="../blob/master/images/folder.png?raw=true" alt="" /></div>
<br />

Ouvrez l'application BakkesMod installé sur votre ordinateur (une fois lancé il se trouve à droite dans la barre Windows).<br />Ouvrez ensuite le dossier de BakkesMod en cliquant sur "__Open BakkesMod folder__".

### Installer le plugin

<div align="center"><img src="../blob/master/images/copy.png?raw=true" alt="" /></div>
<br />

Ouvrez le ZIP précédemment téléchargé, sélectionnez les dossiers `data` et `plugins` puis glissez-les directement dans le dossier de BakkesMod.<br />Il vous sera peut-être demandé de remplacer, à ce moment là vous devez accepter.

***Note:*** Pensez à quitter votre jeu ou à désactiver le plugin dans le Plugin Manager, si vous possédez déjà une autre version de RocketStats.

# Raccourcis

Pour ajouter des raccourcis clavier:

- Ouvrir la fenêtre du menu de BakkesMod en appuyant sur "__F2__",
- Allez à l'onglet "__Bindings__",
- Cliquez sur "__Add__",
- Cliquez sur "__None__",
- Appuyez sur la touche du clavier que vous souhaitez utiliser,
- Double-cliquez sur la première ligne de la liste,
- Tapez la commande que vous souhaitez lier à cette clé,
    - `togglemenu rocketstats`: Masque l'intégralité du plugin en jeu (bouton de menu inclus),
    - `toggle cl_rocketstats_settings 0 1`: Masque uniquement le menu de RocketStats.
- Cliquez sur les deux boutons "__Save__".

# Menu

## Accéder au menu

<div align="center"><img src="../blob/master/images/FRA/button.png?raw=true" alt="" /></div>
<br />

Le menu s'affiche et se masque en cliquant sur le logo de RocketStats visible à gauche du bouton "__Jouer__". Il est tout à fait possible de l'afficher pendant une partie en affichant le menu pause et cliquant sur le bouton "__Reprendre la partie__".

## Première partie

<div align="center"><img src="../blob/master/images/FRA/menu-top.png?raw=true" alt="" /></div>
<br />

1. En cochant cette case, vous activez l'overlay in-game, ce bouton n'interfère pas avec l'écriture des fichiers.<br />***Note:*** Pensez à cocher la case `Capturer les surcouches tierces` sur la capture de jeu OBS, pour que RocketStats soit visible aux spectateurs.
2. Choisissez le mode des informations à utiliser:
    - __Session__: Les données sont remises à zéro au lancement du jeu ou l'activation du plugin,
    - __Mode de Jeu__: De la même façon que "__Session__", mais chaque mode de jeu possède ses informations,
    - __Toujours__: Conserve les informations même lorsque le jeu est relancé,
    - __Toujours par Mode de Jeu__: De la même façon que "__Toujours__", mais chaque mode de jeu possède ses informations.
3. Tous les thèmes sont listés ici, choisissez celui à afficher,
4. Réglez la position, la taille, l'inclinaison, ou encore la transparence du thème.<br />En cliquant sur le bouton de chacun d'eux, vous activez le mode de réglage fin, qui vous permettra de régler la valeur au pixel.

## Deuxième partie

<div align="center"><img src="../blob/master/images/FRA/menu-bottom.png?raw=true" alt="" /></div>
<br />

1. En cochant cette case, vous activez l'écriture des fichiers, vous permettant d'afficher les données de l'overlay dans une application tierce,
2. Ouvrez le dossier de RocketStats pour avoir accès aux fichiers d'informations ou au dossier de thèmes,
3. Permet de recharger le thème actuel, si vous y avez opérer des changements poussés dans son fichier de configuration en JSON. Le bouton "__A__" permet quand à lui, à recharger l'intégralité des thèmes, et donc d'en ajouter ou supprimer en fonction du dossier de thèmes,
4. Réinitialise l'intégralité des informations enregistrées depuis la première activation du plugin,
5. Quelques réglages supplémentaires:
    - __Afficher dans le menu__: Affiche l'overlay dans le menu (donc hors jeu),
    - __Afficher pendant le jeu__: Affiche l'overlay uniquement en jeu,
    - __Activer la virgule flottante__: Montre les nombres après la virgule pour le MMR, le MMRChange, ainsi que le MMRChangeCumul,
    - __Prévisualiser le rang__: Affiche votre rang même si vous n'avez pas encore fini vos 10 parties de qualification,
    - __Remplacer MMR par MMRChange__: Remplacez l'information MMR par celle du MMRChange sur l'overlay sans modifier son fichier de configuration,
    - __Remplacer MMRChange par MMR__: Remplacez l'information MMRChange par celle du MMR sur l'overlay sans modifier son fichier de configuration.
6. Choisissez les fichiers à écrire lors de la mise à jour des informations (décochez les fichiers non utilisés pour éviter les écritures disque inutiles),
7. Remplace les valeurs par "__##__" dans le cas où vous ne souhaitez pas connaitre celle-ci (utile pour des prédictions Twitch par exemple).

# Thèmes

## Logiciel de stream

Nous utiliseront ici OBS mais certains logiciels sont similaires.
Pour afficher l'overlay en jeu sur [OBS](https://obsproject.com) lors de l'utilisation d'une source de "__Capture de jeu__", pensez à cocher `Capturer les surcouches tierces`.

Dans le cas contraire vous pourrez choisir d'en avoir un pour vous in-game, et un autre sur OBS pour vos spectateurs.

### Méthodes

Le design présent sur OBS est à votre convenance, mais nous vous proposons deux solutions:
- __[RocketStats_overlay](https://github.com/Arubinu/RocketStats_overlay)__: Vous propose un système de thèmes à partir d'une source de __Navigateur__,
- __[Vidéo par Rimey](https://drive.google.com/file/d/15ye_Iq-1lK_dkQKQvk_Ia5EwbTNEiViG/view?usp=sharing)__: Vous devrez suivre les étapes dans ce cas. La police utilisée [Azonix Regular](https://www.dafont.com/azonix.font). Vidéo par [Rimey](https://twitter.com/Rimey_).

### Design

<div align="center"><img src="../blob/master/images/designbyrimey.png?raw=true" alt="" /></div>
<br />

Pour ajouter la vidéo de Rimey, il vous faudra ajouter une source "__Média__" et y sélectionner le fichier vidéo précédemment téléchargée après avoir coché la case "__Fichier local__".
Si ce n'est pas le cas, cochez la case permettant de lire la vidéo en boucle.

### Informations

<div align="center"><img src="../blob/master/images/files.png?raw=true" alt="" /></div>
<br />

Maintenant il vous reste à ajouter une source "__Texte__" en cochant la première case à cocher "__Lire depuis un fichier__" pour choisir un des fichiers généré par RocketStats. Pour plus de simplicité, vous pouvez glisser les fichiers qui vous intéressent (un par un) directement dans la fenêtre d'aperçu d'OBS.

Vous pouvez facilement retrouver le dossier depuis le menu RocketStats dans le jeu Rocket League en cliquant sur "__Ouvrir le dossier__". Chaque fichier propose une information différente. Si vous ne souhaitez pas lancer Rocket League, le dossier se trouve généralement au chemin suivant "__%appdata%\bakkesmod\bakkesmod\data\RocketStats__".

Pour utiliser la police d'écriture utilisée par Rimey, cherchez "__Police__" avec l'outil de recherche Windows et ouvrez les "__Paramètres de police__", glissez ensuite les fichiers de police pour qu'ils soient installés sur le système d'exploitation. Relancez OBS et vous pourrez choisir la police d'écriture dans les propriétés de chaque source "__Texte__".

### Images

<div align="center"><img src="../blob/master/images/rank.png?raw=true" alt="" /></div>
<br />

Nous mettons aussi à disposition deux fichiers HTML qui sont à ajoutés avec une source de "__Navigateur__" dans OBS, mais vous pouvez aussi glisser ces pages dans le logiciel. Ils sont trouvable au même endroit dans le dossier "__[RocketStats_images](#informations)__".

Ces pages HTML changeront automatiquement l'image en fonction des fichiers texte générés par le plugin.

## En jeu

Abordons maintenant les thèmes en jeu, qui sont entièrement modifiable (en plus des réglages du menu).

Toutes les données du thème sont fournies au plugin par un fichier JSON (qui est un simple fichier texte structuré).

### Elements

Nous avons autorisé 3 types d'éléments différents que vous pouvez déplacer librement sur l'écran:
- __Textes__ (avec variables),
- __Formes__ (ex: rectangle, triangle, ...),
- __Images__ (animations prochainement supportés).

### Thèmes supplémentaires

Vous pouvez ajouter plusieurs thèmes à RocketStats dès à présent:
- Rendez-vous à cette adresse: [[https://github.com/Arubinu/RocketStats_themes]],
- Cliquez sur le bouton vert "__Code__" puis sur "Download ZIP",
- Dans le menu RocketStats dans Rocket League, cliquez sur le bouton "__Ouvrir le dossier__",
- Ouvrez le dossier "__RocketStats_themes__",
- Ouvrez parallèlement le ZIP précédemment téléchargé,
- Prenez tous les dossiers contenu dans le ZIP (tel que Marker),
- Glissez-les dans le dossier "__RocketStats_themes__".

Pour que les thèmes s'affichent dans la liste du menu de RocketStats (s'il est déjà lancé), cliquez sur le bouton "__A__" et consultez la liste des thèmes.

### Créer un thème

Pour créer un thème, commencez par créer un dossier dans "__[RocketStats_themes](#informations)__" avec le nom que vous souhaitez. Dans ce dossier, créer un fichier texte nommé "__config.json__" (si vous n'affichez pas les extensions, affichez-les pour vérifier que le fichier ne s'appel pas "__config.json.txt__") qui contiendra toutes les données et éléments du thème.

Exemple de dossier d'un thème:
```
dossier_du_theme
├─── fonts
│    └─── Arial.ttf
├─── images
│    └─── background.png
├─── config.json
└─── screenshot.png
```

Voici un exemple de fichier de thème vide, nous ajouterons les éléments par la suite:

```json
{
	"author":	"Arubinu42",
	"version":	"v1.0.0",
	"date":		"07/29/2019",
	"x":		0.0,
	"y":		0.0,
	"width":	576,
	"height":	40,
	"font":		["myfont.ttf", 42],
	"scale":	1.0,
	"opacity":	1.0,
	"elements": [
	]
}
```

Vous trouvez le nom de l'auteur du thème (vous), sa version et sa date, etc...:
- `x`: position sur l'axe X (réglable depuis l'interface, en pourcentage de __0.0__ à __1.0__ ou en calcul)
- `y`: position sur l'axe Y (réglable depuis l'interface, en pourcentage de __0.0__ à __1.0__ ou en calcul),
- `width`: taille sur l'axe X (permet d'utiliser les pourcentages sur les éléments),
- `height`: taille sur l'axe Y (permet d'utiliser les pourcentages sur les éléments),
- `font`: si vous souhaitez utiliser une police d'écriture, format: `[{nom}, {taille}]`, le nom est le nom de la police dans le dossier "__fonts__" et la taille est la taille de base de la police (vous pouvez utiliser "__scale__" pour la changer avec des pourcentages),
- `scale` [0 - 10 +/- 0.001]: zoom (réglable depuis l'interface),
- `rotate` [-180 - 180 +/- 0.01]: inclinaison (réglable depuis l'interface),
- `opacity` [0 - 1 +/- 0.01]: transparence (plus ou moins visible, réglable depuis l'interface).
- `elements`: inclura les [éléments](#elements) du thème (ajoutez une nouvelle ligne après celle-ci pour séparer les crochets ouvrant et fermant pour y ajouter les éléments et doivent être séparés par une virgule).

### Modifier un thème

#### Avertissement

__Si vous modifiez un thème de base (ceux fourni et non les thèmes supplémentaires), une mise à jour les réinitialisera.<br />Pour éviter ça, renommez le dossier du thème, ce qui en fera un thème à part entière.__

#### Paramètres

Chaque élément a ses propres paramètres, en voici quelques-uns:
- `visible` [true|false]: permet de forcer le masquage d'un élément, en le mettant à "__false__",
- `name`: le nom n'est pas important pour le moment, mais prévoyez de différencier vos éléments pour les versions ultérieures,
- `value`: est souvent utilisé pour les textes, et peut inclure des [variables](#text),
- `align` [left|center|right]: prend trois valeurs pour l'alignement horizontal,
    - `left`: alignement à gauche (valeur par défaut),
    - `center`: alignement à centré,
    - `right`: alignement à droite.
- `valign` [top|middle|bottom]: prend trois valeurs pour l'alignement vertical,
    - `top`: alignement en haut (valeur par défaut),
    - `middle`: alignement centré,
    - `bottom`: alignement en bas.
- `color` [rouge, vert, bleu[, alpha]]: le canal alpha est en pourcentage de __0.0__ à __1.0__,
- `fill`: couleur de remplissage d'une forme (fonctionne de la même manière que "__color__"),
- `stroke`: couleur du contour d'une forme (fonctionne de la même manière que "__color__", celui-ci est centré donc dépasse à l'extérieur comme à l'intérieur en fonction de l'épaisseur),
- `rotate` [-180 - 180 +/- 0.01]: l'inclinaison s'ajoute à l'inclinaison globale (en degrés),
- `opacity` [0 - 1 +/- 0.01]: l'opacité s'ajoute à l'opacité globale, mais aussi de chaque couleur,
- `transform`: transformation du texte.
    - `upper`: converti en majuscules,
    - `lower`: converti en minuscules,
    - `capitalize`: première lettre de chaque mot en majuscule, le reste en minuscules.

Certains paramètres acceptent les calculs (pour vous permettre de jouer avec les pourcentages).

Les principaux paramètres qui acceptent les calculs sont (ce sont tous des entiers):
- `x`: position horizontale,
- `y`: position verticale,
- `width`: principalement utilisé pour le rectangle,
- `height`: principalement utilisé pour le rectangle,
- `x[0-9]` et `y[0-9]`: utilisé par exemple pour un triangle (__x1__, __y1__, __x2__, __y2__, etc...),
- `radius`: ces pourcentages sont basés sur la largeur.

Donc soit ils sont présentés directement avec un entier, soit ils sont entourés de guillemets (ce qui est utilisé pour les chaînes de caractères), prenez exemple sur les éléments ci-dessous.

#### Texte

Voici les variables acceptés (chaque variable dépend du mode sélectionné):
- `GameMode`: le mode de jeu actuel (__Duel__, __Chaos__, etc...),
- `Rank`: le rang actuel (__Gold III__, __Champion II__, etc...),
- `Div`: la division actuelle de votre rang (__Div. 4__, __Div .1__),
- `MMR`: vos points dans chaque mode de jeu (permet de calculer votre rang),
- `MMRChange`: la différence de MMR entre deux parties,
- `MMRCumulChange`: la différence totale cumulée du __MMR__,
- `Win`: le nombre de parties gagnés,
- `Loss`: le nombre de parties perdues,
- `Streak`: le nombre de parties gagnées ou perdues d'affilées,
- `Demolition`: le nombre de fois où vous détruisez des adversaires,
- `DemolitionsCumul`: le nombre de démolitions cumulées,
- `DemolitionsMatch`: le nombre de démolitions dans le match,
- `Death`: le nombre de fois où vous avez été détruit,
- `DeathCumul`: le nombre de fois où vous avez été détruit, cumulé,
- `DeathMatch`: le nombre de fois où vous avez été détruit du match.

Comme vous pouvez le voir, le texte comprend une variable précédée d'un titre. Vous pouvez l'arranger comme bon vous semble.

```json
{
	"name":			"mmr",
	"type":			"text",
	"value":		"My MMR: {{MMR}}",
	"x":			170,
	"y":			20,
	"align":		"right",
	"valign":		"middle",
	"color":		[ 255, 255, 255 ],
	"scale":		1.2
}
```

#### Image

Les images sont chargées à partir du dossier "__images__" dans le dossier du thème:

```json
{
	"name":			"background",
	"type":			"image",
	"file":			"background.png",
	"x":			0,
	"y":			0,
	"rotate":		45.0,
	"scale":		1.5
}
```

Cependant, il accepte également "__{{Rank}}__" qui remplacera cet élément par l'image correspondant à votre rang:

```json
{
	"name":			"rank",
	"type":			"image",
	"file":			"{{Rank}}",
	"x":			27,
	"y":			20,
	"align":		"center",
	"valign":		"middle",
	"scale":		0.85
}
```

À noter que vous pouvez modifier la couleur de l'image avec "__color__".

#### Ligne

Les lignes fonctionnent en précisant le point de départ et le point final d'une ligne.

Les paramètres "__x1__" et"__y1__" placent le premier point en largeur et en hauteur, "__x2__" et "__y2__" permet de faire la même chose avec le deuxième point.

```json
{
	"name":			"separator1",
	"type":			"line",
	"x1":			"170px + 13px",
	"y1":			8,
	"x2":			"170px + 13px",
	"y2":			"100% - 8px",
	"color":		[ 255, 0, 0, 0.1 ],
	"scale":		2.5
}
```

#### Triangle

Semblables aux lignes, les triangles sont constitués de points, mais cette fois il y en a trois.

```json
{
	"name":			"right_triangle",
	"type":			"triangle",
	"x1":			"100%",
	"y1":			0,
	"x2":			"100% + 40px",
	"y2":			0,
	"x3":			"100%",
	"y3":			"100%",
	"fill":			[ 0, 0, 0, 0.82 ],
	"stroke":		false
}
```

#### Rectangle

Dans cet exemple, le rectangle prendra toute la taille spécifiée pour le thème. Le paramètre "__rounding__" applique un arrondi sur les coins du rectangle.

```json
{
	"name":			"box",
	"type":			"rectangle",
	"x":			0,
	"y":			0,
	"width":		"100%",
	"height":		"100%",
	"rounding":		5,
	"fill":			false,
	"stroke":		[ 127, 127, 127, 0.5 ]
}
```

#### Cercle

Les cercles sont particuliers car ils ont des arrêtes, ce qui permet de faire par exemple des octogones. La position est bien entendu le centre du cercle.

```json
{
	"name":			"box",
	"type":			"rectangle",
	"x":			0,
	"y":			0,
	"radius":		20,
	"segments":		12,
	"fill":			[ 127, 127, 127, 0.5 ],
	"stroke":		[ 255, 0, 0, 1.0 ]
}
```

#### Camembert

Les camemberts vous permettent de créer un cercle inachevé avec des valeurs en degrés (__angle-min__ et __angle-max__). Le reste reprend le même fonctionnement que les cercles.

```json
{
	"name":			"quart",
	"type":			"pie_chart",
	"x":			0,
	"y":			"50%",
	"angle-min":	45,
	"angle-max":	180,
	"radius":		50,
	"segments":		32,
	"fill":			[ 255, 0, 0, 0.5 ],
	"stroke":		[ 0, 255, 0, 1.0 ]
}
```

### Quoi d'autre

Il y a quelques paramètres supplémentaires qui peuvent être utilisés dans certains cas:
 - `sign`: prend comme valeur le nom d'une variable (sans les accolades) et permet d'ajouter le signe positif sur la variable spécifiée,
 - `chameleon`: identique à "__sign__", celui-ci passera du vert au rouge si la variable est positive ou négative.
