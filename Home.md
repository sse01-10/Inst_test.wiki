#!/usr/bin/env python
# -*- coding: utf-8 -*-
from __future__ import print_function

from connector_0725 import BLEConnector
from envi_0725 import Environment
from IOControl_0725 import IOControl

import os
import numpy as np
import tensorflow as tf
import keras
from keras import backend as K
from keras.models import Sequential
from keras.models import Model
from keras.layers import *
from keras.optimizers import Adam
from tensorflow.python.keras.models import load_model

from time import sleep
import sys
import time
import datetime
import random

import argparse

# args[1] : run mode (0 = random mode, 1 = ai mode, 2 = debug mode)
args = sys.argv

ARGS_MODE_RAMDOM = "0"
ARGS_MODE_AI = "1"
ARGS_MODE_DEBUG = "2"

class Main():
    MAX_EPISODES = 5
    MAX_STEPS = 200

    def __init__(self, isUseBLE = True, isIOControl = True):
        #-------------BLE device connection part-------------
        self.isUseBLE = isUseBLE
        self.isIOControl = isIOControl

        if self.isUseBLE:
            self.connector = BLEConnector(True)

        if self.isIOControl:
            self.IOControl = IOControl()

        #-------------envirionment initalize part-------------
        self.env = Environment()

    def start(self):
        print("Initialize complete!",end='\n',flush=True)

        if args[1] == ARGS_MODE_RAMDOM:
            print("Selected random mode", end='\n',flush=True)
            self.randomMode()
        elif args[1] == ARGS_MODE_AI:
            print("Selected ai mode", end='\n',flush=True)
            self.ai_sano_Mode()
            #self.ai_sano_Mode_print()
        elif args[1] == ARGS_MODE_DEBUG:
            print("Selected debug mode", end='\n',flush=True)
            self.debugMode()
        else:
            print("Invalid args", end='\n',flush=True)

    # for debug
    def huberloss(y_true, y_pred):
        err = y_true - y_pred
        cond = K.abs(err) < 1.0
        L2 = 0.5 * K.square(err)
        L1 = (K.abs(err) - 0.5)
        loss = tf.where(cond, L2, L1)  # Keras does not cover where function in tensorflow :-(
        return K.mean(loss)

    def ai_sano_Mode(self):
        try:
            #--------load model--------
            print("load model.",end='',flush=True)
            DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__))

            #new model
            MODEL_FILE_NAME = DIRECTORY_NAME + '/qiita08_r2d2_image_lstm.h5_model.h5'
            self.model = load_model(MODEL_FILE_NAME)

            #old model
            #MODEL_FILE_NAME = DIRECTORY_NAME + '/model.h5'
            #self.model = load_model(MODEL_FILE_NAME, custom_objects={'huberloss': huberloss})

            self.model.summary()

            #--------version check--------
            print(keras.__version__,flush=True) 
            print(tf.__version__,flush=True)

            #--------predict(episode) start--------
            for i in range(MAX_EPISODES):
                selectedAction = 0
                reward = 0
                episode = i+1
                
                #---------Reset flags and Get initial position-------------
                currentState = self.env.initialize()
                print('Start Episode %d : x %d : y %d' % (episode, currentState[0], currentState[1]),end='\n',flush=True)

                if self.isUseBLE:
                    sensorData = self.connector.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
                else:
                    sensorData = ['0','0','0','0','0','0']

                self.env.set_currentState(sensorData)
                NN_input = self.env.reshaped_sano_NNinput()
                s = 0
                #--------steps--------
                for s in range(MAX_STEPS):
                    sensorData = ''

                    #-----------predict------------
                    NN_output = self.model.predict(NN_input)[0]
                    selectedAction = np.argmax(NN_output)

                    #----------limit check------------
                    currentState, reward, done, _ = self.env.update_deg_and_check(selectedAction)

                    if done:
                        #---------max search----------
                        if selectedAction == 4:
                            # 
                            # self.connector.get_max_sensor(GPIO_PIN_PREDICT)

                        break

                    print('     Episode %d : steps %d : x %d : y %d : action %d reward %d' % (episode, s , currentState[0], currentState[1], selectedAction, reward),end='\n',flush=True)

                    #-------------step---------------
                    if self.isUseBLE:
                        sensorData = self.connector.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
                    else:
                        sensorData = ['0','0','0','0','0','0']

                    #------------create next NN_input--------------
                    currentState = self.env.set_diffState(sensorData)
                    NN_input = self.env.reshaped_sano_NNinput()

                print('End Episode %d : steps %d : x %d : y %d : action %d reward %d' % (episode, s , currentState[0], currentState[1], selectedAction, reward),end='\n',flush=True)

        except KeyboardInterrupt:
            if self.isUseBLE:
                self.connector.dispose()

            if self.isIOControl:
                self.IOControl.dispose()


    def randomMode(self):
        try:
            currentState = self.env.initialize()
            print("Create env",end='\n')
            print("update Deg (initial),X=," + str(currentState[0]) + ",Y=," + str(currentState[1]),end='\n')

            if self.isUseBLE:
                sensorData = self.connector.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
            else:
                sensorData = ['0','0','0','0','0','0']
                        
            print("recv=," + str(sensorData), end='\n')

            self.env.set_currentState(sensorData)
            NN_input = self.env.get_NNInput()
            print("NN_Input(initial),=," + str(NN_input),end='\n')

            #copy 4dims
            preprocessed_NN_input = utility.get_initial_state(NN_input)

            while 1:
                sensorData = ''

                selectedAction = random.randint(0,4)
                print("selectedAction,actNum=," + str(selectedAction),end='\n')

                currentState, reward, done, _ = self.env.update_deg_and_check(selectedAction)
                print("updateDeg,X=," + str(currentState[0]) + ",Y=," + str(currentState[1]),end='\n')

                if done:
                    if reward < 0:
                        print("out of range / not over Theashold",end='\n')
                    else:
                        print("Complete",end='\n')
                    break

                #set degree and get sensor data
                if self.isUseBLE:
                    sensorData = self.connector.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
                else:
                    sensorData = ['0','0','0','0','0','0']
                print("send," + str(currentState[0]) + "," + str(currentState[1]) + "recv=," + str(sensorData), end='\n')

                #end while
                NN_input = self.env.set_diffState(sensorData)
                print("NN_Input,=," + str(NN_input),end='\n')

                #reshape state(,4,12)
                preprocessed_NN_input = self.env.preprocess(NN_input)
                print("preprocessed_NN_input,=," + str(NN_input),end='\n')

        except KeyboardInterrupt:
            if self.isUseBLE:
                self.connector.dispose()

            if self.isIOControl:
                self.IOControl.dispose()


    def debugMode(self):
        while 1:
            try:
                sensorData = ''

                #send fixed degree and get sensor data
                if self.isUseBLE:
                    sensorData = self.connector.set_degree_and_get_sensor(80, 70, GPIO_PIN_PREDICT)                              
                else:
                    sensorData = ['0','0','0','0','0','0']

                print("send," + str(80) + "," + str(70) + "recv=," + str(sensorData), end='\n')

                time.sleep(2)

            except KeyboardInterrupt:
                if self.isUseBLE:
                    self.connector.dispose()

                if self.isIOControl:
                    self.IOControl.dispose()


    def ai_sano_Mode_print(self):

        try:
            #--------load model--------
            print("load model.",end='',flush=True)
            DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__))

            MODEL_FILE_NAME = DIRECTORY_NAME + '/qiita08_r2d2_image_lstm.h5_model.h5'
            self.model = load_model(MODEL_FILE_NAME)

            #MODEL_FILE_NAME = DIRECTORY_NAME + '/model.h5'
            #self.model = load_model(MODEL_FILE_NAME, custom_objects={'huberloss': huberloss})

            print("load complete.",end='',flush=True)
            self.model.summary()

            #--------version check--------
            print(keras.__version__,flush=True) 
            print(tf.__version__,flush=True)

            self.env = Environment()

            #--------predict start--------
            for i in range(MAX_EPISODES):
                selectedAction = 0
                reward = 0
                episode = i+1
                
                #---------Reset flags and Get initial position-------------
                currentState = self.env.initialize()
                print('Start Episode %d : x %d : y %d' % (episode, currentState[0], currentState[1]),end='\n',flush=True)
                print("currentState," + str(currentState) ,end='',flush=True)

                if self.isUseBLE:
                    sensorData = self.connector.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
                else:
                    sensorData = ['0','0','0','0','0','0']                         
                print("recv SensorData," + str(sensorData) ,end='',flush=True)

                self.env.set_currentState(sensorData)
                NN_input = self.env.reshaped_sano_NNinput()
                print("reshape NN_input," + str(NN_input) ,end='',flush=True)
                s = 0
                for s in range(MAX_STEPS):
                    sensorData = ''

                    #-----------predict------------
                    print("predict start,",end='',flush=True)
                    NN_output = self.model.predict(NN_input)[0]
                    print("predict values," + str(NN_output),end='',flush=True)

                    selectedAction = np.argmax(NN_output)
                    print("selected action," + str(selectedAction),end='',flush=True)

                    #----------limit check------------
                    currentState, reward, done, _ = self.env.update_deg_and_check(selectedAction)
                    print("limit check complete,",end='',flush=True)

                    if done:
                        break

                    print('     Episode %d : steps %d : x %d : y %d : action %d reward %d' % (episode, s , currentState[0], currentState[1], selectedAction, reward),end='\n',flush=True)

                    #-------------step---------------
                    if self.isUseBLE:
                        sensorData = self.connector.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
                    else:
                        sensorData = ['0','0','0','0','0','0']                             
                    print("recv SensorData," + str(sensorData) ,end='',flush=True)

                    #------------create next NN_input--------------
                    currentState = self.env.set_diffState(sensorData)
                    print("currentState," + str(currentState) ,end='',flush=True)

                    NN_input = self.env.reshaped_sano_NNinput()
                    print("reshape NN_input," + str(NN_input) ,end='',flush=True)

                print('End Episode %d : steps %d : x %d : y %d : action %d reward %d' % (episode, s , currentState[0], currentState[1], selectedAction, reward),end='\n',flush=True)

        except KeyboardInterrupt:
            if self.isUseBLE:
                self.connector.dispose()

            if self.isIOControl:
                self.IOControl.dispose()


