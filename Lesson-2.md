## **Task 1**
def setup():
    size(500, 300)
    frameRate(2)
    
def draw():
    r = 0
    g = 0
    b = 0
    tl = 0
    tr = 0
    br = 0
    bl = 0
    background(55, 25, 65)
    for x in range(50, width - 45, 70):
        for y in range(50, height - 45, 70):
            for i in range(0, 16, 4):
                stroke(r + random(0,225), g + random(0,225), b + random(0,225))
                strokeWeihgt(3)
                fill(r + random(0,225), g + random(0,225), b + random(0,225))
                rect(x, y, 40, 40, tl + random(0,50), tr + random(0,50), br + random(0,50), bl + random(0,50))

![](https://sun9-53.userapi.com/c858336/v858336041/c6fca/5U98f3oC8rc.jpg)

## **Task 2**
angle = 0
offset = 150
step = 100
step2 = 50
speed = 0.07
num = 20
def setup():
    size(800, 300)
    fill(0)
    noStroke()
def draw():
    background(255, 255, 255)
    global angle 

    y1 = offset + sin(angle) * step
    y2 = offset + sin(angle + 0.4) * step
    y3 = offset + sin(angle + 0.5) * step
    y4 = offset + sin(angle + 0.7) * step
    y5 = offset + sin(angle + 0.9) * step
    y6 = offset + sin(angle + 1.1) * step
    y7 = offset + sin(angle + 1.4) * step
    y8 = offset + sin(angle + 1.5) * step
    fill(0, 0, 0)
    ellipse(50, y1, 20, 20)
    ellipse(150, y2, 20, 20)
    ellipse(250, y3, 20, 20)
    ellipse(350, y4, 20, 20)
    ellipse(450, y5, 20, 20)
    ellipse(550, y6, 20, 20)
    ellipse(650, y7, 20, 20)
    ellipse(750, y8, 20, 20)
    angle = angle + speed
    
    y1 = offset + cos(angle) * step2
    y2 = offset + cos(angle + 0.4) * step2
    y3 = offset + cos(angle + 0.5) * step2
    y4 = offset + cos(angle + 0.7) * step2
    y5 = offset + cos(angle + 0.9) * step2
    y6 = offset + cos(angle + 1.1) * step2
    y7 = offset + cos(angle + 1.4) * step2
    y8 = offset + cos(angle + 1.5) * step2
    fill(34, 56, 232)
    ellipse(50, y1, 20, 20)
    ellipse(150, y2, 20, 20)
    ellipse(250, y3, 20, 20)
    ellipse(350, y4, 20, 20)
    ellipse(450, y5, 20, 20)
    ellipse(550, y6, 20, 20)
    ellipse(650, y7, 20, 20)
    ellipse(750, y8, 20, 20)
    angle = angle + speed

![](https://sun9-51.userapi.com/c854528/v854528695/146630/8-Ombox2pVc.jpg)



angle = 0.0
speed = 0.005
x = 0
y = 0
def setup():
   size(1000, 1000)
   fill(0)
   noStroke()
   
def draw():   
    background(255, 255, 255)
    global angle
    
   
    for i in range (12):
        push()
        translate(width/2, height/2)
        rotate(i)
        rect(50, 50, 52, 52)
        translate(0, mouseX)
        rotate(angle)
        for j in range(20):
            push()
            translate(10, 10)
            stroke(35, 54, 32)
            strokeWeight(5)
            rotate(j)
            translate(0, mouseY/3)
            line(30, 20, 85, 75)
            rotate(angle)
            for k in range(2):
                push()
                translate(20, 20)
                fill(255, 0, 0)
                noStroke
                rotate(k)
                translate(mouseX/2, mouseY/2)
                quad(20, 180, 60, 180, 60, 190, 20, 190)
                rotate(angle)
                pop()
            pop()
        pop()
        
angle = angle + speed
![](https://sun9-29.userapi.com/c857520/v857520872/f7b97/6Ee3Hl7rp8c.jpg)