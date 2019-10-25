
add_library("svg")
beginRecord(SVG,"REY.svg")
size (1000,1000)

fill(255,255,255) 
stroke(255,0,0) 
ellipse(500,500,300,300)




fill(0,0,0) 
stroke(0,0,0) 
ellipse(500,520,75,75)
line(100,100,100,100)

fill(255,255,255)
stroke(255,0,0) 
ellipse(500,400,50,50)



fill(44,44,44)
f = createFont ("arfal",True)
textFont(f,50)
text("python!",425,500)






ellipse(50,100,100,100)
def foo(x,y):
    for l in range (100):
        stroke(0,110,255)
        line(x,y,100,100)
        x = x + 10
    foo(10,10)

endRecord()
    ![](https://sun9-59.userapi.com/c858432/v858432304/b46e2/5JzArc6GUls.jpg)