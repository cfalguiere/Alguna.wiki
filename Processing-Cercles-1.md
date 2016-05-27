int counter;

void setup() {  //setup function called initially, only once
  size(250, 250);
  background(255);  //set background white
  counter = 0;
}

void draw() {  //draw function loops 
  counter++;
  noStroke();
}

///
Mode couleur par défaut RGB 
//http://www.materialui.co/colors + RGB
rgb(2,136,209) -> color(2,136,209)

////

  fill(color(2,136,209));   
  ellipse(width/2, height/2, 80, 80);


  fill(color(255,255,255));   
  ellipse(width/2, height/2, 40, 40);


  fill(color(255,255,255), 127);   transparence -> 0 à  255
  ellipse(width/2, height/2, 40, 40);

 //fill(color(2,136,209));   
  //ellipse(width/2, height/2, 80, 80);
