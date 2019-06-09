# -*- coding: utf-8 -*-
# Main.py
from __future__ import print_function

from RN42 import RN42
from time import sleep
import RPi.GPIO as GPIO
import sys
import time
import datetime

class Main:
    #""" Main Class """
    GPIO.setmode(GPIO.BCM)
    GPIO.setup(27,GPIO.IN)

    # Setting & Connect
    ras = RN42("ras", "00:06:66:8C:D5:EA", 1)
    ras.connectBluetooth(ras.bdAddr,ras.port)

    print("Entering main loop now",end='\n')

    while 1:
        
        data = ''
        try:

            if GPIO.input(27) == GPIO.HIGH:
                #start program
                ras.sock.send("2")
                print("start continus",end='\n')
                time.sleep(2)

                while 1:
                    if GPIO.input(27) == GPIO.LOW:
                        print("stop",end='\n')
                        ras.sock.send("c")
                        time.sleep(3)
                        tmp = ras.sock.recv(1024)
                        break
                        
                    while 1:
                        if GPIO.input(27) == GPIO.LOW:
                            #stop program

                            break

                        data += ras.sock.recv(1024)
                        if data.find('\n') > 0:                           
                            break                       
                        time.sleep(0.2)
                       
                    print(data, end="")
                    data = ''
            
        except KeyboardInterrupt:
            ras.disconnect(ras.sock)

---------------------

# -*- coding: utf-8 -*-
# Main.py
from __future__ import print_function

from RN42 import RN42
from time import sleep
import RPi.GPIO as GPIO
import sys
import time
import datetime

class Main:
    #""" Main Class """
    GPIO.setmode(GPIO.BCM)
    #GPIO.setup(4,GPIO.OUT)
    GPIO.setup(27,GPIO.IN)
    while 1:
        data = ''
        try:
            if GPIO.input(27) == GPIO.HIGH:
                print("High state")
                #break
            else:
                print("low state")
            time.sleep(1)
            
        except KeyboardInterrupt:
            GPIO.cleanup()
            ras.disconnect(ras.sock)

