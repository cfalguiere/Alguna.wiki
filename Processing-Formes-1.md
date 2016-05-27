On va commencer nos propres dessins. 

Pour commencer enlève, les lignes qui affichent le cercle pour avoir ce qui suit

```
int counter;

void setup() {  //setup function called initially, only once
  size(250, 250);
  background(255);  //set background white
  colorMode(HSB);   //set colors to Hue, Saturation, Brightness mode
  counter = 0;
}

void draw() {  //draw function loops 
  counter++;
}
```

On va commencer par dessiner une ligne en travers du canevas. Ajoute ce qui suit dans draw()
```
  line(0,0,width, height)
```
La première partie 0,0 correspond au point le plus en haut et à gauche. 
La première partie width,height correspond au point le plus en bas et à droite.

Les points sont toujours repérés par 
- la position horizontale (on parle aussi de x) 
- la position verticale (on parle aussi de y)

x=0 est à gauche
x=width est à droite
y=0 est en haut
y=height est en bas 

Les mots width et height sont des valeurs que Processing met à disposition pour connaître la taille.
Ce sont des variables. 

Au début du programme size(255,255) indique que le dessin fait 255 points de large et 255 points de haut et donc Processing sait ce qu'il doit mettre dans width et height.

Comment pourrais tu dessiner une ligne de en haut à gauche vers en bas à gauche ?
Tu dois d'abord définir le premier point (en haut à gauche), puis le deuxième point (en bas à gauche)

[>]

Tu peux dessiner une ligne verticale de bas en haut de cette manière
```
  line(0,0,0, height)
```

Essaye de dessiner une ligne verticale de la moitié de la hauteur. 
Astuce: crée une variable h pour la hauteur de ton trait
```
  h = height/2
  line(0,0,0, h)
```


Que faut il faire pour fermer le carré ?
_Astuce: à chaque ligne tu peux partir du point de fin de la ligne précédente._
_Astuce: crée une autre variable w pour la largeur._

[>]

```
  h = height/2
  w = width/2
  line(0, 0, 0, h) ; // bord gauche - déplacement vertical 
  line(0,h, w, h) ; // bord bas - déplacement horizontal
  line(w, h, w, 0)  ; // bord droit - déplacement vertical 
  line(w, 0, 0, 0)  ; // bord haut - déplacement horizontal 
```

En fait il y a plus simple pour dessiner un carré.
```
  h = height/2
  w = width/2
  rect(0, 0, w, h);
```

Les mots line ou rect sont des fonctions. Les fonctions prennent des paramètres et font quelque chose avec. 
- La fonction line prend les x et y de deux points et dessine une ligne
- La fonction rect prend les x et y du centre, la largeur et la hauteur et dessine un rectangle (ou un carré si largeur - hauteur)

Il existe un autre fonction pour dessiner un cercle ou un ovale

Ajoute ceci après le dessin de rect
```
  h = height/2
  w = width/2
  rect(0, 0, w, h);
  ellipse(width/2, height/2, 80, 160)
```

Que constates tu ?

[>]

Le cercle est une forme. Il est rempli et par défaut il est rempli de blanc. 

Que se passe t'il si tu ajoutes un rectangle après l'ellipse ?
```
  h = height/2
  w = width/2
  rect(0, 0, w, h);
  ellipse(width/2, height/2, 80, 160)
  rect(w, w, w/2, h/2);
```

[>]

Les formes se recouvrent dans l'ordre où tu les dessines. 

Nous allons passer aux couleurs, Mais avant nous allons mettre de côté cette scene. 

Crée la fonction sceneFormes() en dessous de draw() et déplaces le code qui dessine cette scéne. Une fois que c'est fait tu peux appeler la fonction sceneFormes() depuis draw() et tu devrais voir la même scéne.

```
void draw() {  //draw function loops 
  counter++;
  sceneFormes()
}

void sceneFormes() {
  h = height/2
  w = width/2
  rect(0, 0, w, h);
  ellipse(width/2, height/2, 80, 160)
  rect(w, w, w/2, h/2);
}
```

On est prêt pour les couleurs.

[[Les Couleurs|Processing Couleurs 1]]



