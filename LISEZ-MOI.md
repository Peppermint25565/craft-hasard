# Jouer sur le serveur « Craft Hasard »

Sur ce serveur, les recettes sont mélangées : deux planches ne donnent plus forcément des bâtons. À vous de
redécouvrir quoi donne quoi. L'**Arbre des crafts** est l'écran qui garde la trace de tout ce que les joueurs de la
carte ont découvert, avec le nom de celui qui l'a trouvé en premier.

Un petit installateur prépare tout dans Horizon Launcher : une instance « Craft Hasard » avec le mod du serveur et
la bonne version du jeu. Ensuite, elle se met à jour toute seule avant chaque partie. Comptez cinq minutes.

## 1. Ce qu'il faut

- **Horizon Launcher**, installé depuis https://playhorizon.dev/download, ouvert au moins une fois, avec votre
  compte Minecraft connecté.
- Environ **2 Go libres** sur le disque (une version du jeu occupe environ 1 Go).
- Windows 64 bits ou Linux. Le jeu n'existe pas pour macOS.
- Sous Linux seulement : **Python 3** (la commande `python3 --version` doit répondre ; sinon, installez le paquet
  `python3` de votre distribution).
- L'**adresse du serveur**, que l'hôte vous donne en privé.

## 2. Télécharger l'installateur

- Windows : https://github.com/Peppermint25565/craft-hasard/releases/latest/download/installer-craft-hasard.bat
- Linux : https://github.com/Peppermint25565/craft-hasard/releases/latest/download/installer-craft-hasard.sh

Le navigateur peut se méfier de ce fichier, peu téléchargé. Dans Edge, ouvrez le menu **…** du téléchargement et
choisissez **Conserver** ; si Edge insiste, cliquez sur **Afficher plus**, puis sur **Conserver quand même**. Dans
un autre navigateur, choisissez de conserver le fichier.

## 3. Installer

Fermez d'abord Horizon Launcher (sa fenêtre, et le jeu s'il est ouvert). L'installateur attend qu'il soit fermé.

**Windows.** Double-cliquez sur `installer-craft-hasard.bat`. Si Windows affiche « Windows a protégé votre
ordinateur », cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

**Linux.** Ouvrez un terminal dans le dossier du fichier, puis tapez :

```
sh installer-craft-hasard.sh
```

L'installateur vous demande l'adresse du serveur : collez celle que l'hôte vous a donnée, puis appuyez sur Entrée.
La première fois, il fait télécharger la version du jeu du serveur par Horizon Launcher (environ 80 Mo) : cela peut
prendre quelques minutes. Il se termine par « C'est prêt ».

Relancer l'installateur ne casse rien : il ne refait que ce qui manque. C'est aussi la façon de réparer.

## 4. Jouer

Ouvrez Horizon Launcher : l'instance **Craft Hasard** est sélectionnée. Cliquez sur **Jouer**, puis, dans le jeu,
**Multijoueur** : le serveur « Craft Hasard » est déjà dans la liste. Sélectionnez-le et cliquez sur **Rejoindre**.
Si vous n'aviez pas l'adresse pendant l'installation, relancez l'installateur quand vous l'avez : il la demande
de nouveau.

Jouez toujours avec l'instance Craft Hasard : vos autres instances ne sont pas modifiées, et le mod n'y est pas.

## 5. Mises à jour automatiques

Avant chaque partie, Craft Hasard vérifie en quelques secondes s'il y a du nouveau : un mod mis à jour, ou une autre
version du jeu sur le serveur. Sans internet, le jeu démarre normalement avec ce qui est déjà installé.

Quand le serveur change de version du jeu, le « Jouer » suivant télécharge d'abord cette version si elle manque
(environ 80 Mo) : comptez quelques minutes. Une petite fenêtre (Windows) ou une notification (Linux) l'annonce.
Sous Windows, le bouton du lanceur reste alors sur « Preparing Java jars… », sans progression : patientez, sans
cliquer sur le petit bouton carré **Arrêter**. Puis la partie ne démarre pas tout de suite : le lanceur affiche une
erreur en anglais (« The pre-launch command failed (exit 10)… »). C'est normal : la nouvelle version vient d'être
choisie. **Appuyez de nouveau sur Jouer.** Sous Windows, une petite fenêtre le rappelle ; sous Linux, une
notification.

Il peut arriver qu'ensuite le lanceur affiche à tort « version manquante » ou propose de réinstaller : **Jouer**
marche quand même. Fermer et rouvrir le lanceur fait disparaître ce message.

## 6. Dans le jeu : l'Arbre des crafts

