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
