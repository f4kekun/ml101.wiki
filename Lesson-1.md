                        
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

 ###      Task 3
`def setup(): `
`size(400, 400) `
`f = createFont("Arial", True) `
`textFont(f, 50) `

`def draw(): `
`fill(255, 3, 0) `
`text("M", 180, 200) `
`line(pmouseX, pmouseY, mouseX, mouseY)`
![](https://sun9-7.userapi.com/c855120/v855120541/124775/0VvwoYLMYOo.jpg)





size(200, 200)
pixels2D = [ [255, 255, 40, 30],  
          [0, 100, 200, 255],
          [50, 50, 50, 50],
          [200, 200, 200, 200]]
        
fill(pixels2D[0][0])
rect(0, 0, 50, 50)

fill(pixels2D[0][1])
rect(50, 0, 50, 50)

fill(pixels2D[0][2])
rect(100, 0, 50, 50)

fill(pixels2D[0][3])
rect(150, 0, 50, 50)


fill(pixels2D[1][0])
rect(0, 50, 50, 50)

fill(pixels2D[1][1])
rect(50, 50, 50, 50)

fill(pixels2D[1][2])
rect(100, 50, 50, 50)

fill(pixels2D[1][3])
rect(150, 50, 50, 50)


fill(pixels2D[2][0])
rect(0, 100, 50, 50)

fill(pixels2D[2][1])
rect(50, 100, 50, 50)

fill(pixels2D[2][2])
rect(100, 100, 50, 50)

fill(pixels2D[2][3])
rect(150, 100, 50, 50)


fill(pixels2D[3][0])
rect(0, 150, 50, 50)

fill(pixels2D[3][1])
rect(50, 150, 50, 50)

fill(pixels2D[3][2])
rect(100, 150, 50, 50)

fill(pixels2D[3][3])
rect(150, 150, 50, 50)


![](https://sun9-35.userapi.com/c853620/v853620025/13af4f/YbhrV3f07QU.jpg)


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

def draw():
    for row in pixels2D:
            global x
            global y
            random_color = random(0, 255)
            fill(random_color)
            rect(x, y, pixel_size, pixel_size)
            x = x + pixel_size
            if x > 150:
                x = 0
                y = 50
            if x > 151 and y == 50:
                x = 0
                y = 100

![](https://sun9-50.userapi.com/c857228/v857228499/11b32/X3DpzGpEX7U.jpg)

