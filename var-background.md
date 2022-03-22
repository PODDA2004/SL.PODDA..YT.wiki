var background = createSprite(200,200,400,400);
background.setAnimation("sci_fi_1");

var natwerlal = createSprite(20,25,20,20);
natwerlal.setAnimation("polar_bear_1");
natwerlal.scale = 0.15;

var o = createSprite(200,20,17,17);
o.setAnimation("alienBeige_walk_2");
o.scale = 0.5;
o.velocityY = 5;
var p = createSprite(20,200,17,17);
p.setAnimation("alienBlue_walk_2");
p.scale = 0.5;
p.velocityX = 5;
var q = createSprite(200,380,17,17);
q.setAnimation("alienPink_walk_2");
q.scale = 0.5;
q.velocityY = -5;
var r = createSprite(380,200,17,17);
r.setAnimation("alienGreen_walk_1");
r.scale = 0.5;
r.velocityX = -5;

var t = createSprite(370,370,40,40);
t.setAnimation("fish_cooked_1");
t.scale = 0.5;

function draw() {
  drawSprites();
  createEdgeSprites();
  
  o.bounceOff(edges);
  p.bounceOff(edges);
  q.bounceOff(edges);
  r.bounceOff(edges);
  natwerlal.bounceOff(edges);

if(keyDown("up")){
 natwerlal.velocityY = -2;
}
  if (keyDown("down")) {
    natwerlal.velocityY= 2;
  }
  if (keyDown("left")) {
    natwerlal.velocityX = -2;
  }
  if (keyDown("right")) {
    natwerlal.velocityX = 2;
  }

  if (natwerlal.isTouching(o) || natwerlal.isTouching(p) || natwerlal.isTouching(q) || natwerlal.isTouching(r)) {
   natwerlal.x = 20;
   natwerlal.y = 25;
  }
  if (natwerlal.isTouching(t)) {
    text("u won", 150, 180);
    p.pause();
    o.pause();
    q.pause();
    r.pause();
  }

}
