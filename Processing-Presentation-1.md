**Processing** ressemble à un Scratch pour les grands
* On peut faire à peu près la même chose, des jeux, des histoires, des dessins
* On utilise un langage de programmation puis puissant que les blocs Scratch

Processing permet d'écrire des programmes. Un **programme**, c'est un peu comme une recette de cuisine. C'est une suite d'instructions pour l'ordinateur qui vont permettre de fabriquer une animation ou un jeu.

On va utiliser Processing sur un site Web sans rien installer pour découvrir ce qu'on peut faire avec. Il est possible d'installer Processing sur ton ordinateur si tu n'as pas accès à nternet tout le temps.

Maintenant ouvre **OpenProcessing** et crée un programme en utilisant le lien "create new sketch" sur la droite de la page.
Une fois que c'est faire revient sur cette page pour la suite des instructions.
[[Ouvrir OpenProcessing|http://www.openprocessing.org/]]

[>]

Sur le "**sketchpad**", il y a déjà un programme en bas, et le résultat du programme est en haut dans une boîte.
Ce programme affiche un cercle dont les couleurs changent. 
Pose ton curseur dans le cercle et trace une ligne. 
Que se passe t'il ?

[>] 

C'est un exemple simple de programme. 
On a vu qu'un programme est une suite d'instructions pour l'ordinateur. 

Si on prend l'exemple d'une recette, on aurait par exemple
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

salade_aux_oeufs est une fonction. Une fonction est un ensemble d'intructions qui réalise une tâche précise. 
Elle a un nom. Ce nom ne doit pas contenir d'espaces et ils sont souvent remplacés par _.

Les instructions qui la composent sont entre  { et }. Ces instructions sont aussi des fonctions.
_Astuce: le { se fait avec la touche Alt et la touche ( appuyées en même temps (utilise tes 2 mains)._

Le nom de la fonction est souvent suivi de ( ). Si la fonction a des paramètres, ils seront indiqués entre ces ( ).

Définir salade_aux_oeufs() ne suffit pas. Il faut aussi définir les autres fonctions. Par exemple, 
laver(legume, nombre) {
    ouvrir le robinet d'eau
    pour les legumes de 1 à nombre 
           mettre sous le robinet
           frotter
           essuyer
    fermer le robinet d'eau
}

Est ce que tu peux écrire la fonction "cuire_oeufs_dur(2)" sur une feuille de papier ?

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