En jeu, appuyez sur **J**. Quand l'inventaire ou l'établi est ouvert, un bouton vert **Arbre** à droite fait la
même chose.
La commande `/arbre` rappelle la touche et le nombre de recettes découvertes.

Dans l'arbre : molette pour zoomer, glisser pour se déplacer, survol d'un objet pour voir sa recette et qui l'a
découverte, clic pour voir toute sa chaîne de fabrication, champ de recherche par nom en haut. Échap pour fermer.

**Crafts possibles.** En haut de l'arbre, la pastille **? n POSSIBLES** (ou **Ctrl+P**) ouvre la liste des recettes
que personne n'a encore réalisées sur la carte, mais que l'on peut déjà tenter : tous leurs ingrédients sont
débloqués. Un objet est débloqué dès qu'un joueur de la carte l'a eu dans son inventaire, ou qu'une découverte l'a
donné ; la liste est donc la même pour tous. Chaque ligne montre le poste et les ingrédients ; le résultat reste
caché sous un **?** jusqu'à ce que quelqu'un réalise la recette, qui rejoint alors l'arbre. Survolez une ligne pour
voir la recette en grand à droite. Les onglets séparent les postes ; **NOUVEAUX** et un petit carré orange signalent
ce qui est apparu depuis votre dernière visite. Ici, le champ de recherche cherche parmi les ingrédients. Sous la
fiche d'un objet de l'arbre, le lien « n crafts possibles › » apparaît quand cet objet sert à au moins un craft
possible, et ne montre que ces recettes. **Échap** efface la recherche, puis revient à l'arbre.

Pour changer la touche : **Options…**, **Contrôles…**, **Assignation des touches…**, tout en bas de la liste,
rubrique « Arbre des crafts », ligne « Ouvrir l'arbre des crafts ».

À savoir : le tailleur de pierre, la table de forgeron et les potions gardent leurs recettes habituelles. Le livre
de recettes du jeu ne montre une recette mélangée qu'après que vous l'avez réalisée vous-même ; l'arbre, lui, montre
ce que tous les joueurs ont découvert.

## 7. Si ça ne marche pas

| Ce que vous voyez | Ce que ça veut dire | Quoi faire |
| --- | --- | --- |
| « The pre-launch command failed (exit 10) » | La version du jeu vient de changer | Appuyez de nouveau sur **Jouer** |
| « impossible d'installer la version … de Horizon » (petite fenêtre sous Windows, notification sous Linux) | La nouvelle version du jeu n'a pas pu être téléchargée (pas d'internet, ou version retirée du miroir) | Réessayez plus tard ; si le message revient, prévenez l'hôte |
| « Your mods don't match this server's » | Le mod n'est pas à jour chez vous | Relancez l'installateur, puis **Jouer** |
| « incompatible payload arbre_des_crafts:etat … » | Votre mod est plus ancien que celui du serveur | Relancez l'installateur, puis **Jouer** |
| « Craft Hasard prépare les recettes de ce monde. Réessaie dans quelques secondes. » | Le serveur vient de démarrer | Attendez quelques secondes et réessayez |
| « Vous n'êtes pas sur la liste blanche de ce serveur ! » | Votre pseudo n'est pas inscrit | Donnez votre pseudo exact à l'hôte, qui l'inscrira |
| La touche J ne fait rien | Le mod n'est pas chargé, ou la touche a été changée | Regardez l'écran **Mods** du menu principal, puis l'assignation des touches |

Ce que fait Craft Hasard est noté dans un journal, avec tous ses messages, même ceux que le lanceur n'a pas
affichés : dans Horizon Launcher, ouvrez le dossier de l'instance (**Ouvrir le dossier de l'instance**), puis le
dossier `craft-hasard` : c'est le fichier `journal.txt`. Il ne contient ni mot de passe ni adresse ; vous pouvez
l'envoyer à l'hôte si quelque chose cloche.

## 8. Désinstaller

Dans Horizon Launcher, supprimez l'instance **Craft Hasard**. Attention : les mondes créés dans cette instance
partent avec elle. Vos autres instances ne sont pas touchées.

## 9. Ce que font les scripts

Ils ne demandent aucun droit d'administrateur et n'envoient aucune donnée vous concernant. Ils téléchargent
seulement les fichiers de Craft Hasard depuis GitHub (https://github.com/Peppermint25565/craft-hasard), dont ils
vérifient chaque empreinte, et demandent à Horizon Launcher d'installer la version du jeu depuis son miroir
officiel. Tout se passe dans l'instance Craft Hasard.
