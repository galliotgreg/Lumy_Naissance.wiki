# 1. Point vocabulaire

## Caste
Une caste est le modèle d'une unité. Le nombre et la nature des castes est entièrement personnalisable (moyennant un coût d'ADN). Le joueur commence la partie avec 2 castes (reine et ouvrier) ; il peut dupliquer ces castes pour créer deux filles qui en sont la copie parfaite. Une caste est composée de composants, qui changent les propriétés de ses unités.

## Agent/Unité 
Une unité est un représentant d'une des castes composant l'espèce. Une unité type est définie selon trois choses : ses attributs (statistiques, p.ex. la vitesse), ses sensors (les informations à sa dispositions), et ses actions atomiques (ce qu'il peut faire durant la partie).

## Nuée
Toutes les castes appartiennent à une nuée. La nuée correspond à toutes les castes qui seront utilisées dans une partie. On peut posséder plusieurs nuées, mais une seule est active à la fois. En changeant de nuée, on change toutes les castes, et par définition toutes les unités qui seront implémentées. 

## Composant 
Un composant agit directement sur les unités d'une caste. Il peut modifier toutes ou une partie des propriétés d'une unité. En ajoutant certains composants, on débloque de nouveaux comportements dans le MC. 

## MC : Modèle Comportemental
Le MC, ou modèle comportemental, est le comportement que l'on va créer pour qu'il soit implémenté par une unité dans une partie. Chaque caste possède son propre MC. C'est l'intelligence d'une unité.  

# 2. GamePlay

## On peut créer différentes espèces, ces espèces sont composées de castes, qui elles-mêmes sont composées d'unités ?
Il y a une espèce, qui est composée de castes. Chaque unité de l'armée appartient à une caste.

## Tous les opérateurs sont-ils manipulables par le joueur ?
Oui, tous les opérateurs sont manipulables. Même s'ils sont cachés par les macro-composants durant les premiers pas du joueurs, ils seront tous accessibles au fur et à mesure de sa progression. 

## Comment régler une partie en cas de match nuls ? 

## Un composant permettant de traverser un obstacle doit-il provoquer un changement dans le MC, ou le path-finding s'adapte-t-il automatiquement ? 

## Pourquoi le nombre de parties quotidiennes en JcJ est il limité?
C'est une considération technique. Enregistrer une partie coûte énormément de mémoire. Pour éviter que les serveurs ne soient saturés, il est nécessaire de limiter le nombre de parties quotidiennes que les joueurs peuvent lancer.

# 3. Autres 

## Détails de la législation quant à la revente de données ? 