mclass = Main(True,False)
mclass.start()

#ram size over error ???
#sudo apt-get remove python-librabbitmq
#sudo pip install librabbitmq

#delete print function (future)

#EOF main

#!/usr/bin/env python
# -*- coding: utf-8 -*-
from __future__ import print_function

import os
import sys
from time import sleep
import datetime
import RPi.GPIO as GPIO

from RN42 import RN42

class BLEConnector():
    # please change MAC Address
    BLE_DEVICE_MAC_ADDRESS = "00:06:66:8C:D5:EA"
    DEVICE_NAME = "raspberryPi"
    PORT_NUM = 1
    RECV_SIZE = 128 #1024
    RETRY_NUM = 10
    WAIT_SEND = 4
    WAIT_RECV = 0.5
    WAIT_RETRY = 1

    def __init__(self, testPrint = False):
        self.bleConnector = RN42(DEVICE_NAME, BLE_DEVICE_MAC_ADDRESS, PORT_NUM)
        self.bleConnector.connectBluetooth(self.bleConnector.bdAddr,self.bleConnector.port)
        self.testPrint = testPrint

    def get_sensor_data(self, pinNum):
        rawdata = ''

        while 1:
            word = self.bleConnector.sock.recv(RECV_SIZE)
            # convert bytes to string
            rawdata += word.decode('utf-8')
            
            if self.testPrint:
                print("rawData(conutinue)" + rawdata, end='\n',flush=True)
            
            if rawdata.find('\n') > 0:                           
                break                       
            
            time.sleep(WAIT_RECV)

        if self.testPrint:
            print("rawData(complete)" + rawdata, end='\n',flush=True)
                
        return rawdata

    def set_degree_and_get_sensor(self, degX, degY, pinNum):
        retryCount = 0
        command = "1,XY," + str(degX) + "," + str(degY)
        self.bleConnector.sock.send(command)
        time.sleep(WAIT_SEND)

        # get sensor data & retry
        while 1:
            data = self.get_sensor_data(pinNum)

            if data == "retry":
                retryCount += 1

                if retryCount >= RETRY_NUM:
                    print("can't recv data:" + str(retryCount), end='\n')
                    return data
                else:
                    print("retry part:" + str(retryCount), end='\n')
                    self.bleConnector.sock.send(command)
                    time.sleep(WAIT_SEND)
            else:
                return data

    def get_max_sensor(self, pinNum):
        retryCount = 0
        #A : max searcher
        command = "1,A,0,0"
        self.bleConnector.sock.send(command)
        time.sleep(WAIT_SEND)

        # get sensor data & retry
        while 1:
            data = self.get_sensor_data(pinNum)

            if data == "retry":
                retryCount += 1
                if retryCount >= RETRY_NUM:
                    print("can't recv data:" + str(retryCount), end='\n')
                    return data
                else:
                    print("retry part:" + str(retryCount), end='\n')
                    self.bleConnector.sock.send(command)
                    time.sleep(WAIT_SEND)
            else:
                return data

    def dispose(self):
        self.bleConnector.disconnect(self.bleConnector.sock)

