# Documentation scénariste
Ceci est la documentation officiel pour les scénaristes.<br>
Vous trouverez ici, toutes les infos sur la syntaxe à utiliser pour développer vos propres scénarios.

## Syntaxe ISF
Eh oui, comme vous l'aurez compris, l'ISF (**I**mmersive **S**tory **F**ormat) est un format simple qui permet a partir d'un fichier texte, d’exécuter une série d'instructions
sans avoir pour autant de grosses notions en développement.

### <u>Délimiteurs d'instructions</u>
Syntaxe bien typique à ce format, tout ce qui se trouve entre 2 ``::`` sera considéré comme une instruction pour l’interprétateur.<br>
Vous pouvez écrire: ``::TEXTE::`` ou bien ``:: TEXTE ::``, tout a été pensé pour ne pas avoir de problème d’interprétation !

### <u>Limite dans l'utilisation de cette syntaxe</u>

Malheureusement, à l'heure actuelle, si vous faites des blocs comme ceci, il y aura un soucis:
```
:: TEXTE ::
Salut comment ça va ?
Très bien et toi ?
```
L’interpréteur s’attend à ne recevoir qu'une ligne de donnée, et ne lira donc pas la suite et vous obtiendrez donc:
```
Salut comment ça va ?
```
> ⚠️ Cette fonctionnalité pourrait être implémenté dans les futures versions !

### <u>Exceptions dans les blocs de données</u>
- ``SI``
- ``VARIABLE``
<br>
Les **blocs de données** sont, comme son nom le dit, *des blocs* où l'on peut insérer plusieurs lignes.<br>
Les blocs se ferment avec **E_<instruction>** (ex: ``E_SI``).<br>
Donc tout ce qui est entre les délimiteurs seront pris en compte par l’interprétateur.

### <u>Afficher du texte</u>
Exemple:
```
:: TEXTE ::
Salut comment ça va ?
```


### <u>Gestion des variables</u>
Exemple:
```
:: VARIABLE ::
age_heros = 18
sexe_heros = H
:: E_VARIABLE ::
```
Explications:
Lorsque vous déclarez des variables de cette manière là, l'interpreteur va lire de cette facon là:
``clé : valeur``, qui n'est autre que la syntaxe d'un dictionnaire ou d'un JSON.
En l’occurrence ici, ces données sont insérés dans le fichier variables.JSON où elles pourront à nouveau être consultés.


### <u>Entrer du texte utilisateur</u>
Exemple:
```
:: ENTREE :: > nom_heros
Entrer le nom: 
```
Explications:
Lorsque vous appelez ENTREE, vous aurez la possibilité d'entrer du texte et de le stocker en variable. Vous l'aurez compris, le > signifie qu'il faut exporter le résultat dans la variable donnée.