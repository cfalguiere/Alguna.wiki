Nous allons dessiner une serie de balles de plus en plus petites.

Crée la fonction scenePlacement() et appelle cette fonction dans draw().
```
void scenePlacement() {
  noStroke()
  fill(199,100,90)
}
```

Jusque là les balles étaient superposées par toutes placées au centre. 
- width/2 calcule le milieu en largeur
- height/2 calcule le milieu en hauteur

Essaie déjà de placer 4 balles de taille de plus en plus petites (80, 60, 40, 20) à des espacements régulier. 

Le canevas fait 250 par 250, donc tu peux utiliser 50, 100, 150, 200 pour voir ce que ça fait. 

Essayer d'écrire le code ou utilise ce qui suit.

[>]

```
void scenePlacement() {
  noStroke()
  fill(199,100,90)
  h=height/2
  ellipse(50, h, 80, 80)
  ellipse(100, h, 60, 60)
  ellipse(150, h, 40, 40)
  ellipse(200, h, 20, 20)
}
```

C'est pas mal, mais elle se chevauchent. On pourrait les placer par rapport à la taille de la balle précédente.

```
  ellipse(50, h, 80, 80)
  ellipse(50+80, h, 60, 60)
  ellipse(50+80+60, h, 40, 40)
  ellipse(50+80+60+40, h, 20, 20)
```
[>]

ça marche, mais il y a beaucoup de redites.

En utilisant la variable w, et en changeant sa valeur en fonction de la taille du cercle précédent, on peut simplifier. Il y a plus de lignes, mais elles sont très similaires.

Essaie de changer par toi même ou recopie le code, et vérifie que ça fait bien la même chose.

[>]

```
void scenePlacement() {
  noStroke()
  fill(199,100,90)
  h=height/2
  w = 50
  ellipse(w, h, 80, 80)
  w += 80
  ellipse(w, h, 60, 60)
  w += 60
  ellipse(w, h, 40, 40)
  w += 40
  ellipse(w, h, 20, 20)
}
```

J'ai plusieurs fois la même chose 
```
  ellipse(w, h, diametre, diametre)
  w += diametre
```
L'opération += est équivalente à w = w + diametre.

A chaque bloc diametre diminue de 20, ce qu'on pourrait écrire 
```
  diametre -= 20
```

Si on remplace tout, pour deux des balles, on a ça. Vérifie que ça marche toujours 
```
void scenePlacement() {
  noStroke()
  fill(199,100,90)
  h=height/2
  w = 50
  diametre = 80
  ellipse(w, h, diametre, diametre)
  w += diametre
  diametre -= 20
  ellipse(w, h, diametre, diametre)
  w += diametre
}
```


```
void scenePlacement() {
  noStroke()
  fill(199,100,90)
  h = height/2
  w = 50
  diametre = 80
  i = 1;
  while ( i <= 4 ) {
      ellipse(w, h, diametre, diametre)
      w += diametre
      diametre -= 20
      i++
  } 
}
```

Tu peux ajouter des effets de couleur en déplaçant le fill dans la boucle while et en faisant varier les valeurs de Hue, Saturation ou Luminosité en fonction de i.

Par exemple:
```
  i = 1;
  while ( i <= 4 ) {
      fill(20*i,100,100)
      ellipse(w, h, diametre, diametre)
      w += diametre
      diametre -= 20
      i++
  } 
}
```

Ici le Hue va prendre les valeurs 20, 40, 60, 80 ce qui correspond à des couleurs entre rouge et vert.
Tu peux aussi utiliser
-       fill(90*i,100,100)  // couvre tout le spectre car 360 = 4*90
-       fill(199,25*i,100)  // de pale à saturé car 100 = 25 * 4

Essaye différentes valeurs jusqu'à ce que ça te plaise.