# EOF connector

#!/usr/bin/env python
# -*- coding: utf-8 -*-
from __future__ import print_function

import os
import numpy as np
import sys
import time
import random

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
        self.YdegMin = 0
        self.YdegMax = 7
        self.width = 150
        self.height = 80

    def reshaped_sano_NNinput(self):
        #for sano model
        return np.reshape(self.currentState[2:], [1, self.state_size])[np.newaxis, :, :]

    def preprocess(self, observation):
        #string to float
        float_observation = [float(s) for s in observation]
        tmp = float_observation[2:14]

        return np.reshape(tmp, (1,self.state_size))

    def get_initial_state(self, observation):
        #string to float
        float_observation = [float(s) for s in observation]

        state = [float_observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)

    # Reset flags and Get initial position
    def initialize(self):
        self.reward = 0
        self.isOverRange = False
        self.done = False
        self.currentDegX = 0
        self.currentDegY = 0

        return self.get_random_degree_and_state()

    def get_random_degree_and_state(self):
        self.currentDegX = random.randint(self.XdegMin,self.XdegMax) * 10
        self.currentDegY = random.randint(self.YdegMin,self.YdegMax) * 10

        self.currentState = []
        self.currentState.append(self.currentDegX)
        self.currentState.append(self.currentDegY)

        for i in range(self.state_size):
            self.currentState.append(0)

        return self.currentState

    #at first (not including diff)
    def set_currentState(self, observation):
        #observation is string 
        tmpState = np.array(self.currentState)

        #string to float
        float_observation = [float(s) for s in observation]

        #normalize
        #tmpState[2:8] = (float_observation[0:6] / self.ad_max)
        tmpState[2] = float_observation[0]/self.ad_max
        tmpState[3] = float_observation[1]/self.ad_max
        tmpState[3] = float_observation[2]/self.ad_max
        tmpState[5] = float_observation[3]/self.ad_max
        tmpState[6] = float_observation[4]/(self.ad_max * 4.0)
        tmpState[7] = float_observation[5]/self.ad_max

        self.currentState = np.array(tmpState)

        return self.currentState

    #set state (including diff)
    def set_diffState(self, observation):
        tmpState = np.array(self.currentState)

        nextState = np.zeros(14)
        #set current degree
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]

        #string to float
        float_observation = [float(s) for s in observation]

        #normalize
        #nextState[2:8] = (float_observation[0:6] / self.ad_max)
        nextState[2] = float_observation[0]/self.ad_max
        nextState[3] = float_observation[1]/self.ad_max
        nextState[3] = float_observation[2]/self.ad_max
        nextState[5] = float_observation[3]/self.ad_max
        nextState[6] = float_observation[4]/(self.ad_max * 4.0)
        nextState[7] = float_observation[5]/self.ad_max
        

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

    
    def update_deg_and_check(self, actNum):
        tmpState = np.array(self.currentState)
        self.selectedAction = actNum

        infoArgs = ''
        #parser = argparse.ArgumentParser()
        #parser.add_argument('--isOverThreashold', type=bool, default=False, help='false:not goal position / true:goal position')
        #usage: tempModule.py [-h] [--isOverThreashold ISOVERTHREASHOLD]
        #tempModule.py: error: unrecognized arguments: 0
        #infoArgs = parser.parse_args()

        if self.isOverRange == True:
            # print('allready out range')
            self.reward = -1
            self.done = True
            return self.currentState, self.reward, self.done, infoArgs
        
        #tmpState[0] = Axis-X, [1] = Axis-Y
        if actNum == 0:
            #tmp = [tmpState[1],tmpState[0],"right"]
            #self.history.append(tmp)    
            tmpState[0] += 10

        elif actNum == 1:
            #tmp = [tmpState[1],tmpState[0],"left"]
            #self.history.append(tmp)
            tmpState[0] -= 10
        elif actNum == 2:
            #tmp = [tmpState[1],tmpState[0],"down"]
            #self.history.append(tmp)
            tmpState[1] += 10
        elif actNum == 3:
            #tmp = [tmpState[1],tmpState[0],"up"]
            #self.history.append(tmp)
            tmpState[1] -= 10
        elif actNum == 4:
            #tmp = [tmpState[1],tmpState[0],"stop"]
            #self.history.append(tmp)
            tmpState[0] += 0
            tmpState[1] += 0

        #check limit (after update)
        if tmpState[0] <= (self.width-10) and tmpState[0] >= 0 and tmpState[1] <= (self.height-10) and tmpState[1] >= 0:
            self.isOverRange = False
            self.reward = 0
            self.done = False
            self.currentState = np.array(tmpState)
        else:
            # out of range
            self.isOverRange = True
            self.reward = -1
            self.done = True
            
        return self.currentState, self.reward, self.done, infoArgs

