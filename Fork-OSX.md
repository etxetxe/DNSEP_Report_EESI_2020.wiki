# Travailler depuis les sources : guide pas-à-pas

## Méthode pour OSX

---

## Requis :
* [Terminal pour Mac](https://support.apple.com/fr-fr/guide/terminal/welcome/mac)
* [Homebrew](https://brew.sh/index_fr)
* [Git](https://git-scm.com)
* [Ruby-lang](https://rubyinstaller.org)
* [RubyGems](https://rubygems.org)
* [Jekyll](https://jekyllrb.com)
* [Atom](https://atom.io)

***

## Sommaire : 

### [Avant toutes choses ...](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-OSX#avant-toutes-choses-)
### [I. Homebrew](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-OSX#i-homebrew-1)
### [II. IDE et dépendances]()
#### [a. Environnement de travail]()
#### [b. Dépendances JamStatic]()
### [Clonage du dépôt de projet]()

***

## [Avant toutes choses](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-OSX#sommaire-)

***

## [I. Homebrew](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-OSX#sommaire-)

![image](https://brew.sh/assets/img/homebrew-social-card.png)

***

Pour installer le gestionnaire de paquet _**Brew**_ : 

1. Ouvrez le _**Terminal pour Mac**_ en utilisant la barre de recherche _**Spotligth**_ (raccourcis `cmd + espace`) et tapez le nom du programme correspondant, un invité de commande devrait s'ouvrir ...

Toute les commandes UNIX sont disponibles dès le départ, pour plus d'information concernant les [commandes de base](http://devernay.free.fr/cours/unix/unixref.pdf)

2. Exécutez `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"` puis entrez le mot de passe d'administrateur de votre système (en général votre mot de passe de session) pour installer les paquets.

3. Attendez quelques secondes que la commande se termine.

4. Si vous ne voyez aucune erreur, vous êtes prêt à utiliser _**Homebrew**_! Tapez `brew -v` maintenant , ou consultez [Homebrew Documentation](https://docs.brew.sh) pour les instructions d'utilisation.