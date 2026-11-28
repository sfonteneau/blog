---
title: "Intel AC 7265 et Livebox 7 : quand un pilote de 2015 sauve la mise"
date: "2026-11-28"
slug: "intel-ac-7265-livebox-7-pertes-de-ping"
lang: "fr"
key: "intel-ac-7265-livebox-7"
---

Bonjour à tous,

Il y a quelque temps, j’ai récupéré quelques PC pour leur donner une seconde vie : remplacement des disques durs par des SSD et passage sous Windows 11.

Certains avaient déjà des soucis de Wi-Fi sans que je sache vraiment pourquoi. Je suis donc reparti sur une installation propre. Chez moi, tout fonctionnait très bien.

Sauf qu’une fois les PC rendus à leurs utilisateurs, les problèmes de Wi-Fi se sont multipliés.

Le plus bizarre, c’est que les machines restaient bien connectées au Wi-Fi. Par contre, un simple ping vers la passerelle pouvait prendre **jusqu’à 3 secondes**, quand le paquet ne se perdait pas complètement. J’ai même relevé des taux de perte de l’ordre de 70 %.

Je récupère donc les PC, je les ramène chez moi… et là, plus aucun problème !

À force d’allers-retours, je finis par trouver le point commun : une **Livebox 7** et une carte Wi-Fi **Intel Dual Band Wireless-AC 7265 (révision C, REV_48)**.

Avec mon ancienne Livebox 5, aucun souci. Avec un partage de connexion depuis mon Fairphone 6, aucun souci non plus. Et les autres appareils fonctionnaient très bien sur la nouvelle Livebox.

## Quelques heures de recherche plus tard…

J’ai pratiquement passé en revue tous les paramètres avancés du pilote Intel : bandes 2,4 GHz et 5 GHz, largeur des canaux, modes 802.11a/b/g/n/ac, agressivité de l’itinérance, protection RTS/CTS, fusion des paquets, U-APSD, gestion de l’énergie, etc.

J’ai aussi testé plusieurs versions du pilote de la branche 18, y compris la dernière disponible pour cette révision, la **18.33.17.1**. Rien à faire.

À ce stade, j’ai pas mal sollicité ChatGPT. On a fait un paquet d’allers-retours, testé des réglages, fouillé les forums et même essayé un petit correctif communautaire trouvé sur GitHub.

À force, un peu démuni, j’ai fini par lui dire en gros : « Bon, maintenant tu te débrouilles, tu me trouves une solution ! »

Et c’est là qu’il a déterré deux discussions de 2016 sur les forums Intel :

- [Wireless-AC 7265 issue when connecting](https://community.intel.com/t5/Wireless/Wireless-AC-7265-issue-when-connecting/td-p/474335) : un utilisateur de la 7265 avait résolu ses problèmes de connexion en revenant au pilote 17.15.0.5.
- [AC 7260 frequent ping spikes](https://community.intel.com/t/ac-7260-frequent-ping-spikes/27848?page=4) : des utilisateurs d’une carte très proche signalaient des pics de latence avec les pilotes de la branche 18 et une amélioration en revenant à la branche 17.

Les symptômes n’étaient pas exactement les mêmes, mais ça donnait une nouvelle piste.

ChatGPT m’a donc proposé, sans grande conviction, de tenter le même downgrade.

## Et là… ça marche !

Le pilote qui a résolu mon problème est le **17.15.0.5 du 22 février 2015**.

Oui, un pilote de 2015, qui existait déjà pour Windows 7 et qui est même antérieur à la version 18.33.11.2 que Windows 11 installait automatiquement sur mes machines !

Pour l’installer, j’ai dû passer manuellement par le Gestionnaire de périphériques de Windows : **Mettre à jour le pilote → Parcourir mon poste de travail → Choisir parmi une liste de pilotes disponibles → Disque fourni**, puis sélectionner le fichier INF compatible (`Netwbw02.inf`).

On trouve encore cette version, par exemple dans cet [ancien package Dell pour Windows 7 64 bits](https://www.dell.com/support/home/en-us/drivers/driversdetails?driverid=kmdp9).

Et là, plus de pertes de ping, plus de pics de latence. Et surtout, **aucune modification à faire sur la Livebox**.

Je ne sais pas exactement ce qui a changé entre les branches 17 et 18 du pilote. Il y a vraisemblablement une incompatibilité que la nouvelle Livebox vient révéler, mais je n’ai pas identifié le mécanisme précis.

Il aura donc fallu ressortir un pilote vieux de onze ans pour faire fonctionner correctement une carte Wi-Fi sous Windows 11 avec une box de dernière génération !

Je laisse ça ici, si ça peut éviter à quelqu’un de passer autant de temps que moi sur le problème :)
