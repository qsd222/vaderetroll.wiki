# VAdereTroll
En attendant que le site Valeurs Actuelles offre à ses lecteurs une gestion de commentaire digne de ce nom, je vous propose le script utilisateur _VAdereTroll_. En installant ce script, il devient alors possible au lecteur régulier de V.A de bloquer les commentateurs dont le seul objectif est de polluer le site. Pour ajouter cette fonctionnalité au site V.A, vous devrez dans un premier temps installer dans votre navigateur préféré le plugin TamperMonkey, puis dans un second temps tout simplement ouvrir l'URL du code source du script _VAdereTroll_, suite à quoi automatiquement TamperMonkey vous proposera d'intégrer ce script et sa fonctionnalité dans votre navigateur.

## Un mot sur la sécurité
Pour ceux qui ne connaissent pas TamperMonkey et qui rechigneraient à l'installer, il faut savoir que ce plugin est sûr et qu'il est employé depuis des années par des millions d'utilisateurs sur les principaux navigateurs, Chrome, Edge, Firefox.
Néanmoins ce plugin étant très puissant, puisqu'il permet d'installer des scripts sur son navigateur qui ensuite vont s'exécuter parallèlement à votre navigation, **ce qui signifie qu'il faut absolument se garder de faire n'importe quoi en installant dans TamperMonkey des scripts dont vous n'avez pas l'absolue certitude qu'ils ne sont pas malveillants**. Une personne malintentionnée pourrait très bien créer un script, avec lequel elle aurait la capacité de voler vos mots de passe lorsque vous les saisissez ou même de contrôler à distance votre navigateur. Soyez prudent n'installez que des scripts connus dont vous avez entière confiance. Pour tous les autres,  _VAdereTroll_ y compris, avant d'installer un script vous pouvez demander à un développeur de jeter un coup d'oeil sur le code source du script, il vous dira rapidement si le script est sûr ou si il est malveillant. **Le plugin TamperMonkey  n'est pas la source du danger, ce sont les scripts que vous installez dans TamperMonkey  qui peuvent l'être**. Alors soyez prudent avant d'installer un script et vérifiez qu'on est pas en train de vous manipuler!

## Installation de TamperMonkey 
TamperMonkey est un gestionnaire de script client, son rôle sera d'exécuter automatiquement le script _VAdereTroll_ chaque fois que vous naviguerez sur le site V.A. TamperMonkey est le gestionnaire de script le plus utilisé par les internautes mais vous pouvez très bien en installer un autre pour exécuter _VAdereTroll_.

Voici les liens du plugins TamperMonkey pour :
* Chrome : [https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=fr](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=fr)
* Firefox : [https://addons.mozilla.org/fr/firefox/addon/tampermonkey/](https://addons.mozilla.org/fr/firefox/addon/tampermonkey/)

Et pour finir le lien sur le site du projet : https://www.tampermonkey.net/

## Installation de VAdereTroll
L'installation du script est très facile, une fois que TamperMonkey a été ajouté à votre navigateur : 

1. ouvrez tout simplement ce lien [https://github.com/qsd222/vaderetroll/raw/main/script/vaderetroll.user.js](https://github.com/qsd222/vaderetroll/raw/main/script/vaderetroll.user.js) 
1. TamperMonkey doit alors s'activer et vous proposer d'installer ce script 
![tamper](https://github.com/qsd222/vaderetroll/blob/main/resources/tamper.png)
1. Validez l'installation en cliquant sur Install.

Et voilà, _VAdereTroll_ est installé et prêt à l'emploi!

## Utilisation de VAdereTroll
L'utilisation de _VAdereTroll_ est on ne peut plus simple. Bien évidemment, la fonctionnalité n'est active que sur le site web du journal V.A.
Quand vous affichez les commentaires, si un troll a laissé quelques traces indélicates, pour le bannir il vous suffit de faire un clic droit sur son nom. Un popup s'affiche, vous pouvez soit confirmer votre choix, soit sortir en cliquant sur cancel.
Une fois banni, les commentaires du troll seront masqués, mais son nom restera affiché, vous saurez ainsi qu'il est actif.
Une fois un troll banni, il vous est toujours possible de faire machine arrière. Là encore, un clic droit sur le nom, un popup vous proposera de réintégrer le commentateur.

