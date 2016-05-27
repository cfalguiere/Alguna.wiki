Maintenant, que tu as compris les principes, on va étudier de plus près l'exemple du sketchpad de Processing.

Le **programme** est en deux parties:
* void setup() et ce qui suit entre { et } 
* void draw() et ce qui suit entre { et } 

Ce sont deux fonctions. On verra plus tard ce que signifie le mot void.

**setup** veut dire préparation en anglais. Cette fonction est utilisée une seule fois au début du programme. C'est là qu'on va indiquer ce qui ne change pas, la taille de la fenêtre, la couleur du fond, ...

**draw** veut dire dessiner en anglais. Cette fonction est utilisée pour toute la suite. Un sketch processing est comme un film. Il est composé d'une suite d'images qui vont s'afficher l'une après l'autre. Chaque appel de draw() génère une nouvelle image qui remplace ou complète la précédente.

Pour comprendre un peu mieux, on va retourner dans le sketchpad, changer une ligne et exécuter le programme à nouveau.

Par exemple, remplace la ligne 
  background(255);  //set background white
par
  background(0);  //set background white

Comme le programme a changé, il faut le relancer avec le bouton Run. Run veut dire courrir en anglais, mais aussi faire fonctionner. 

Qu'est ce qui se passe ? 

[>]


Tu vas maintenant changer d'autres lignes. Mais avant une petite astuce de pro.

_Astuce: Lorsqu'il y a un // devant du texte, le texte est "en commentaire". Un commentaire est un texte utile au programmeur pour expliquer son programme aux autres ou se rappeler de quelque chose plus tard. _
_Un autre usage du commentaire est de mettre à l'écart certaines lignes_

Par exemple
// Salade aux oeufs pour 2 personnes
salade_aux_oeufs() {
    laver_salade()
    laver(tomate, 4)
    couper_en_rondelles(tomates, 4)
    // qu'est ce que ça donne sans les oeufs ?
    //cuire_oeufs_dur(2)
    sauce_salade()
}

A ton avis, que fait ce programme maintenant ? 

[>]

Que se passe t'il si tu met en commentaire des lignes du programme Processing, si tu change les nombres ?

Si tu manques d'idées, tu peux faire ce qui suit
- changer les valeurs dans size. size veut dire taille en anglais
- changer les couleurs dans background. background veut dire fond en anglais. Les valeurs acceptable sont entre 0 et 255.
- enlever background
- enlever noStroke
- enlever fill
- changer les valeurs dans fill. enlever random(255) et le remplacer par 127. changer les autres paramètres
- mettre en commentaire tout le bloc if/else. if signifie si et else alors. 
- utiliser ellipse en dehors du if/else avec d'autres paramètres, par exemple (50, 25, 40, 10)
- mettre counter en commentaire

Demande de l'aide à l'animateur pour ce que tu ne comprends pas. 

Si tu es curieux ou curieuse, tu pourras aussi trouver plus d'informations dans ces sites :
* [[Documentation en français|http://fr.flossmanuals.net/processing/introduction/]]
* [[Documentation plus complète mais en anglais|https://processing.org/tutorials/]]

[>]

[[Commencer à programmer|Processing Formes 1]]