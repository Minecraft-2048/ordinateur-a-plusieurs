# Ordinateur à plusieurs

**Plusieurs souris, un seul PC.** Branche 2 à 4 souris sur un ordinateur Windows :
chaque souris reçoit son propre curseur, et plusieurs personnes peuvent se servir du même PC en même temps.

![Les curseurs des joueurs](assets/curseurs.png)

Chaque curseur est **la flèche de Windows elle-même** (même forme, même taille), recolorée, avec le numéro du joueur.
Au départ : joueur 1 bleu, 2 orange, 3 vert, 4 violet.

## Installation

1. Télécharge `MultiSouris.exe` dans les [Releases](../../releases/latest).
2. Lance-le : une icône avec deux curseurs apparaît près de l'horloge.
3. Branche une 2e souris et bouge-la : son curseur apparaît.

Il n'y a rien à installer (Windows 10 ou 11, .NET Framework 4 déjà présent dans Windows).
L'exe n'est pas signé : Windows SmartScreen peut afficher « Windows a protégé votre ordinateur » → *Informations complémentaires* → *Exécuter quand même*.

## Les souris

- Chaque joueur peut bouger, **cliquer** (gauche, droit, milieu, boutons de côté), faire un **glisser-déposer** et tourner la **molette**.
- Windows n'a qu'un seul vrai curseur : il va **au joueur qui bouge**. C'est lui qui voit les boutons s'allumer au survol
  (la croix rouge des fenêtres...), avec exactement la vitesse et l'accélération de Windows. Dès qu'il s'arrête un instant,
  ou qu'un autre joueur clique, le vrai curseur passe chez l'autre. Les joueurs qui ne l'ont pas gardent leur curseur dessiné ;
  celui qui l'a garde sa pastille de couleur à côté.
- Les petites secousses d'une main posée sur la souris ne comptent pas : seul un vrai geste fait changer le vrai curseur de main.
- **Plusieurs joueurs peuvent cliquer en même temps** : si le vrai curseur est occupé par le clic (ou le glisser-déposer)
  d'un autre joueur, le clic attend son tour (quelques millisecondes) et se fait à l'endroit exact où il a été fait.
- Les curseurs dessinés sont redessinés à chaque image de l'écran (60, 144 Hz...), pour qu'ils glissent sans à-coups.
- Ils vont **exactement à la vitesse du vrai curseur** : au premier lancement, l'appli mesure la courbe de vitesse de Windows
  (le curseur bouge tout seul une demi-seconde), puis la retient. Elle ne la remesure que si les réglages de la souris changent.

## Les claviers

Les claviers sont **partagés** : ils écrivent tous dans la dernière fenêtre cliquée.

Windows ne permet pas de réserver un clavier à un joueur sans pilote spécial : mesuré sur un vrai PC,
une touche retenue par un crochet bas niveau n'arrive jamais à Raw Input, donc on ne peut plus savoir de quel clavier
elle venait (pour les souris, l'information arrive quand même, c'est pour ça qu'elles marchent).
Les versions 1.1 à 1.3 essayaient quand même : dès que deux claviers servaient, la sécurité se déclenchait et coupait
aussi le mode plusieurs souris. C'est corrigé depuis la 1.4.0.

Pour qu'une 2e personne ait vraiment **son** clavier et **sa** souris, la seule solution sans pilote est une machine virtuelle
(VirtualBox, gratuit) à qui l'on confie une souris USB et un clavier USB.

## Le menu (clic droit sur l'icône)

Pour chaque joueur : **couleur**, **vitesse** et **taille du curseur dessiné**. « Tout remettre comme le curseur principal »
redonne la vitesse et la taille de Windows. Il y a aussi pause, oublier les autres souris, lancer avec Windows et quitter.

- **Ctrl+Alt+F12** : pause (toutes les souris redeviennent normales) / reprise.
- Une souris qui ne bouge pas pendant 10 minutes perd son curseur ; il revient dès qu'elle bouge.

## Sécurité

L'appli ne laisse jamais une souris bloquée :

- avec une seule souris, elle ne touche à rien ;
- si une souris n'est pas reconnue, elle repasse en mode normal ;
- si Windows débranche ses crochets, elle les remet et repasse en mode normal le temps qu'il faut ;
- devant une fenêtre « administrateur » (Gestionnaire des tâches...), elle repasse en mode normal le temps
  que cette fenêtre reste au premier plan. Pour que tout marche aussi dans ces fenêtres, lance `MultiSouris.exe` en administrateur.

## Comment ça marche

- **Raw Input** indique quelle souris a envoyé chaque geste. Les souris « gamer » qui se présentent
  en plusieurs morceaux (`MI_00`, `MI_01`...) sont regroupées en remontant jusqu'à l'appareil USB ou Bluetooth commun.
- Dès qu'il y a 2 joueurs, un crochet bas niveau (`WH_MOUSE_LL`) bloque les gestes des vraies souris.
  L'appli renvoie elle-même ceux du joueur qui a le vrai curseur (`SendInput`).
- Trois fils : un pour les crochets (il ne fait rien d'autre, pour répondre tout de suite à Windows même avec une souris à 1000 Hz),
  un pour Raw Input, et un pour l'icône et les curseurs dessinés (fenêtres transparentes toujours au premier plan).

## Compiler

```powershell
.\construire.ps1
```

Il utilise le compilateur C# livré avec Windows (`csc.exe` du .NET Framework 4), sans rien d'autre à installer.
`.\construire.ps1 -Relancer` arrête l'appli, recompile et la relance.

Journal pour le dépannage : créer un fichier vide `journal.on` à côté de `MultiSouris.exe` ; le journal s'écrit dans `journal.txt` à côté.
`MultiSouris.exe --essai` fait jouer deux fausses souris par les gestes marqués `0x7771` et `0x7772` (pour les tests).

## Licence

MIT
