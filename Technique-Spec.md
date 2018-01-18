# Context
- ref: self => l'unité qui execute le MC
    - txt: cast => nom de la caste de l'unité
    - vec: curPos => position de l'unité
    - vec: trgPos => destination de l'unité
    - scal: vitalityMax => vitalité max de l'unité
    - scal: vitality => vitalité de l'unité
    - scal: strength => force de l'unité
    - scal: stamina => endurance de l'unité
    - scal: actSpd => vitesse d'action de l'unité
    - scal: moveSpd => vitesse de déplacement de l'unité
    - scal: nbItemMax => nombre max de ressources transportables
    - scal: nbItem => nombre de ressources transportées
    - scal: atkRange => portée d'attaque
    - scal: pickRange => portée de saisie
- ref: home => base de l'espèce dont l'unité qui exécute le MC est un représentant
    - vec: pos => position de la base
    - scal: rRes => ressources rouges à disposition
    - scal: gRes => ressources vertes à disposition
    - scal: bRes => ressources bleues à disposition
    - ref: population => dictionnaire stoquant les différentes populations indexées par cast
        - scal: [cast1Name] => nombre de représentants de la caste [cast1Name]
        - scal: [cast2Name] => nombre de représentants de la caste [cast2Name]
        - ...
- ref[]: enemies => ennemis dans le champs de perception
    - chaque élément du tableau est une référence analogue à self 
- ref[]: allies=> alliés dans le champs de perception
    - chaque élément du tableau est une référence analogue à self 
- ref[]: resources => ressources rouges dans le champs de perception
    - chaque élément du tableau se défini de la manière suivante
    - vec: pos => position de la ressource
    - color: color => couleur de la ressource
- ref[]: traces => traces dans le champs de perception
    - chaque élément du tableau se défini de la manière suivante
    - vec[]: points => points définissant la trace
    - color: color => couleur de la trace
    - scal: age => age de la trace (temps depuis sa création)
    
# Component
## Generic
- id : int => identifieur unique
- name : String => Nom du composant
- color : Color32 => Couleur du composant. Autre chose que (255, 0, 0), (0, 255, 0) ou (0, 0, 255) équivaut à incolor
- prodCost : int => Cout de production
- buyCost : int => Cout d'achat
## Passive Buffs
- moveSpeedBuff : float => modificateur de vitesse de déplacement
- actionSpeedBuff : float => modificateur de vitesse d'action
- strengthBuff : float => modificateur de force
- vitalityBuff : float => modificateur de vitalité
- staminaBuff : float => modificateur d'endurance
- visionRangeBuff : float => modificateur de portée de vision(en %)
- vibrationRangeBuff : float => modificateur de portée de détection des vibrations (en %)
- heatRangeBuff : float => modificateur de portée de détection de chaleur (en %)
- smellRangeBuff : float => modificateur de portée de détection des odeurs (en %)
- visionIndetectable : bool => l'unité est indétectable visuellement
- vibrationIndetectable : bool => l'unité est indétectable aux vibrations
- heatIndetectable : bool => l'unité est indétectable à la chaleur
- smellIndetectable : bool => l'unité est indétectable à l'odeur
## Actions
- enableGotoHold : bool => rend disponible les actions Goto et Hold
- enableStrike : bool => rend disponible l'action Strike
- enablePickDrop : bool => rend disponible les actions Pick et Drop
- enableLay : bool => rend disponible l'action Lay
## Sensors
- visionRange : float => Distance jusqu'à laquelle l'environnement est vu
- vibrationRange : float => Distance jusqu'à laquelle les vibrations sont détectées
- heatRange : float => Distance jusqu'à laquelle la chaleurs est détectée
- smellRange : float => Distance jusqu'à laquelle les odeurs sont détectées