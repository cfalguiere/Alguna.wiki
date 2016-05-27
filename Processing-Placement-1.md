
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

Maintenant ajoute un autre cercle à la suite.
```
  fill(0,0,255);   
  ellipse(width/2, height/2, 40, 40)
```

Celui ci est plus petit car le diamètre est 40 au lieu de 80.

