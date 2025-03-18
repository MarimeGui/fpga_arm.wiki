# Day 1
17/09/2024

Nous nous sommes concertés sur la planification de l'architecture du microprocesseur qui sera implémenté en Verilog, le code tout en Anglais.

On a rappelé l'architecture du processeur et avons imaginé une série d'étapes pour construire le processeur, quels seront les problèmes futurs que nous allons rencontrer (interaction ALU et Register File) et comment nous allons commencer l'implémentation.

Nous avons une première idée des différentes étapes à effectuer pour avoir un microprocesseur fonctionnel:

0. Ecrire un petit programme test de comptage et l'assembler en ARM pour la charger dans une mémoire virtuelle
1. Système pour afficher les données sur les LED
2. Allumer une LED par instruction
3. Ecrire un ALU ainsi qu'un Register File et le "brancher" sur les différentes entrées
4. Ecrire le système de branching

Il faudra peut être écrire un petit programme pour télécharger du code assemblé directement vers la mémoire.

Nous nous limiterons aux instructions 16 bits pour l'instant.

Pour la prochaine scéance, nous commencerons par l'étape 0.

# Day 2

Nous avons écrit un petit code test ainsi que des scripts pour obtenir un fichier contenant seulement le code machine. Celui-ci est désormais disponible dans le repo assembly.

Pour charger ce code en mémoire, nous avons écrit un début de code pour une mémoire. Celui-ci pourra être transformé par un script pour contenir le fichier binaire précédemment généré.

Nous avons défini que nous utiliserons un bus d'adresses et de données de 32 bits.

Par ailleurs, nous définissons que le processeur foncitonnera en Little Endian pour correspondre à la STM32.

Au lieu de tester différentes parties de notre système via des LED, nous allons plutot utiliser un simulateur tel que ModelSim.

Nous avons commencé à définir les blocs ALU et EXECUTE ainsi que les interfaces de connexion. Pour cela, nous avons décidé d'utiliser un système de uOPs (micro-opérations) pour définir une table de correspondance entre l'Opcode ARM et les différentes parties de l'ALU.

