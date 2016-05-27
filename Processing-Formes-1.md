Pour commencer on dessiner un cercle d'une couleur. 
Enlève, les lignes qui affichent le cercle pour avoir ce qui suit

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
  noStroke();
}
```

Pour dessiner un cercle on va juste rajoute ces lignes dans draw
```
  fill(142, 252, 209)
  ellipse(width/2, height/2, 80, 80)
---

Qu'est ce qui est dessiné ?

[>]

Maintenant ajoute un autre cercle à la suite
```
  fill(0,0,255);   
  ellipse(width/2, height/2, 40, 40)
```

De quelle couleur est le petit cercle ?

[>]

Comment marchent les couleurs ?

La ligne colorMode(HSB) indique que l'on veut utiliser le mode HSB. HSB signifie
- Hue : c'est la couleur de rouge à violet, en passant par orange, jaune, vert, bleu
- Saturation qui est la quantité de couleur : 0 est incolore et quand la valeur est grande la couleur est de plus en plus dense
- Brightness (qui veut dire luminosité en anglais) : 0 est noir et quand la valeur est grande la quantité de blanc augmente

Dans la ligne suivante 142 correspond à un bleu, 252 dit qu'il est très saturé et 209 qu'il est plutôt clair
      fill(142, 252, 209)

Celle ci est du blanc. 255 est une grande valeur de blanc, le 2ième 0 indique une absence de couleur, et le 1er 0 ne sert à rien pour le blanc
      fill(0,0,255)

Comment ferait tu du noir ?

[>] 

Juste pour bien comprendre, que ce passe t'il si tu met 255 dans les 2 derniers paramètres de fill
     fill(0,255,255);   
     ellipse(width/2, height/2, 40, 40)

[>]

Et maintenant la moitié moins de saturation


  fill(color(255,255,255), 127);   transparence -> 0 à  255
  ellipse(width/2, height/2, 40, 40);

 //fill(color(2,136,209));   
  //ellipse(width/2, height/2, 80, 80);


dessiner des balles superposées
hauteur fait 250

  fill(color(2,136,209));   
  ellipse(width/2, 50, 80, 80);
  ellipse(width/2, 100, 60, 60);
  ellipse(width/2, 150, 40, 40);
  ellipse(width/2, 200, 20, 20);

  fill(color(2,136,209));   
  ellipse(width/2, 50, 80, 80);
  ellipse(width/2, 50+80, 60, 60);
  ellipse(width/2, 50+80+60, 40, 40);
  ellipse(width/2, 50+80+60+40, 20, 20);

  i = 1
  hauteur = 50
  nombreCercles = 4
  while ( i <= nombreCercles ) {
      ellipse(width/2, hauteur*i, 50, 50);
      i++
  } 


 i = 1
  hauteur = 50
  nombreCercles = 4
  while ( i <= nombreCercles ) {
      diametre = (nombreCercles-i+1) * 20    
      ellipse(width/2, hauteur, diametre, diametre);
      hauteur += diametre
      i++
  } 

  i = 0
  hauteur = 50
  nombreCercles = 4
  while ( i < nombreCercles ) {
      diametre = (nombreCercles-i) * 20    
      ellipse(width/2, hauteur, diametre, diametre);
      hauteur += diametre
      i++
  } 


rainbow color
 colorMode(HSB,4)

  i = 1
  hauteur = 50
  nombreCercles = 4
  while ( i <= nombreCercles ) {
      fill(i, 255, 255)
      diametre = (nombreCercles-i+1) * 20    
      ellipse(width/2, hauteur, diametre, diametre);
      hauteur += diametre
      i++
  } 


convertisseur et color picker
http://www.color-blindness.com/color-name-hue/
RGB: 2 136 209
HSL: 201° 99% 81%
Hex: #0288D1

  colorMode(HSB, 360, 100, 100)
  counter = 0;
}

void draw() {  //draw function loops 
  counter++;
  noStroke();

  i = 1
  hauteur = 50
  nombreCercles = 4
  while ( i <= nombreCercles ) {
      fill(201, 99*i/nombreCercles, 82)
      diametre = (nombreCercles-i+1) * 20    
      ellipse(width/2, hauteur, diametre, diametre);
      hauteur += diametre
      i++
  } 

///
Mode couleur par défaut RGB 
//http://www.materialui.co/colors + RGB
rgb(2,136,209) -> color(2,136,209)

