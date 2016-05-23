On a vu qu'un programme est une suite d'instructions pour l'ordinateur. 

Si on prend l'exemple d'une recette de cuisine, on dirait par exemple
- laver la salade et 3 tomates
- couper les tomates en rondelles
- faire cuire 2 oeufs dur
- préparer la sauce salade avec 2 cas de vinaigre, 2 cas d'huile, du sel, du poivre

Cette recette utilise d'autres recettes plus générales et que chacun connait. 
Par exemple, on sait que faire cuire des oeufs durs c'est
- faire bouillir de l'eau dans une casserole
- mettre les oeufs à cuire 10m
- rincer les oeufs à l'eau froide

En programme d'ordinateur, ça donnerait
salade_aux_oeufs() {
    laver_salade()
    laver(tomate, 4)
    couper_en_rondelles(tomates, 4)
    cuire_oeufs_dur(2)
    sauce_salade()
}

salade_aux_oeufs est une fonction. 

Une **fonction** est un ensemble d'intructions qui réalise une tâche précise. 

Elle a un nom ou plus précisément un **identifiant**. Cet identifiant ne doit pas contenir d'espaces et ils sont souvent remplacés par _.

Les instructions qui la composent sont entre  { et }. Ces instructions sont aussi des fonctions.
_Astuce: le { se fait avec la touche Alt et la touche ( appuyées en même temps (utilise tes 2 mains)._

Le nom de la fonction est souvent suivi de ( ). Si la fonction a des paramètres, ils seront indiqués entre ces ( ).

On a défini salade_aux_oeufs() plus haut. Il faut aussi définir les autres fonctions. 

Par exemple, 
laver(legume, nombre) {
    ouvrir le robinet d'eau
    pour les legumes de 1 à nombre 
           mettre sous le robinet
           frotter
           essuyer
    fermer le robinet d'eau
}

Est ce que tu peux écrire la fonction "cuire_oeufs_dur(nombre)" sur une feuille de papier ?

[>]

Maintenant, on va étudier de plus près l'exemple du sketchpad de Processing.

[[Découvrir le programme Processing|Processing Presentation 3]]
