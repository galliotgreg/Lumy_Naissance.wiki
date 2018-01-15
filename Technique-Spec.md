# Context


# Component
## Generic attrs
- id : int => identifieur unique
- name : String => Nom du composant
- color : {Red, Blue, Green}
- prodCost : int => Cout de production
- buyCost : int => Cout d'achat
## Actions Attr
- enableGotoHold : bool => rend disponible les actions Goto et Hold
- enableStrike : bool => rend disponible l'action Strike
- enablePickDrop : bool => rend disponible les actions Pick et Drop
- enableLay : bool => rend disponible l'action Lay
- enableSpreadTrace : bool => rend disponible les actions Spread et Trace
## Sensors Attr
- visionRange : float => Distance jusqu'à laquelle l'environnement est vu
- vibrationRange : float => Distance jusqu'à laquelle les vibrations sont détectées
- heatRange : float => Distance jusqu'à laquelle la chaleurs est détectée
- smellRange : float => Distance jusqu'à laquelle les odeurs sont détectées
