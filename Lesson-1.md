                
 ** Lesson1**
## Task1.py
     
![](https://sun9-65.userapi.com/c853628/v853628027/11c0ad/4RCDE6KqdPc.jpg)

line(10, 20, 25, 23)
![](https://sun9-53.userapi.com/c853628/v853628027/11c0b7/0x0rA1rZr7o.jpg)

background(215, 134, 88)
![](https://sun9-63.userapi.com/c853628/v853628027/11c0d9/30uJqHO9K5I.jpg)

rect(1, 1, 10, 5) # прямоугольник  
ellipse(10, 5, 5, 10) # эллипс 
triangle(20, 20, 30, 20, 25, 40) # треугольник
arc(479, 300, 280, 280, PI, TWO_PI) # арка
![](https://sun9-7.userapi.com/c853628/v853628027/11c109/K_zUTGVPfbk.jpg)

stroke(55, 100, 30)
fill(200, 155, 40)
rect(1, 1, 10, 5) # прямоугольник
ellipse(10, 5, 5, 10) # эллипс 
triangle(20, 20, 30, 20, 25, 40) # треугольник
arc(479, 300, 280, 280, PI, TWO_PI) # арка
![](https://sun9-37.userapi.com/c853628/v853628027/11c13b/IcwPz_CO8sE.jpg)

print('hello, Python')
![](https://sun9-40.userapi.com/c853628/v853628100/11fd07/jk9E1Lcfg7w.jpg)


stroke(243,76,14)
line(20, 50, 80, 10)

stroke(111, 11, 1)
line(10, 80, 50, 20)

stroke(1, 11, 111)
line(5, 10, 30, 55)
![](https://sun9-28.userapi.com/c853628/v853628100/11fd21/jFNfsw8YqU4.jpg)


##                                  Task2.py
def setup():
    size(300, 300)
    
def draw():
    line(pmouseX, pmouseY, mouseX, mouseY)
![](https://sun9-16.userapi.com/c853628/v853628100/11fd69/xuyR3UB6j3U.jpg)

 ###                                Task 3
`def setup(): `
`size(400, 400) `
`f = createFont("Arial", True) `
`textFont(f, 50) `

`def draw(): `
`fill(255, 3, 0) `
`text("M", 180, 200) `
`line(pmouseX, pmouseY, mouseX, mouseY)`
![](https://sun9-7.userapi.com/c855120/v855120541/124775/0VvwoYLMYOo.jpg)

 ###                                Task 4
pixels2D = [ [0, 250, 235, 201], 
             [100, 150, 30, 250],
             [0, 250, 235, 201],
             [100, 150, 30, 250] ]

pixel_size = 50
canvas_size = len(pixels2D) * pixel_size
x = 0
y = 0
def setup():
    size(canvas_size, canvas_size)
    background(2, 25, 255)
    noLoop()

def draw():
    for row in pixels2D:
        for col in pixels2D:
            global x
            global y
            random_color = random(0, 255)
            fill(random_color)
            rect(x, y, pixel_size, pixel_size)
            x = x + pixel_size
        x = 0
        y = y + pixel_size
![](https://sun9-32.userapi.com/c856128/v856128320/136a2e/6x38oKQ4t6A.jpg)

 ###                                Task 5
pixels2D = [ [0, 250, 235, 201], 
             [100, 150, 30, 250],
             [0, 250, 235, 201],
             [100, 150, 30, 250] ]

pixel_size = 50
canvas_size = len(pixels2D) * pixel_size
x = 0
y = 0
def setup():
    size(canvas_size, canvas_size)
    background(2, 25, 255)
    noLoop()

def draw():
    i = 0
    j = 0
    for row in pixels2D:
        for col in pixels2D:
            global x
            global y
            random_color = random(0, 255)
            if i == j:                                          
                fill(255, 0, 0)
            else:
                fill(random_color)
            rect(x, y, pixel_size, pixel_size)
            x = x + pixel_size
            j = j + 1
        x = 0
        y = y + pixel_size
        i = i + 1
        j = 0
![](https://sun9-22.userapi.com/c855420/v855420933/12edc1/D-dhLFzQrLE.jpg)

 ###                                Task 6
pixels2D = [ [0, 250, 235, 201], 
             [100, 150, 30, 250],
             [0, 250, 235, 201],
             [100, 150, 30, 250] ]

pixel_size = 50
canvas_size = len(pixels2D) * pixel_size
x = 0
y = 0
a = 0
b = 0
def setup():
    size(canvas_size, canvas_size)
    background(2, 25, 255)
    frameRate(1) 
    for row in pixels2D:
        for col in pixels2D:
            global x
            global y
            random_color = random(0, 255)                            
            fill(random_color)
            rect(x, y, pixel_size, pixel_size)
            x = x + pixel_size
            print(a, b)
        x = 0
        y = y + pixel_size
def draw():
    a = mouseX
    b = mouseY
    print(a, b) 
    if a < 51 and b < 51: 
        r = random(0, 255) 
        t = random(0, 255) 
        p = random(0, 255) 
        f = random(0, 255) 
        g = random(0, 255) 
        h = random(0, 255) 
        k = random(0, 255) 
        l = random(0, 255) 
        n = random(0, 255) 
        v = random(0, 255) 
        fill(r) 
        rect(0, 0, pixel_size, pixel_size)
        fill(t) 
        rect(0, 50, pixel_size, pixel_size)
        fill(p) 
        rect(0, 100, pixel_size, pixel_size)  
        fill(f) 
        rect(0, 150, pixel_size, pixel_size)   
       
        fill(g) 
        rect(50, 0, pixel_size, pixel_size)    
        fill(h) 
        rect(50, 50, pixel_size, pixel_size)    
        fill(k)      
        rect(50, 100, pixel_size, pixel_size)
        fill(l) 
        rect(50, 150, pixel_size, pixel_size)
       
        fill(n) 
        rect(100, 0, pixel_size, pixel_size)  
        fill(v) 
        rect(100, 50, pixel_size, pixel_size)   
        fill(r) 
        rect(100, 100, pixel_size, pixel_size)    
        fill(t) 
        rect(100, 150, pixel_size, pixel_size)       
        
        fill(p) 
        rect(150, 0, pixel_size, pixel_size)  
        fill(h) 
        rect(150, 50, pixel_size, pixel_size)   
        fill(g) 
        rect(150, 100, pixel_size, pixel_size)    
        fill(v) 
        rect(150, 150, pixel_size, pixel_size) 

 ###                                Task 7

def setup():
    size(500, 500)
    background(0, 255, 0, 255)
def draw():
    a = 0
    b = 0
    a = mouseX
    b = mouseY
    if b < 250 and mousePressed:
        background(0, 0, 0, 0)
    if b > 250 and mousePressed:
        background(255, 255, 255, 255)
    print(b)




def setup():
    size(400, 400)
    background(255, 226, 201)
def draw():
    fill(194, 155, 110, 50)
    noStroke()
    triangle(220, 80, 30, 360, 320, 220) #большой треугольник
    
    fill(240, 93, 93, 50)
    noStroke()
    triangle(200, 40, 240, 20, 220, 140) # второй треугольник
    
    stroke(0, 0, 0) #контур круг
    strokeWeight(1)
    noFill()
    circle(80, 100, 100)
    stroke(0, 0, 0) # второй контур
    noFill()
    circle(80, 100, 90)
    stroke(189, 125, 74) # третий
    strokeWeight(5)
    noFill()
    circle(80, 100, 80)
    stroke(0, 0, 0) # 4
    strokeWeight(1)
    noFill()
    circle(80, 100, 75)
    stroke(92, 148, 250) # 5
    strokeWeight(5)
    noFill()
    circle(80, 100, 30)
    fill(189, 125, 75) # 6
    noStroke()
    circle(80, 100, 25)
    stroke(0, 0, 0) # 7
    strokeWeight(1)
    noFill()
    circle(80, 100, 30)
    
    fill(0, 0, 0) # черный треугольник
    noStroke()
    triangle(240, 320, 20, 220, 300, 380) 
    fill(255, 246, 77) # желтый круг
    stroke(0, 0, 0)
    circle(90, 310, 32)
    
    fill(255, 255, 255) # white crc
    stroke(0, 0, 0)
    circle(200, 295, 60)
    fill(255, 246, 77) # yellow crc
    stroke(0, 0, 0)
    circle(200, 295, 45)
    fill(255, 130, 77) # red crc
    stroke(0, 0, 0)
    circle(200, 295, 20)
    noFill()                 # stroke
    stroke(0, 0, 0)
    circle(200, 295, 50)
    fill(255, 179, 179, 95)  # float crc
    stroke(0, 0, 0)
    circle(235, 315, 50)
    fill(124, 164, 252, 90)  # blue crc
    stroke(0, 0, 0)
    circle(239, 275, 50)
    
    noStroke()               # square
    fill(255, 130, 77, 50)
    square(135, 150, 70)
    
    noFill()                 # central crc
    stroke(0, 0, 0)
    circle(225, 180, 70)
    
    fill(0, 0, 0)            #frst quad
    quad(20, 180, 60, 180, 60, 190, 20, 190)
    
    quad(40, 250, 60, 250, 60, 255, 40, 255) # sec quad
    
    fill(124, 164, 252, 90)
    noStroke()
    quad(30, 295, 65, 285, 110, 350, 90, 380)
    
    fill(0, 43, 143)         #blue square  
    square(120, 360, 30)
    
    stroke(255, 0, 0, 90)    #line
    strokeWeight(5)
    line(290, 70, 165, 370)
    
    fill(0, 43, 143)  
    noStroke()       
    square(195, 380, 10)
    
    fill(0, 43, 143)  
    noStroke()       #blue square  
    square(240, 365, 5)
    
    
    circle(167, 320, 4)
    circle(198, 337, 5)
    circle(269, 337, 5)
    circle(268, 299, 6)
    circle(344, 312, 5)
    circle(317, 267, 5)
    circle(318, 239, 5)
    circle(146, 253, 2)
    circle(202, 232, 2)
    circle(272, 170, 2)
    circle(270, 206, 2)
    
    noFill()
    stroke(0, 0, 0, 90)
    strokeWeight(1)
    bezier(140, 130,160, 180, 100, 200, 160, 240)
    bezier(138, 65, 200, 115, 130, 201, 174, 230)
    strokeWeight(1)
    line(250, 130, 313, 108)
    line(254, 137, 302, 97)
    line( 265, 146, 290, 90)
    line(282, 89, 303, 124)
    line(277, 93, 297, 127)
    line(278, 101, 284, 133)
    a = 0
    b = 0
    a = mouseX
    b = mouseY
    if b < 200 and mousePressed:
        background(0, 0, 0)
    if b > 200 and mousePressed:
        background(255, 255, 255)
    print(a, b)
![](https://sun9-26.userapi.com/c853524/v853524020/1419ad/ydamYL3O-Ms.jpg)

![](http://www.wassilykandinsky.ru/images/works/544.jpg)