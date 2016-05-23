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

Le **programme** est en deux parties:
* void setup() et ce qui suit entre { et } 
* void draw() et ce qui suit entre { et } 

Ce sont deux fonctions. On verra plus tard ce que signifie le mot void.

**setup** veut dire préparation en anglais. Cette fonction est utilisée une seule fois au début du programme. C'est là qu'on va indiquer ce qui ne change pas, la taille de la fenêtre, la couleur du fond, ...

**draw** veut dire dessiner en anglais. Cette fonction est utilisée pour toute la suite. Un sketch processing est comme un film. Il est composé d'une suite d'images qui vont s'afficher l'une après l'autre. Chaque appel de draw() génère une nouvelle image qui remplace ou complète la précédente.

Tu connais la structure. On va retournee dans le sketchpad et explorer le programme, mais avant un petit truc pour de pro.

Astuce: si tu veux pouvoir remettre facilement les lignes, utilise // devant une ligne pour la "mettre en commentaire". Un commentaire est un texte utile au programmeur pour expliquer son programme aux autres ou se rappeler de quelque chose plus tard. Le commentaire n'est pas exécuté. 

Par exemple
# salade aux oeufs
salade_aux_oeufs() {
    laver_salade()
    laver(tomate, 4)
    couper_en_rondelles(tomates, 4)
    # je n'aime pas les oeufs alors je n'en met pas
    #cuire_oeufs_dur(2)
    sauce_salade()
}

A ton avis, que fait le programme maintenant ? 

[>]

Tu connais la structure. On va retournee dans le sketchpad et explorer le programme. Que se passe t'il si tu retire des lignes du programme, si tu change les nombres. 


Si tu as besoin d'informations, tu pourras trouver les documentations dans ces sites :
* [[Documentation en français|http://fr.flossmanuals.net/processing/introduction/]]
* [[Documentation plus complète mais en anglais|https://processing.org/tutorials/]]

