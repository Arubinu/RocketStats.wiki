<img src="../../blob/themes/images/logo.png?raw=true" width="120" align="left" alt="RocketStats logo">
<p align="justify">
This plugin is made for the PC version of <a href="https://www.rocketleague.com">Rocket League</a>, and needs <a href="https://bakkesmod.com">BakkesMod</a> to work. With it, you can display your online MMR and stats on your previous matchs (i.e. win, lose, current streak), whether in-game or in a streaming software (tested on OBS). Version 4 introduces themes and the ability to customize your own overlay, by using a <a href="https://wikipedia.org/wiki/JavaScript_Object_Notation">JSON</a> file.
<br><br>
Come join us on our <a href="https://discord.gg/weBCBE4">Discord</a>!
</p>

<table align="center">
  <tr>
    <td align="center" colspan="2"><b>2 ways of downloading RocketStats</b></td>
  </tr>
  <tr>
    <td align="center"><img src="https://bp-prod.nyc3.digitaloceanspaces.com/site-assets/static/bm-transparent.png" width="100" alt="BakkesMod"></td>
    <td align="center"><img src="https://github.com/fluidicon.png" width="100" alt="GitHub"></td>
  </tr>
  <tr>
    <td><a href="https://bakkesplugins.com/plugins/view/30">Download with BakkesMod</a></td>
    <td><a href="https://github.com/Arubinu/RocketStats/releases">Download with GitHub</a></td>
  </tr>
</table>

# Shortcuts

To add hotkeys, you need to:

- Open the bakkesmod settings window by pressing "**F2**"
- Go to "**Bindings**"
- Click on "**Add**"
- Click on "**None**"
- Press the key on your keyboard that you want to bind
- Double click on the first line of the list
- Type the command that you want to bind to that key
    - `togglemenu rocketstats`: hide IG overlay completely (with menu button)
    - `toggle cl_rocketstats_settings 0 1`: hide RS menu only
- Double click on "**Save**"

# Menu

<div align="center"><img src="../../blob/themes/images/FRA/button.png?raw=true" alt="RocketStats Menu Icon"></div>
<br>

The menu is toggled using the RS logo visible on the left on the "**Play**" button. You can display it while in a match by entering the RL pause menu and pressing "**Resume game**".

## 1st part

<div align="center"><img src="../../blob/themes/images/FRA/menu-top.png?raw=true" alt="1st part"></div>
<br>

1. By ticking this box, you will enable output files. You can use these to integrate RS data into your stream by using a third-party software (i.g. OBS).<br>***Note:*** Check the `Capture third-party overlays` box on the OBS game capture to make the RS overlay visible to your viewers.
1. Choose how do you want to display your stats
    - **Session**: Data will be zeroed when you start RL and the plugin is loaded
    - **Gamemode**: Same as "**Session**" but stats are separated between each mode
    - **Always**: Stores stats to be kept even if you close your game,
    - **Always by Gamemode**: Same as "**Always**" and "**Gamemode**" combined.
1. Every themes are listed here, choose the one you want to display
1. Set the position, size, tilt and transparency of the theme.<br>By clicking on the buttons, you will enable the precise mode which you can use to set the associated value pixel-perfect.

## 2nd part

<div align="center"><img src="../../blob/themes/images/FRA/menu-bottom.png?raw=true" alt="2nd part"></div>
<br>

1. Ticking this box will enable InGame overlay.
1. Open RocketStats folder to manage installed themes and view OBS files.
1. Reload current theme file from disk (**A** button reloads all themes to add or delete some)
1. Reset all saved stats
1. Additional settings:
    - **Display in menu**: Display overlay in a menu (when not in a match)
    - **Display in match**: Display overlay in a match
    - **Display precision**: Display floating-point value instead of integers for the MMR MMRChange and MMRChangeCumul
    - **Preview Rank**: Display your current rank in ranked gamemodes
    - **Replace MMR by MMRChange**: Replace MMR data by MMRChange on the overlay without changing the config file
    - **Remplace MMRChange by MMR**: Replace MMRChange data by MMR on the overlay without changing the config file
