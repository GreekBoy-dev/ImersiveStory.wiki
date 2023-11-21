# Documentation développeur

## Index:
1. Syntaxe ISF

## Syntaxe ISF
Eh oui, comme vous l'aurez compris, l'ISF (**I**mmersive **S**tory **F**ormat) est un format simple qui permet a partir d'un fichier texte, d’exécuter une série d'instructions
sans avoir pour autant de grosses notions en développement.

### Délimiteurs d'instructions
Syntaxe bien typique à ce format, tout ce qui se trouve entre 2 ``::`` sera considéré comme une instruction pour l’interprétateur.<br>
Vous pouvez écrire: ``::TEXTE::`` ou bien ``:: TEXTE ::``, tout a été pensé pour ne pas avoir de problème d’interprétation !

### Limite dans l'utilisation de cette syntaxe
Malheureusement, à l'heure actuelle, si vous faites des blocs comme ceci, il y aura un soucis:
```
:: TEXTE ::
Salut comment ça va ?
Très bien et toi ?
```
L’interpréteur s’attend à ne recevoir qu'une ligne de donnée, et ne lira donc pas la suite...
```
⚠️ Cette fonctionnalité pourrait être implémenté dans de futures releases !
```

### Exceptions dans les blocs de données:
- [x] ``:: SI ::`` terminé par un ``:: E_SI ::``
- [x] ``:: VARIABLE ::`` terminé par un ``:: E_VARIABLE ::``
E signifiant END 


### :: TEXTE ::
Exemple:
```
:: TEXTE ::
Salut comment ça va ?
```
Explications:


Rédaction à reprendre