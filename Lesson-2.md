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








