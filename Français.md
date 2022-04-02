<img src="../blob/themes/images/logo.png?raw=true" width="120" align="left" alt="" />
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

# Raccourcis

Pour ajouter des raccourcis clavier (si vous en avez l'utilité), voici la démarche à suivre.

Affichez le menu BakkesMod en appuyant sur "__F2__" puis se rendre dans l'onglet "__Bindings__".
Cliquez ensuite sur "__Add__", puis sur __None__ et appuyez sur la touche que vous souhaitez utiliser.

Pour finir, double-cliquez sur la première ligne de la liste, tapez une des commandes ci-dessous, avant de cliquer deux fois sur "__Save__":
 - __Masque l'intégralité du plugin__ (bouton de menu inclus): `togglemenu rocketstats`
 - __Masque uniquement le menu__: `toggle cl_rocketstats_settings 0 1`

# Menu

## Accéder au menu

<div align="center"><img src="../blob/themes/images/FRA/button.png?raw=true" alt="" /></div>
<br />

Le menu s'affiche et se masque en cliquant sur le logo de RocketStats visible à gauche du bouton "__Jouer__". Il est tout à fait possible de l'afficher pendant une partie en affichant le menu pause et cliquant sur le bouton "__Reprendre la partie__".

## Première partie

<div align="center"><img src="../blob/themes/images/FRA/menu-top.png?raw=true" alt="" /></div>
<br />

1. En cochant cette case, vous activez l'écriture des fichiers, vous permettant d'afficher les données de l'overlay dans une application tierce. Pensez à cocher la case "__Capturer les surcouches tierces__" sur la capture de jeu OBS, pour que RocketStats soit visible aux spectateurs.
2. Choisissez le mode des informations à utiliser:
    - __Session__: Les données sont remises à zéro au lancement du jeu ou l'activation du plugin,
    - __Mode de Jeu__: De la même façon que "__Session__", mais chaque mode de jeu possède ses informations,
    - __Toujours__: Conserve les informations même lorsque le jeu est relancé,
    - __Toujours par Mode de Jeu__: De la même façon que "__Toujours__", mais chaque mode de jeu possède ses informations.
3. Tous les thèmes sont listés ici, choisissez celui à afficher,
4. Réglez la position, la taille, l'inclinaison, ou encore la transparence du thème. En cliquant sur le bouton de chacun d'eux, vous activez le mode de réglage fin, qui vous permettra de régler la valeur au pixel.

## Deuxième partie

<div align="center"><img src="../blob/themes/images/FRA/menu-bottom.png?raw=true" alt="" /></div>
<br />

1. En cochant cette case, vous activez l'overlay in-game, ce bouton n'interfère pas avec l'écriture des fichiers,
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
Pour afficher l'overlay in-game sur [OBS](https://obsproject.com) lors de l'utilisation d'une source de "__Capture de jeu__", pensez à cocher "__Capturer les surcouches tierces__". Dans le cas contraire vous pourrez choisir d'en avoir un pour vous in-game, et un autre sur OBS pour vos spectateurs.

### Méthodes

Le design présent sur OBS est à votre convenance, mais nous vous proposons deux solutions:
 - __[Overlay4RocketStats](https://github.com/Arubinu/Overlay4RocketStats)__: Vous propose un système de thèmes à partir d'une source de __Navigateur__,
 - __[Vidéo par Rimey](https://drive.google.com/file/d/15ye_Iq-1lK_dkQKQvk_Ia5EwbTNEiViG/view?usp=sharing)__: Vous devrez suivre les étapes dans ce cas. La police utilisée [Azonix Regular](https://www.dafont.com/azonix.font). Page [Twitter](https://twitter.com/Rimey_) de Rimey.

### Design

<div align="center"><img src="../blob/themes/images/designbyrimey.png?raw=true" alt="" /></div>
<br />

Pour ajouter la vidéo de Rimey, il vous faudra ajouter une source "__Média__" et y sélectionner le fichier vidéo précédemment téléchargée après avoir coché la case "__Fichier local__".
Si ce n'est pas le cas, cochez la case permettant de lire la vidéo en boucle.

### Informations

<div align="center"><img src="../blob/themes/images/files.png?raw=true" alt="" /></div>
<br />

Maintenant il vous reste à ajouter une source "__Texte__" en cochant la première case à cocher "__Lire depuis un fichier__" pour choisir un des fichiers généré par RocketStats. Pour plus de simplicité, vous pouvez glisser les fichiers qui vous intéressent (un par un) directement dans la fenêtre d'aperçu d'OBS.

Vous pouvez facilement retrouver le dossier depuis le menu RocketStats dans le jeu Rocket League en cliquant sur "__Ouvrir le dossier__". Chaque fichier propose une information différente. Si vous ne souhaitez pas lancer Rocket League, le dossier se trouve généralement au chemin suivant "__%appdata%\bakkesmod\bakkesmod\data\RocketStats__".

Pour utiliser la police d'écriture utilisée par Rimey, cherchez "__Police__" avec l'outil de recherche Windows et ouvrez les "__Paramètres de police__", glissez ensuite les fichiers de police pour qu'ils soient installés sur le système d'exploitation. Relancez OBS et vous pourrez choisir la police d'écriture dans les propriétés de chaque source "__Texte__".

### Images

<div align="center"><img src="../blob/themes/images/rank.png?raw=true" alt="" /></div>
<br />

Nous mettons aussi à disposition deux fichiers HTML qui sont à ajoutés avec une source de "__Navigateur__" dans OBS, mais vous pouvez aussi glisser ces pages dans le logiciel. Ils sont trouvable au même endroit dans le dossier "__RocketStats_images__".

Ces pages HTML changeront automatiquement l'image en fonction des fichiers texte générés par le plugin.

