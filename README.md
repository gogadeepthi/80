from machine import Pin
from time import sleep
a=Pin(1,(Pin.OUT))
b=Pin(2,(Pin.OUT))
c=Pin(3,(Pin.OUT))
d=Pin(4,(Pin.OUT))
e=Pin(5,(Pin.OUT))
f=Pin(6,(Pin.OUT))
g=Pin(7,(Pin.OUT))
def clear():
    a.value(0)
    b.value(0)
    c.value(0)
    d.value(0)
    e.value(0)
    f.value(0)
    g.value(0)

while True:
    clear()
    b.value(1)
    c.value(1)
    sleep(1)
    clear()
    a.value(1)
    b.value(1)
    d.value(1)
    e.value(1)
    f.value(1)
    sleep(1)
    clear()
    a.value(1)
    b.value(1)
    c.value(1)
    d.value(1)
    f.value(1)
    sleep(1)
    clear()
    b.value(1)
    c.value(1)
    f.value(1)
    g.value(1)
    sleep(1)
    clear()
    a.value(1)
    c.value(1)
    d.value(1)
    f.value(1)
    g.value(1)
    sleep(1)
    clear()
    a.value(1)
    c.value(1)
    d.value(1)
    e.value(1)
    f.value(1)
    g.value(1)
    sleep(1)
    clear()
    a.value(1)
    b.value(1)
    c.value(1)
    sleep(1)
    clear()
    a.value(1)
    b.value(1)
    c.value(1)
    d.value(1)
    e.value(1)
    f.value(1)
    g.value(1)
    sleep(1)


   


    
    
    
    

    
    
    
    

    
    
    
    

