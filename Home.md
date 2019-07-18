#!/usr/bin/env python
# -*- coding: utf-8 -*-
from __future__ import print_function

from RN42 import RN42
from time import sleep
import RPi.GPIO as GPIO
import sys
import time
import datetime
import random
import numpy as np


# args[1] : run mode (0 = random mode, 1 = ai mode, 2 = debug mode)
args = sys.argv

MODE_RAMDOM = "0"
MODE_AI = "1"
MODE_DEBUG = "2"

WAIT_SEND = 4
WAIT_RECV = 0.5
WAIT_RETRY = 1

# ----- IO Settings -----
# Please check io configuration
GPIO_POUT_LED_RED = 26
GPIO_POUT_LED_BLUE = 27
GPIO_PIN_COLLECT = 28
GPIO_PIN_PREDICT = 29
#GPIO.setmode(GPIO.BCM)
#GPIO.setup(GPIO_PIN_COLLECT,GPIO.IN)
#GPIO.setup(GPIO_POUT_LED_RED,GPIO.OUT)
#GPIO.setup(GPIO_POUT_LED_BLUE,GPIO.OUT)

print("tst",end='\n')
BLE_DEVICE_MAC_ADDRESS = "00:06:66:8C:D5:EA"
PORT_NUM = 1
RECV_SIZE = 128 #1024
# Connection part

ras = RN42("ras", BLE_DEVICE_MAC_ADDRESS, PORT_NUM)
ras.connectBluetooth(ras.bdAddr,ras.port)
ras.sock.send("1,XY," + str(70) + "," + str(60))

class Main():
    def __init__(self):
        self.tmp = 1
        
    
    def start(self):
        
        

        #time.sleep(2)
        print("Initialize complete!",end='\n')

        if args[1] == MODE_RAMDOM:
            print("Selected random mode", end='\n')
            self.randomMode()
        elif args[1] == MODE_AI:
            print("Selected ai mode", end='\n')

        elif args[1] == MODE_DEBUG:
            print("Selected debug mode", end='\n')
            self.debugMode()
        else:
            print("Invalid args", end='\n')

    def get_sensor_data(self, pinNum):
        retryCount = 0
        rawdata = ''

        while 1:
            rawdata += ras.sock.recv(RECV_SIZE)
            print(rawdata, end='\n')
            if rawdata.find('\n') > 0:                           
                break                       
            
            time.sleep(WAIT_RECV)               
            #print(rawdata, end="")
            
            if rawdata != "retry":
                retryCount += 1
                print("retry part:" + str(retryCount), end='\n')

                time.sleep(WAIT_RETRY)
                
        return rawdata

    def set_degree_and_get_sensor(self, degX, degY, pinNum):
        ras.sock.send("1,XY," + str(degX) + "," + str(degY))
        time.sleep(WAIT_SEND)

        # get sensor data & retry
        while 1:
            data = self.get_sensor_data(GPIO_PIN_PREDICT)

            if data == "retry":
                ras.sock.send("1,XY," + str(degX) + "," + str(degY))
                time.sleep(WAIT_SEND)
            else:
                return data

    def randomMode(self):
        try:
            self.env = Environment()

            currentState = self.env.initialize()
            print("Create env",end='\n')
            print("update Deg (initial),X=," + str(currentState[0]) + ",Y=," + str(currentState[1]),end='\n')

            sensorData = self.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
            print("recv=," + sensorData, end='\n')

            self.env.set_currentState(sensorData)
            NN_input = self.env.get_NNInput()
            print("NN_Input(initial),=," + NN_input,end='\n')

            #copy 4dims
            preprocessed_NN_input = utility.get_initial_state(NN_input)

            while 1:
                sensorData = ''
                #NN_output = self.model.predict(feed_dict={self.s: [np.float32(preprocessed_NN_input)]})
                #print(NN_output,end='\n')
                #selectedAction = np.argmax(NN_output)

                selectedAction = random.randint(0,5)
                print("selectedAction,actNum=," + str(selectedAction),end='\n')

                currentState, reward, done, _ = self.env.update_degree(selectedAction)
                print("updateDeg,X=," + str(currentState[0]) + ",Y=," + str(currentState[1]),end='\n')

                if done:
                    if reward < 0:
                        print("out of range / not over Theashold",end='\n')
                    else:
                        print("Complete",end='\n')
                    break

                #set degree and get sensor data
                sensorData = self.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
                print("recv=," + sensorData, end='\n')

                #end while
                NN_input = self.env.set_diffState(sensorData)
                print("NN_Input,=," + NN_input,end='\n')

                #copy 4dims
                preprocessed_NN_input = self.env.preprocess(NN_input)
                print("preprocessed_NN_input,=," + NN_input,end='\n')

        except KeyboardInterrupt:
            ras.disconnect(ras.sock)

    def debugMode(self):
        while 1:
            try:
                sensorData = ''

                #send fixed degree and get sensor data
                sensorData = self.set_degree_and_get_sensor(80, 70, GPIO_PIN_PREDICT)
                print("recv=," + sensorData, end='\n')

            except KeyboardInterrupt:
                ras.disconnect(ras.sock)

