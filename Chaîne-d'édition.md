# Travailler depuis les sources : guide pas-à-pas

Ce guide vous explique comment créer un fork de mon projet de mémoire afin de pouvoir étudier son fonctionnement, soumettre des modifications et proposer une version alternative de ce dernier.

Emprunté au monde de la piraterie, un [fork](https://fr.wikipedia.org/wiki/Fork_(d%C3%A9veloppement_logiciel)) désigne une bifurcation au sein d'un projet afin de lui donner une nouvelle direction, de nouvelles entités indépendantes et autonomes sont crées mais conservent des similitudes avec le projet-mère.

***

> Le tutoriel qui suit est amené à utiliser un jargon informatique qui n'est pas directement référencé dans le lexique de mon mémoire, je souhaite m'adresser ici aux néophytes dans le vocabulaire le plus accessible possible afin que les opérations décrites plus bas puissent être exécutés en explicitant chaque étape, soit par une mise au point ou soit par une redirection vers une ressource annexe.

***

> Les images présentés dans cette page de tutoriel correspondent à des captures de la version du dépôt lors de la création de cette page de wiki et peut-être sujette à quelques variations. Néanmoins, les grandes abordées resteront quoi qu'il en soit pertinentes.

***

## Sommaire :
### [Avant toutes choses ...](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#avant-toutes-choses--1)
### [I. _Chocolatey_](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#i-chocolatey-1)
#### [a. Installation de _Chocolatey_](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#a-installation-de-chocolatey-1)
#### [b. Installation de _Chocolatey GUI_](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#b-installation-de-chocolatey-gui-1)
### [II. _IDE_ et dépendances](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#ii-ide-et-d%C3%A9pendances-1)
#### [c. Environnement de travail](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#c-environnement-de-travail-1)
##### [Installation de Atom](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#installation-de-atom-1)
##### [Installation de MinGW-w64](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#installation-de-mingw-w64-1)
##### [Installation de Git](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#installation-de-git-1)
#### [d. Dépendances JamStatick](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#d-d%C3%A9pendances-jamstatick-1)
### [III. Clonage du dépôt de projet](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows#iii-clonage-du-d%C3%A9p%C3%B4t-de-projet-1)

***

### [Avant toutes choses ...](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
