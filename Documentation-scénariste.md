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
Les <b>blocs de données</b> sont, comme son nom le dit, des blocs où l'on peut insérer plusieurs lignes.
Les blocs se ferment avec un E_<instruction> (ex: E_SI).
Donc tout ce qui est entre les délimiteurs seront pris en compte par l’interprétateur.

### <u>Afficher du texte</u>
Exemple:
```
:: TEXTE ::
Salut comment ça va ?
```


### <u>Gestion des variables</u>
#### <u>Stockage de valeur forcée</u>
Une valeur forcée, dit autrement, correspond juste au fait de stocker une valeur en l'écrivant explicitement dans<br>
votre code...
Exemple:
```
:: VARIABLE ::
age_heros = 18
sexe_heros = H
:: E_VARIABLE ::
```
Explications:
Lorsque vous déclarez des variables de cette manière là, l’interpréteur va lire de cette façon là:<br>
``clé : valeur``, qui n'est autre que la syntaxe d'un dictionnaire ou d'un JSON.<br>
En l’occurrence ici, ces données sont insérés dans le fichier variables.JSON où elles pourront à nouveau être consultés.

#### <u>Appeler une variable</u>
Ici, il s'agit d'utiliser le délimiteur `|` de part et d'autre de la variable afin<br>
que l’interpréteur puisse lire la valeur dans les variables.

Exemple:
```
:: VARIABLE ::
nar = Narrateur
:: E_VARIABLE ::

:: TEXTE ::
|nar|: Salut, eh oui, je suis le |nar| !
```



### <u>Entrer du texte utilisateur</u>
Exemple:
```
:: ENTREE :: > nom_heros
Entrer le nom: 
```
Explications:
Lorsque vous appelez ENTREE, vous aurez la possibilité d'entrer du texte et de le stocker en variable. Vous l'aurez compris, le > signifie qu'il faut exporter le résultat dans la variable donnée.