![1000015313](https://github.com/user-attachments/assets/8191ffcd-14c0-4a9a-8b7f-bdac1339548f)

Pour la prochaine scéance, nous allons définir les uOPs (micro-opérations), terminer les définitions entre ALU et DECODE et commencer l'implémentation.

# Day 3

Nous commencons par reprendre le schéma bloc complet à implémenter.

Le Register File va permettre la lecture sur les alternances hautes du signal d'horloge, tandis que l'écriture depuis le résultat de l'ALU s'effectuera sur les alternances basses.

![1000015599](https://github.com/user-attachments/assets/1d0846c8-ac41-486d-941b-fb86c22dbb15)

Deux d'entre nous travaillent désormais sur l'ALU, celui-ci étant maintenant bien défini.

Pour la prochaine fois, il faut tester le code ALU sur ModelSim, définir les derniers blocs concernant les Flags, les registres liés à la mémoire tel que PC et LR, un système conditionnel pour changer les Flags ou non.

# Day 4

L'implémentation du ALU est terminée et testée via ModelSim.

![Screenshot 2024-10-08 163922](https://github.com/user-attachments/assets/99df652d-76c4-41d3-a073-926c313a254d)

Nous avons en parallèle coninué à retranscrire les instructions sur le Wiki.

Le Regsiter File a commencé à être implémenté, les tests en cours d'écriture.

Nous avons re-débattu sur le problème de la lecture puis la mise à jour des registres dans le Register File pendant une seule période, nous partons pour le moment sur l'utilisation des fronts descendants pour la lecture et les fronts montants pour l'écriture.

![1000015648](https://github.com/user-attachments/assets/b7992872-c8b2-48b6-a658-a1bd17e7dacd)

Pour la prochaine scéance, nous commencerons l'implémentation du bloc Decode.

# Day 5

Nous avons commencé l'écriture du bloc Decode, celui-ci fonctionne pour quelques instructions.

Ci-dessous la simulation Modelsim.

![image](https://github.com/user-attachments/assets/16305bba-1731-4fe6-8e59-c7e6ec334d59)

Nous nous sommes rendus compte qu'il était impossible de lire la prochaine instruction ainsi qu'une adresse mémoire (par exemple via un LDR) en même temps. Cela veut donc dire qu'il faut soit diviser la fréquence du processeur par 2, ce qui rendrait le processeur trop lent, soit prendre deux cycles d'horloge pour tout effectuer. Nous allons privilégier la seconde option car c'est ce qui est réellement implémenté sur un Cortex.

[Référence Instruction / Cycles Horloge](https://developer.arm.com/documentation/ddi0439/b/CHDDIGAC)

Nous nous sommes concertés sur la manière d'implémenter un cycle "stalling".

![1000015736](https://github.com/user-attachments/assets/244cb94b-eb6b-4672-a288-ed88de072ceb)

Pour la prochaine scéance, nous allons nous attarder au pipeline control.

# Day 6

Aujourd'hui, nous avons réfléchi au problèmes liés aux instructions liées à la mémoire, c'est à dire ```LDR``` et ```STR```.

Nous avons aussi réfléechi à une potentielle implémentation de ```PUSH``` et ```POP```, mais ces instructions nous semblent particulièrement compliquées à réaliser. Il sera potientiellement possible de les ajouter plus tard si le temps qu'il nous reste est suffisant.

La majorité du design est maintenant terminé. Il faut maintenant écrire le code de tous les modules !

Il faut aussi penser à écrire des tests utilisant plus de modules à la fois, pour vérifier leur compatibilité.

Pour la prochaine scéance, nous continurons à écrire de DECODE pour rajouter au moins toutes les instructions du LCM3. Nous essayerons aussi d'implémenter le FETCH.
![1000015817](https://github.com/user-attachments/assets/85de7912-ed3d-44bd-bbd0-6cf9264ab04f)
![1000015819](https://github.com/user-attachments/assets/25099d3f-eb43-4f53-8801-55a1431598bb)

# Day 7

En implémentant les instructions LDR et STR, dans le LCM3, nous nous sommes rendus compte que celles-ci sont en réalité les instructions avec un offset en immediate, celui-ci est simplement toujours nul. Nous allons implémenter l'instruction telle qu'indiquée dans les documentations officielles. En effet, si un assembleur "LCM3" venait à écrire cette instruction, elle sera de toute manière correctement exécutée.

Nous avons réussi à implémenter et tester le DECODE pour toutes les instructions du LCM3, ainsi que l'implémentation du contrôle de la parité SRAM, et autres codes relatifs à la RAM et la ROM.

Pour la prochaine séance, il est temps d'assembler les différentes sous-parties et de les tester comme un ensemble.

# Day 8

Pour démarrer la séance, nous avons voulu commencer par construire le bloc principal processeur avec les trois sous parties.

Or, nous nous sommes rendus compte que nous n'avions pas encore de bloc Fetch à utiliser, et en regardant les différents tableaux que nous avons dessiné jusqu'à présent, nous nous sommes penchés sur les signaux que ce bloc doit avoir.

Une chose en amenant une autre, nous avons une fois pour toute mis au clair notre stratégie pour les LDR, STR et Branch. Cela a au final pris presque toute la scéance.

Pas autant d'implémentation que voulu, mais le STR et LDR sont maintenant bien définis.

![1000015869](https://github.com/user-attachments/assets/5419fc4b-2f85-4708-afc2-f5b05f9f0e1a)
![1000015871](https://github.com/user-attachments/assets/f9d1ff8c-df0e-4f59-bc13-1a2fd236676e)


Pour la fois suivante, il faudrait terminer le Branch et ses conditions; ainsi que tous les signaux marqués sur le tableau. En parallèle, il faudrait écrire le FETCH, vu que celui-ci devrait maintenant être clair.

# Day 9

Aujourd'hui, nous avons beaucoup travaillé sur l'implémentation.

Un travail a été réalisé sur le Fetch ainsi que sur son Test bench avec une ROM basique.

Cela peut paraître comme étant peu de code, mais beaucoup de réflexion a eu lieu concernant l'utilisation des regsitres ou wires, temps montants contre descendants...

Il est clair que le Fetch ne fera que prendre les données venant actuellement du bus mémoire, sans logique particulière.
Le changement de la valeur PC se fera de manière externe au bloc Fetch, soit par le Register File qui incrémentera la valeur automatiquement, soit par un Branch qui peut complètement changer la valeur de PC.
Ainsi, l'adresse du bus mémoire sera simplement choisie en prenant la valeur actuelle du PC au moment de l'accès, celui-ci se faisant en décalé car sur un front d'horloge descendant.

En effet, la ROM a du être retravaillée car elle ne permettait pas les accès non-alignés sur 4 bytes, ce qui est essentiel dans notre design.
Aussi, elle travaille maintenant seulement sur les fronts descendants.

Il y a aussi eu des progrès sur les test benches Global et Decode/Execute.

Pour la prochaine séance, il faut finir la correction de la ROM (et appliquer celle-ci aux autres blocs RAM) et essayer de faire fonctionner l système global.

# Day 10

A l'annonce du compte rendu intermédiaire, nous allons pour le moment mettre de côté l'implémentation pour travailler sur le rapport.

# Day 11

Par rapport a ce qui a été dit lors de la soutenance orale, nous nou ssommes repenchés sur la structure même du processeur.

En effet, nous étions partis sur une architecture de type "Von Neumann", alors qu'il est beaucoup plus simple d'implémenter une architecture de type "Harvard".

Dans tous les processeurs modernes, l'architecture est de type "Von Neumann" du point de vue extérieur, cela permet de tout relier sur un seul bus.

Cependant, à l'intérieur du processeur, il existe bien deux mémoires pour les instructions et le données séparées, ce sont les "Instruction Cache" et "Data Cache".

Nous avons donc décidé de changer notre modèle pour celui de Harvard pour éviter de perdre plus de temps pour la synchronisation.

Il faut effectuer quelques changements, dont nous avons discuté pendant cette séance. Heureusement, le modèle étant plus simple, les modifications sont précises et relativement simples.

Il reste possible de revenir a une architecture "Von Neumann" si il nous reste du temps. Pour cela, il suffira de modifier les Instruction et Data caches.

![1000016167](https://github.com/user-attachments/assets/78308448-4322-46a5-a8ef-a0ad82cda77e)
![1000016169](https://github.com/user-attachments/assets/a9801905-0c8b-4501-8a13-e135b8b84b03)


Pour la prochaine séance, Théo travaillera sur le Data Cache, Nicolas sur le Instruction Cache, Léo le Decode et le Branch Condition Check et Guillaume sur le Reg File.

# Day 12

Comme prévu durant la dernière séance, nous avons implémenté ce sur quoi nous devions travailler.

On remarque l'avancée sur:
- Instruction Cache
- Branch Condition Check
- Data Cache
- Register File
- Decode
- Fetch

Avec les test benches associés, on s'assure d'un fonctionnement se rapprochant de celui désiré.

Il faut pour la prochaine séance relier les modules entre eux et tester a plus grande échelle.
Un problème que nous allons sûrement rencontrer est qu'il va falloir s'assurer de la compatibilité entre fronts montants et descendants sur tous les modules.

Un premier effort a été réalisé pour le module Execute, celui-ci n'est pas encore terminé. Il faudra adapter le test bench déjà existant, qui testait les modules individuellement.

Pour la prochaine fois, on continuera d'écrire les tests puis de tester à plus grande échelle. Il serait aussi intéressant de tester sur Vivado pour vois si il y a des différences avec ModelSim.

# Day 13

TODO: Merge Fetch et ICache

Nous avons débuté l'utilisation de Vivado et des tests sur vraie carte physique.

Aussi, le test bench Execute fonctionne pour les opérations arithmétiques basiques !

Il semble qu'il y ait un souci avec le BCC cependant. Il faudra le corriger la prochaine fois.

Il faut aussi terminer le test bench Execute afin de tester toutes les instructions et vérifier qu'elles fonctionnent.

# Day 14

Nous avons continué à débugger le testbench Execute, et nous sommes rendus compte de pas mal de soucis, surtout sur les valeurs d'initialisation et aussi ModelSim qui parfois décide de ne pas se mettre à jour.

Il y a un problème avec l'instruction MOV du r2 vers r3 dans le testbench, ou la valeur ne semble pas être copiée...

Puis par la suite, ou les mauvaises valeurs sont propagées depuis p0 et p1, sûrement un problème lié aux coups d'horloge.

# Day 15

Le problème a été corrigé, il s'agissait bien d'un problème au niveau des coups d'horloge. Pour remédier à cela, nous avons harmonisé tous les testbench et Negedge/Posedge.

![1000016261](https://github.com/user-attachments/assets/b19bbc53-5190-4928-ba9a-0d800a6abfe2)

Toutes les opérations basiques fonctionnent sur le testbench Execute, donc tout sauf les Branch. Le travail a commencé.

Petite erreur à corriger néanmoins sur LDR et STR, il semble que les deux instructions ont été inversés dans le Decode.

Par ailleurs, le testbench Decode+Execute est maintenant en développement.

Aussi, ne manquerait t-il pas un mécanisme pour éviter l'écriture sur les registres quand il n'y en a pas besoin ?

# Day 16

Pas mal de travail sur les testbenches DECODE et EXECUTE.

Tout semble fonctionner convenablement maintenant, bien que le Branch reste encore non testé, car il faut tester la machine en entier pour vérifier que tout se propage correctement.

Les tests sur carte physique continuent toujours, il semble y avoir quelques soucis sur l'ALU avec des sorties ne correspondant pas à ce qui est attendu.

Des recherches ont commencé pour l'intégration d'un uP Microblaze pour tester la communication en interne.

Pour la prochaine fois, il faudra créer un module regroupant toutes les sous parties (FETCH, DECODE et EXECUTE) et créer un testbench pour celui-ci.

# Day 17

On continue d'implémenter les dernières lignes de code, aujourd'hui assemblage du FETCH DECODE EXECUTE en un seul module CPU et vérification interactions FETCH et I-Cache.

Par ailleurs, il y a eu une petite correction du test bench D-Cache.

Pour avoir un retour lorsque le microprocesseur sera sur une carte FPGA, un GPIO basique a été mis en place.

Pour la communication en série, on essaye de simuler grâce au Microblaze et un module série. Il y a eu quelques soucis concernant la synthèse.

La semaine prochaine, nous recevrons un tutoriel Microblaze pour utiliser un CPU de test.

Pour la semaine prochaine, il faut terminer le code du CPU global, effectuer les derniers tests ModelSim.
Il va falloir aussi commencer le compte rendu et la présentation.

![1000018451](https://github.com/user-attachments/assets/df8740bf-9153-4264-82ba-074b8e5b1a6d)

# Day 18

Nous avons enfin mis les tests de Branch dans le CPU testbench. Après une petite correction du ICache, le CPU semble fonctionner !

Peut-être aurons nous des soucis pour avec des écritures et lectures concurrentes lors des tests physiques.

Un petit chenillard a été écrit, il sera utile pour le test sur carte.

Il reste un reset à mettre en place, lors de l'envoi d'un nouveau code au CPU.

Il faut envoyer le document d'auto évaluation avant Dimanche soir.