# EOF envi

#!/usr/bin/env python
# -*- coding: utf-8 -*-
from __future__ import print_function

import os
import numpy as np

from time import sleep
import RPi.GPIO as GPIO
import sys
import time
import datetime
import random

class IOControl():
    # ----- IO Settings -----
    # Please check io configuration
    GPIO_POUT_LED_RED = 26
    GPIO_POUT_LED_BLUE = 27
    GPIO_PIN_COLLECT = 28
    GPIO_PIN_PREDICT = 29

    REWARD_CLEAR = 1
    REWARD_FAILED = -1

    def __init__(self):
        self.test = True
        #-------------BLE device connection part-------------
        GPIO.setmode(GPIO.BCM)
        #from alexa to IO (using node-RED)
        GPIO.setup(GPIO_PIN_COLLECT,GPIO.IN)
        #GPIO.setup(GPIO_POUT_LED_RED,GPIO.OUT)
        #GPIO.setup(GPIO_POUT_LED_BLUE,GPIO.OUT)

    def checkRequest(self):
        #if pin XX is High => TRUE
        #else => FALSE
        if GPIO.input(GPIO_PIN_COLLECT) == GPIO.HIGH :
            return True
        else :
            return False

    def setComplete(self, reward):
        # reset status
        GPIO.set(GPIO_POUT_LED_RED, GPIO.LOW)
        GPIO.set(GPIO_POUT_LED_BLUE, GPIO.LOW)

        if reward == REWARD_CLEAR:
            GPIO.set(GPIO_POUT_LED_BLUE, GPIO.HIGH)
        elif reward == REWARD_FAILED:
            GPIO.set(GPIO_POUT_LED_RED, GPIO.HIGH)


    def dispose(self):
        GPIO.cleanup()

# EOF IOControl
