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
* [bibliographie.bib](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_bibliographie/bibliographie.bib)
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
#### [_plugins](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_plugins-1)
#### [_sass](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_sass-1)
#### [_wiki](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_wiki-1)
#### [css](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#css-1)
#### [fonts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#fonts-1)
#### [images](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#images-1)
#### [scripts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#scripts-1)
#### [telechargements](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#telechargements-1)
#### [_config.yml](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#_config.yml-1)
#### [.gitignore](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#.gitignore-1)
#### [404.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#404.md-1)
#### [Gemfile](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#Gemfile-1)
#### [Gemfile.lock](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#Gemfile.lock-1)
#### [impression.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#impression.md-1)
#### [index.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#index.md-1)
#### [LICENSE](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#LICENSE-1)
#### [README.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#README.md-1)
#### [recherche.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#recherche.html-1)
#### [search.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#search.html-1)

***

### [Avant toutes choses ...](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

### [I. Anatomie du dépôt](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [_bibliographie](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/bibliographie.png)

***

#### [_includes](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/includes.png)

***

#### [_layouts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/default.png)

***

#### [_memoire](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/memoire.png)

***

#### [_plugins](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/replace_regex.png)

***

#### [_sass](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/scss.png)

***

#### [_wiki](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [css](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/css_js.png)

***

#### [fonts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [images](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [scripts](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [telechargements](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [_config.yml](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/config_yml.png)

***

#### [.gitignore](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [404.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/404_index_readme_gitignore_gemfile_license_impression_license.png)

***

#### [Gemfile](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [Gemfile.lock](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [impression.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [index.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [LICENSE](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [README.md](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [recherche.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

#### [search.html](https://github.com/etxetxe/DNSEP_Report_EESI_2020/wiki/Cha%C3%AEne-d%27%C3%A9dition#sommaire-)

***

![image](https://github.com/etxetxe/DNSEP_Report_EESI_2020/blob/master/_wiki/site_touch_apple_recherche_search.png)

***