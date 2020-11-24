# Travailler depuis les sources : guide pas-à-pas

Ce guide vous explique comment créer un fork de mon projet de mémoire afin de pouvoir étudier son fonctionnement, soumettre des modifications et proposer une version alternative de ce dernier.

Emprunté au monde de la piraterie, un [fork](https://fr.wikipedia.org/wiki/Fork_(d%C3%A9veloppement_logiciel)) désigne une bifurcation au sein d'un projet afin de lui donner une nouvelle direction, de nouvelles entités indépendantes et autonomes sont crées mais conservent des similitudes avec le projet-mère.

***

> Le tutoriel qui suit est amené à utiliser un jargon informatique qui n'est pas directement référencé dans le lexique de mon mémoire, je souhaite m'adresser ici aux néophytes dans le vocabulaire le plus accessible possible afin que les opérations décrites plus bas puissent être exécutés en explicitant chaque étape, soit par une mise au point ou soit par une redirection vers une ressource annexe.

***

> Les images présentés dans cette page de tutoriel correspondent à des captures de la version du dépôt lors de la création de cette page de wiki et peut-être sujette à quelques variations. Néanmoins, les grandes abordées resteront quoi qu'il en soit pertinentes.

***

## Sommaire :
### [Avant toutes choses ...](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#avant-toutes-choses--1)

***

### [I. Anatomie du dépôt](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#i-anatomie-du-d%C3%A9p%C3%B4t-1)
#### [_bibliographie](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_bibliographie-1)
* [bibliographie.bib](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#bibliographie.bib-1)
#### [_includes](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_includes-1)
* [footer.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_includes/footer.html)
* [head.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_includes/head.html)
* [header.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_includes/header.html)
#### [_layouts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_layouts-1)
* [cover.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/cover.html)
* [default.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/default.html)
* [defaultn.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/defaultn.html)
* [microtypo.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/microtypo.html)
* [print.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/print.html)
#### [_memoire](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_memoire-1)
* ['Numéro-Chapitre'](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/_memoire)

  * [-'paragraphe'.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_memoire/0-remerciements/-merci.md)

  * ['paragraphe'.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_memoire/0-remerciements/merci.md)
#### [_plugins](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_plugins-1)
* [replace-regex.rb](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_plugins/replace-regex.rb)
#### [_sass](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_sass-1)
* [_code.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_code.scss)
* [_layout.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_layout.scss)
* [_mixins.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_mixins.scss)
* [_normalize.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_normalize.scss)
* [_pygments.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_pygments.scss)
* [_tables.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_tables.scss)
* [_typography.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_typography.scss)
#### [_wiki](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_wiki-1)
* [screenshots](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/_wiki)
#### [css](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#css-1)
* [main.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/css/main.scss)
* [print.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/css/print.scss)
#### [fonts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#fonts-1)
* [font](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/fonts)
#### [images](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#images-1)
* [image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/images)
#### [scripts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#scripts-1)
* [lunr.min.js](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/scripts/lunr.min.js)
* [orderedList.js](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/scripts/orderedList.)
* [search.js](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/scripts/search.js)
#### [telechargements](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#telechargements-1)
* [telechargement](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/telechargement)
#### [Autres](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#autres-1)
* [_config.yml](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_config.yml)
* [.gitignore](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/.gitignore)
* [404.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/404.md)
* [Gemfile](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/Gemfile)
* [Gemfile.lock](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/Gemfile.lock)
* [impression.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/impression.md)
* [index.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/index.md)
* [LICENSE](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/LICENSE)
* [README.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/README.md)
* [recherche.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/recherche.html)
* [robot.txt](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/robots.txt)
* [search.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/search.html)
### [II. Chaîne d'édition Web](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#ii-cha%C3%AEne-d%C3%A9dition-web-1)
### [III. Chaîne d'édition Papier](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#iii-cha%C3%AEne-d%C3%A9dition-papier-1)

***

### [Avant toutes choses ...](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

>Bravo ! Si vous êtes sur cette page de wiki, c'est que vous avez réussi à faire une copie du dépôt en local, auquel cas je vous invite à vous diriger à la page consacrée à [Windows](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Windows), [OSX](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-OSX) ou [Linux](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Fork-Linux).

***

Nous allons maintenant voir comment travailler sur le dépôt du mémoire, la première chose à savoir est qu'un programme est un ensemble d'instruction reposant sur des chaînes de commandes comprenant entre autre des fonctions et des descriptions.

Cela signifie que l'on va avant tout s'occuper d'éditer les fichiers qui vont nous permettre de rédiger le contenu de notre mémoire, les feuilles de styles qui gèrent l'aspect visuel, d'autre les dépendances, ...

Chaque module, que l'on va décrire en premier lieu, est assigné à une ou plusieurs suites de tâches, description, ... il est donc essentiel de savoir à quoi ces derniers servent ; puisqu'il participent à créer un chaîne de conception et d'édition qui feront l'objet d'une description en [deuxième](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#ii-cha%C3%AEne-d%C3%A9dition-web-1) et [troisième](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#iii-cha%C3%AEne-d%C3%A9dition-papier-1) partie.

***

### [I. Anatomie du dépôt](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [_bibliographie](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [bibliographie.bib](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_bibliographie/bibliographie.bib)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/bibliographie.png)

***

#### [_includes](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [footer.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_includes/footer.html)
* [head.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_includes/head.html)
* [header.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_includes/header.html)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/includes.png)

***

#### [_layouts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [cover.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/cover.html)
* [default.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/default.html)
* [defaultn.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/defaultn.html)
* [microtypo.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/microtypo.html)
* [print.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_layouts/print.html)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/default.png)

***

#### [_memoire](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* ['Numéro-Chapitre'](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/_memoire)

  * [-'paragraphe'.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_memoire/0-remerciements/-merci.md)

  * ['paragraphe'.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_memoire/0-remerciements/merci.md)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/memoire.png)

***

#### [_plugins](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [replace-regex.rb](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_plugins/replace-regex.rb)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/replace_regex.png)

***

#### [_sass](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [_code.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_code.scss)
* [_layout.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_layout.scss)
* [_mixins.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_mixins.scss)
* [-normalize.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_normalize.scss)
* [_pygments.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_pygments.scss)
* [tables.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_tables.scss)
* [_typography.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_sass/_typography.scss)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/scss.png)

***

#### [_wiki](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [screenshots](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/_wiki)

***

#### [css](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [main.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/css/main.scss)
* [print.scss](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/css/print.scss)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/css_js.png)

***

#### [fonts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [font](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/fonts)

***

#### [images](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/images)

***

#### [scripts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [lunr.min.js](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/scripts/lunr.min.js)
* [orderedList.js](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/scripts/orderedList.)
* [search.js](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/scripts/search.js)

***

#### [telechargements](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)
* [telechargement](https://github.com/etxetxe/DNSEP_Report_EESI_2020/tree/master/telechargement)

***

#### [Autres](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

* [_config.yml](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_config.yml)


***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/config_yml.png)

***

* [.gitignore](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/.gitignore)

* [404.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/404.md)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/404_index_readme_gitignore_gemfile_license_impression_license.png)

***

* [Gemfile](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/Gemfile)

* [Gemfile.lock](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/Gemfile.lock)

* [impression.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/impression.md)

* [index.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/index.md)

* [LICENSE](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/LICENSE)

* [README.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/README.md)

* [recherche.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/recherche.html)

* [robot.txt](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/robots.txt)

* [search.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/search.html)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/site_touch_apple_recherche_search.png)

***

### [II. Chaîne d'édition Web](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

### [III. Chaîne d'édition Papier](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***