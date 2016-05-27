Pour travailler avec les couleurs, nous allons seulement garder un cercle.

A la suite de ton programme, crée la fonction sceneCouleurs et ajout l'appel de cette fonction dans draw(). Par la suite nous travaillerons dans sceneCouleurs

```
void draw() {  //draw function loops 
  counter++;
  sceneCouleurs()
}

...

void sceneCouleurs() {
}
```

Pour choisir la couleurs, nous allons utiliser la fonction fill().

Dans sceneCouleurs(), ajoute un fill et un cercle de 80 points de diametre au milieu du canevas.

[>]

``` 
void sceneCouleurs() {
  fill(68, 252, 209)
  ellipse(width/2, height/2, 80, 80)
}
```

Est ce que tu vois le cercle bleu ?

Il est délimité par un trait noir pas très joli. Pour l'enlever, nous allons utiliser noStroke. ça indique à Processing de ne pas dessiner le trait de bordure.

```
void sceneCouleurs() {
  noStroke()
  fill(68, 252, 209)
  ellipse(width/2, height/2, 80, 80)
}
```


Maintenant ajoute un autre cercle à la suite
```
  fill(0,0,255);   
  ellipse(width/2, height/2, 40, 40)
```

De quelle couleur est le petit cercle ?

[>]

Comment marchent les couleurs ?

La ligne colorMode(HSB) indique que l'on veut utiliser le mode HSB. 

HSB signifie
- Hue : c'est la couleur de rouge à violet, en passant par orange, jaune, vert, bleu
- Saturation qui est la quantité de couleur : 0 est incolore et quand la valeur est grande la couleur est de plus en plus dense
- Brightness (qui veut dire luminosité en anglais) : 0 est noir et quand la valeur est grande la quantité de blanc augmente

Pour voir des exemples tu peux aller sur ce site et regarder comment les valeurs changent la couleur en utilisant la zone HSB ou en cliquant dans le sélecteur de couleurs. 
 
[[Générateur de couleurs|http://www.color-blindness.com/color-name-hue/]]

Tu as pu constater que sur ce site, les Hue sont en degrés de 0 à 360°, la saturation et la luminosité de 0 à 100%.

Par défaut processing utilise des valeurs entre 0 et 255 pour tout. Pour nous simplifier, la vie nous allons indiquer à Processing les mêmes intervalles. 

Dans la fonction setup(), change
```
  colorMode(HSB);   //set colors to Hue, Saturation, Brightness mode
```
pour 
```
  colorMode(HSB, 360, 100, 100, 100);   //set colors to Hue, Saturation, Brightness mode 
```

Maintenant tu peux choisir une couleur et la reporter directement. 

```
void sceneCouleurs() {
  noStroke()
  fill(199,100,90) ; // met la couleur de ton choix
  ellipse(width/2, height/2, 80, 80)
  fill(0,0,100);   
  ellipse(width/2, height/2, 40, 40)
}
```

Comment ferais-tu du noir à la place du blanc (sans aller voir sur le générateur de couleur) ?
_Astuce: tu peux passer du blanc au noir en changeant la luminosité._

[>]

```
  fill(0,0,0);   
  ellipse(width/2, height/2, 40, 40)
```

[>] 

Juste pour bien comprendre, que ce passe t'il si tu met 100 dans les 2 derniers paramètres de fill?
```
  fill(0,100,100);   
  ellipse(width/2, height/2, 40, 40)
```

[>]

Tu dois voir du rouge vif, car le Hue 0 correspond à du rouge pur, la saturation à 100 met le maximum de couleur et la luminosité à 100 le rend lumineux.

Que se passe t'il si tu abaisse la saturation de 100 à 50, puis à 30 ? 

Remet la saturation à 100 et change la luminosité à la place. 

Il nous reste un point à voir, la transparence.

Remet le cercle blanc. Nous allons ajouter de la transparence à 50% avec un 4ième paramètre.
```
void sceneCouleurs() {
  noStroke()
  fill(199,100,90)
  ellipse(width/2, height/2, 80, 80)
  fill(0,0,100, 50);   
  ellipse(width/2, height/2, 40, 40)
} 
```

Bon, c'est un peu transparent, mais pas à 50%. Le souci c'est qu'elle est par défaut entre 0 et 255.  Nous allons mettre cet intervalle à 0-100 comme les autres.


Dans la fonction setup(), change
```
  colorMode(HSB, 360, 100, 100, 100);   //set colors to Hue, Saturation, Brightness mode 
```
pour 
```
  colorMode(HSB, 360, 100, 100, 100, 100);   //set colors to Hue, Saturation, Brightness mode 
```

Si tu reessaye maintenant ça doit être bon. le blanc est là, mais on vois la couleur du grand cercle au travers.

[>]

Nous allons maintenant voir comment placer plusieurs balles de couleur.

[[Le placement|Processing Placement 1]]