#EOF

class Environment():
    def __init__(self):
        self.state_size = 12
        self.state_length = 4
        self.ad_max = 1023.0
        self.reward = 0
        self.done = False
        self.currentState = []
        self.isOverRange = False
        self.selectedAction = 0
        self.currentDegX = 0
        self.currentDegY = 0
        self.XdegMin = 0
        self.XdegMax = 14
        self.YdegMin = 6
        self.YdegMax = 14

    def preprocess(self, observation):
        return np.reshape(observation, (1,self.state_size))

    def get_initial_state(self, observation):
        state = [observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)

    def initialize(self):
        self.reward = 0
        self.isOverRange = False
        self.done = False
        self.currentDegX = 0
        self.currentDegY = 0

        return self.get_random_degree()

    def get_random_degree(self):
        self.currentDegX = random.randint(self.XdegMin,self.XdegMax)
        self.currentDegY = random.randint(self.YdegMin,self.YdegMax)

        self.currentState = []
        self.currentState.append(self.currentDegX)
        self.currentState.append(self.currentDegY)

        for i in range(self.state_size):
            self.currentState.append(0)

        return self.currentState

    #at first (not including diff)
    def set_currentState(self, observation):
        #observation is string 
        #but state is float
        tmpState = np.array(self.currentState)

        #normalize
        tmpState[2:8] = (observation[0:6] / self.ad_max)

        self.currentState = np.array(tmpState)

        return self.currentState

    #set state (including diff)
    def set_diffState(self, nextObservation):
        tmpState = np.array(self.currentState)

        nextState = np.zeros(14)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]

        #normalize
        nextState[2:8] = (observation[0:6] / self.ad_max)

        #diff
        nextState[8] = nextState[2] - tmpState[2]
        nextState[9] = nextState[3] - tmpState[3]
        nextState[10] = nextState[4] - tmpState[4]
        nextState[11] = nextState[5] - tmpState[5]
        nextState[12] = nextState[6] - tmpState[6]
        nextState[13] = nextState[7] - tmpState[7]

        self.currentState = np.array(nextState)

        return self.currentState

    # reshape for NN input
    def get_NNInput(self, isFirstPoint = False):
        if isFirstPoint:
            return np.array(self.currentState[2:14])
        else:
            return np.array(self.currentState[2:14])

    
    def update_degree(self, actNum):
        tmpState = np.array(self.currentState)
        self.selectedAction = act

        parser = argparse.ArgumentParser()
        parser.add_argument('--isOverThreashold', type=bool, default=False, help='false:not goal position / true:goal position')
        args = parser.parse_args()

        if self.isOverRange == True:
            # print('out of range old')
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, args
        
        #tmpState[0] = Axis-X, [1] = Axis-Y
        if act == 0:
            tmp = [tmpState[1],tmpState[0],"right"]
            self.history.append(tmp)    
            tmpState[0] += 1

        elif act == 1:
            tmp = [tmpState[1],tmpState[0],"left"]
            self.history.append(tmp)
            tmpState[0] -= 1
        elif act == 2:
            tmp = [tmpState[1],tmpState[0],"down"]
            self.history.append(tmp)
            tmpState[1] += 1
        elif act == 3:
            tmp = [tmpState[1],tmpState[0],"up"]
            self.history.append(tmp)
            tmpState[1] -= 1
        elif act == 4:
            tmp = [tmpState[1],tmpState[0],"stop"]
            self.history.append(tmp)
            tmpState[0] += 0
            tmpState[1] += 0

        #check limit (after update)
        if tmpState[0] <= (self.width-1) and tmpState[0] >= 0 and tmpState[1] <= (self.height-1) and tmpState[1] >= 0:
            self.isOverRange = False
        else:
            # print('out of range')
            self.isOverRange = True
            self.reward = -1
            self.done = True
            return self.currentState, self.reward, self.done, args

        #update internal state
        nextState = np.zeros(14)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]

        nextState[2:8] = np.array(self.field[int(tmpState[0]),int(tmpState[1])][0:6])

        #diff
        nextState[8] = nextState[2] - tmpState[2]
        nextState[9] = nextState[3] - tmpState[3]
        nextState[10] = nextState[4] - tmpState[4]
        nextState[11] = nextState[5] - tmpState[5]
        nextState[12] = nextState[6] - tmpState[6]
        nextState[13] = nextState[7] - tmpState[7]

        self.currentState = np.array(nextState)

        self.reward, self.done, args.isOverThreashold = self.get_reward(act)

        return self.currentState, self.reward, self.done, args

mclass = Main()
mclass.start()