1. Choose files to display while updating values (untick unused files to prevent overuse of your disk)
1. Remplace values by "**##**" if you don't want to show it (useful for Twitch predictions)

# Themes

## Streaming Software

We use OBS in this wiki but other similar software also works.<br>To display the overlay on [OBS](https://obsproject.com) with a **Game capture** source, you need to check that the `Capture third-party overlays` is ticked.

You can also use the given files to create your own overlay directly into OBS.

### Methods

Here is 2 examples of OBS overlays to get you started :
 - **[Overlay4RocketStats](https://github.com/Arubinu/Overlay4RocketStats)**: Theme based on a **Browser** source
 - **[Video by Rimey](https://drive.google.com/file/d/15ye_Iq-1lK_dkQKQvk_Ia5EwbTNEiViG/view?usp=sharing)**: Steps to use this overlay follows. Font used is [Azonix Regular](https://www.dafont.com/azonix.font). Video by [Rimey](https://twitter.com/Rimey_).

### Video

<div align="center"><img src="../../blob/themes/images/designbyrimey.png?raw=true" alt="Preview overlay by Rimey_"></div>

To add Rimey's video, you will have to download the video (linked above), add a "**Media**" source (select the downloaded video on your computer) and check the "**Local file**" box.
If this isn't the case, tick the box to loop the video.

### Data

<div align="center"><img src="../../blob/themes/images/files.png?raw=true" alt="RocketStats files"></div>

Now you need to add a "**Text**" source and tick the first box "**Read from file**" to select a RocketStats generated file. You can simply Drag and Drop the files from your explorer to your OBS scene to add them.

You can use the "**Open folder**" button in the RS menu to directly open the folder with all the available text files.
Path should be "**%appdata%\bakkesmod\bakkesmod\data\RocketStats**" on Windows.

To change the pont of the text sources, search for "**font**" in the Windows search bar and open "**Font settings**". From there, you can drag and drop the font you want to use to install it. Restart OBS and select the newly installed font in your text sources.

### Images

<div align="center"><img src="../../blob/themes/images/rank.png?raw=true" alt="Images"></div>

##### TODO

Nous mettons aussi à disposition deux fichiers HTML qui sont à ajoutés avec une source de "**Navigateur**" dans OBS, mais vous pouvez aussi glisser ces pages dans le logiciel. Ils sont trouvable au même endroit dans le dossier "**[RocketStats_images](#informations)**".

Ces pages HTML changeront automatiquement l'image en fonction des fichiers texte générés par le plugin.

## En jeu

Abordons maintenant les thèmes en jeu, qui sont entièrement modifiable (en plus des réglages du menu). Toutes les données du thème sont fournies au plugin par un fichier JSON (qui est un simple fichier texte structuré).

Vous avez trois types d'éléments que vous pouvez modeler, des textes (avec variables), des formes (rectangle, triangle, etc...), et des images (prochainement animées).

### Créer un thème

Pour créer un thème, commencez par créer un dossier dans "**[RocketStats_themes](#informations)**" avec le nom que vous souhaitez. Dans ce dossier, créer un fichier texte nommé "**config.json**" (si vous n'affichez pas les extensions, affichez-les pour vérifier que le fichier ne s'appel pas "**config.json.txt**") qui contiendra toutes les données et éléments du thème.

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
 - `x` et `y`: position (réglable depuis l'interface puis, en pourcentage de **0.0** à **1.0** ou en calcul),
 - `width` et `height`: taille (permet d'utiliser les pourcentages sur les éléments),
 - `font`: si vous souhaitez utiliser une police d'écriture spécifique (contient le nom dans le dossier "**fonts**" ainsi que la taille de base une fois importé),
 - `scale`: zoom (réglable depuis l'interface),
 - `rotate`: inclinaison (réglable depuis l'interface),
 - `opacity`: transparence (plus ou moins visible, réglable depuis l'interface).

"**elements**" quand à lui, inclura les textes, formes, et images. Ajoutez une nouvelle ligne après celle-ci pour séparer les crochets ouvrant et fermant. Vous allez maintenant pouvoir ajouter les éléments qui sont présentés ci-dessous (ceux-ci doivent être séparés par une virgule).

### Modifier un thème

#### Élements

Chaque élément a ses propres paramètres, en voici quelques-uns:
 - `visible`: permet de forcer le masquage d'un élément, en le mettant à "**false**" (**true** ou **false**),
 - `name`: le nom n'est pas important pour le moment, mais prévoyez de différencier vos éléments pour les versions ultérieures,
 - `value`: est souvent utilisé pour les textes, et peut inclure des variables (exemple: **{{MMR}}**),
 - `align`: prend trois valeurs pour l'alignement horizontal (**left**, **center**, **right**),
 - `valign`: prend trois valeurs pour l'alignement vertical (**top**, **middle**, **bottom**),
 - `color`: cette couleur est au format RGB ou RGBA (le canal alpha est en pourcentage de **0.0** à **1.0**),
 - `fill`: couleur de remplissage d'une forme (fonctionne de la même manière que "**color**"),
 - `stroke`: couleur du contour d'une forme (fonctionne de la même manière que "**color**", celui-ci est centré donc dépasse à l'extérieur comme à l'intérieur en fonction de l'épaisseur),
 - `rotate`: l'inclinaison s'ajoute à l'inclinaison globale (en degrés de **-180.0** à **180.0**),
 - `opacity`: l'opacité s'ajoute à l'opacité globale, mais aussi de chaque couleur (pourcentage de **0.0** à **1.0**),
 - `transform`: si vous souhaitez mettre votre texte en majuscule, en minuscule ou uniquement la première lettre de chaque mot (**upper**, **lower**, **capitalize**).

Certains paramètres acceptent les calculs (pour vous permettre de jouer avec les pourcentages).

Les principaux paramètres qui acceptent les calculs sont (ce sont tous des entiers):
  - `x`: position horizontale
  - `y`: position verticale
  - `width`: principalement utilisé pour le rectangle
  - `height`: principalement utilisé pour le rectangle
  - `x[0-9]` et `y[0-9]`: utilisé par exemple pour un triangle (**x1**, **y1**, **x2**, **y2**, etc...)
  - `radius`: ces pourcentages sont basés sur la largeur

Donc soit ils sont présentés directement avec un entier, soit ils sont entourés de guillemets (ce qui est utilisé pour les chaînes de caractères), prenez exemple sur les éléments ci-dessous.

#### Texte

Voici les variables acceptés (chaque variable dépend du mode sélectionné):
 - `GameMode`: le mode de jeu actuel (**Duel**, **Chaos**, etc...),
 - `Rank`: le rang actuel (**Gold III**, **Champion II**, etc...),
 - `Div`: la division actuelle de votre rang (**Div. 4**, **Div .1**),
 - `MMR`: vos points dans chaque mode de jeu (permet de calculer votre rang),
 - `MMRChange`: la différence de MMR entre deux parties,
 - `MMRCumulChange`: la différence totale cumulée du **MMR**,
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

Les images sont chargées à partir du dossier "**images**" dans le dossier du thème:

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

Cependant, il accepte également "**{{Rank}}**" qui remplacera cet élément par l'image correspondant à votre rang:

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

À noter que vous pouvez modifier la couleur de l'image avec "**color**".

#### Ligne

Les lignes fonctionnent en précisant le point de départ et le point final d'une ligne.

Les paramètres "**x1**" et"**y1**" placent le premier point en largeur et en hauteur, "**x2**" et "**y2**" permet de faire la même chose avec le deuxième point.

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

Dans cet exemple, le rectangle prendra toute la taille spécifiée pour le thème. Le paramètre "**rounding**" applique un arrondi sur les coins du rectangle.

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

Les camemberts vous permettent de créer un cercle inachevé avec des valeurs en degrés (**angle-min** et **angle-max**). Le reste reprend le même fonctionnement que les cercles.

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
 - `chameleon`: identique à "**sign**", celui-ci passera du vert au rouge si la variable est positive ou négative.
