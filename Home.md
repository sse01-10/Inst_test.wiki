#!/usr/bin/env python
# -*- coding: utf-8 -*-
from __future__ import print_function

#from Simulator.envi_v4 import bias
#from Simulator.loadData import load
import os
import numpy as np
import tensorflow as tf
import keras
from keras.optimizers import Adam
from keras import backend as K
from keras.models import Sequential
from keras.models import Model
from keras.layers import *
from keras.optimizers import Adam
from tensorflow.python.keras.models import load_model

from RN42 import RN42
from time import sleep
import RPi.GPIO as GPIO
import sys
import time
import datetime
import random

import argparse

# args[1] : run mode (0 = random mode, 1 = ai mode, 2 = debug mode)
args = sys.argv

def huberloss(y_true, y_pred):
    err = y_true - y_pred
    cond = K.abs(err) < 1.0
    L2 = 0.5 * K.square(err)
    L1 = (K.abs(err) - 0.5)
    loss = tf.where(cond, L2, L1)  # Keras does not cover where function in tensorflow :-(
    return K.mean(loss)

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

# please change MAC Address
BLE_DEVICE_MAC_ADDRESS = "00:06:66:8C:D5:EA"
PORT_NUM = 1
RECV_SIZE = 128 #1024

class Main():
    def __init__(self):
        # Connection part
        self.ras = RN42("ras", BLE_DEVICE_MAC_ADDRESS, PORT_NUM)
        self.ras.connectBluetooth(self.ras.bdAddr,self.ras.port)
        
    def start(self):

        print("Initialize complete!",end='\n')

        if args[1] == MODE_RAMDOM:
            print("Selected random mode", end='\n')
            self.randomMode()
        elif args[1] == MODE_AI:
            print("Selected ai mode", end='\n')
            self.ai_sano_Mode()
        elif args[1] == MODE_DEBUG:
            print("Selected debug mode", end='\n')
            self.debugMode()
        else:
            print("Invalid args", end='\n')

    def get_sensor_data(self, pinNum):
        #rawdata = ''

        while 1:
            rawdata += self.ras.sock.recv(RECV_SIZE)
            print(rawdata, end='\n')
            if rawdata.find('\n') > 0:                           
                break                       
            
            time.sleep(WAIT_RECV)
                
        return rawdata

    def set_degree_and_get_sensor(self, degX, degY, pinNum):
        retryCount = 0
        self.ras.sock.send("1,XY," + str(degX) + "," + str(degY))
        time.sleep(WAIT_SEND)

        # get sensor data & retry
        while 1:
            data = self.get_sensor_data(GPIO_PIN_PREDICT)

            if data == "retry":
                retryCount += 1
                print("retry part:" + str(retryCount), end='\n')
                self.ras.sock.send("1,XY," + str(degX) + "," + str(degY))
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
            print("recv=," + str(sensorData), end='\n')

            self.env.set_currentState(sensorData)
            NN_input = self.env.get_NNInput()
            print("NN_Input(initial),=," + str(NN_input),end='\n')

            #copy 4dims
            preprocessed_NN_input = utility.get_initial_state(NN_input)

            while 1:
                sensorData = ''

                #NN_output = self.model.predict(feed_dict={self.s: [np.float32(preprocessed_NN_input)]})
                #print(NN_output,end='\n')
                #selectedAction = np.argmax(NN_output)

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
                sensorData = self.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
                print("send," + str(currentState[0]) + "," + str(currentState[1]) + "recv=," + str(sensorData), end='\n')

                #end while
                NN_input = self.env.set_diffState(sensorData)
                print("NN_Input,=," + str(NN_input),end='\n')

                #reshape state(,4,12)
                preprocessed_NN_input = self.env.preprocess(NN_input)
                print("preprocessed_NN_input,=," + str(NN_input),end='\n')

        except KeyboardInterrupt:
            self.ras.disconnect(self.ras.sock)


    def debugMode(self):
        while 1:
            try:
                sensorData = ''

                #send fixed degree and get sensor data
                sensorData = self.set_degree_and_get_sensor(80, 70, GPIO_PIN_PREDICT)
                print("send," + str(80) + "," + str(70) + "recv=," + str(sensorData), end='\n')

                time.sleep(2)

            except KeyboardInterrupt:
                self.ras.disconnect(self.ras.sock)



    def huberloss(y_true, y_pred):
        err = y_true - y_pred
        cond = K.abs(err) < 1.0
        L2 = 0.5 * K.square(err)
        L1 = (K.abs(err) - 0.5)
        loss = tf.where(cond, L2, L1)  # Keras does not cover where function in tensorflow :-(
        return K.mean(loss)

    def ai_sano_Mode(self):
        MAX_EPISODES = 5
        MAX_STEPS = 200

        try:
            #--------load model--------
            print("load model.",end='')
            DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) #+ '\\'
            MODEL_FILE_NAME = DIRECTORY_NAME + '/model.h5'  #'qiita08_r2d2_image_lstm.h5_model.h5'
            #self.model = load_model(MODEL_FILE_NAME)
            self.model = load_model(MODEL_FILE_NAME, custom_objects={'huberloss': huberloss})
            self.model.summary()

            #--------version check--------
            print(keras.__version__) 
            print(tf.__version__)

            self.env = Environment()

            #--------predict start--------
            for i in range(MAX_EPISODES):
                selectedAction = 0
                reward = 0
                episode = i+1
                
                #---------Reset flags and Get initial position-------------
                currentState = self.env.initialize()
                print('Start Episode %d : x %d : y %d' % (episode, currentState[0], currentState[1]),end='\n')

                sensorData = self.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              

                self.env.set_currentState(sensorData)
                NN_input = self.env.reshaped_sano_NNinput()
                s = 0
                for s in range(MAX_STEPS):
                    sensorData = ''

                    #-----------predict------------
                    NN_output = self.model.predict(NN_input)[0]
                    selectedAction = np.argmax(NN_output)

                    #----------limit check------------
                    currentState, reward, done, _ = self.env.update_deg_and_check(selectedAction)

                    if done:
                        break

                    print('     Episode %d : steps %d : x %d : y %d : action %d reward %d' % (episode, s , currentState[0], currentState[1], selectedAction, reward),end='\n')

                    #-------------step---------------
                    sensorData = self.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              

                    #------------create next NN_input--------------
                    currentState = self.env.set_diffState(sensorData)
                    NN_input = self.env.reshaped_sano_NNinput()

                print('End Episode %d : steps %d : x %d : y %d : action %d reward %d' % (episode, s , currentState[0], currentState[1], selectedAction, reward),end='\n')

        except KeyboardInterrupt:
            self.ras.disconnect(self.ras.sock)



    def ai_sano_Mode_temp(self):
        MAX_EPISODES = 5
        MAX_STEPS = 200

        try:
            #--------load model--------
            print("load model.",end='')
            DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
            MODEL_FILE_NAME = DIRECTORY_NAME + 'qiita08_r2d2_image_lstm.h5_model.h5'
            print(".",end='')
            self.model = load_model(MODEL_FILE_NAME)
            print(".",end='')
            self.model.summary()
            print("complete",end='\n')

            #--------version check--------
            print(keras.__version__) 
            print(tf.__version__)

            self.env = Environment()

            #--------predict start--------
            for i in range(MAX_EPISODES):
                selectedAction = 0
                reward = 0
                episode = i+1
                
                #print("Start episode," + str(episode),end='\n')
                
                # Reset flags and Get initial position
                currentState = self.env.initialize()
                print('Start Episode %d : x %d : y %d' % (episode, x, y),end='\n')

                #print("Init env",end='\n')

                # currentState[0:14] / state[2:14]
                # state = self.env.reshaped_sano_NNinput()
                #print("update Deg (initial),X=," + str(currentState[0]) + ",Y=," + str(currentState[1]),end='\n')

                sensorData = self.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
                #print("recv=," + str(sensorData), end='\n')

                self.env.set_currentState(sensorData)
                NN_input = self.env.reshaped_sano_NNinput()
                #NN_input = self.env.get_NNInput()
                #print("NN_Input(initial),=," + str(NN_input),end='\n')


                for i in range(MAX_STEPS):
                    sensorData = ''

                    #-----------predict------------
                    NN_output = self.model.predict(NN_input)[0]

                    #print(str(NN_output),end='\n')
                    selectedAction = np.argmax(NN_output)

                    #print("selectedAction,actNum=," + str(selectedAction),end='\n')

                    currentState, reward, done, _ = self.env.update_deg_and_check(selectedAction)
                    #print("updateDeg,X=," + str(currentState[0]) + ",Y=," + str(currentState[1]),end='\n')

                    print('     Episode %d : steps %d : x %d : y %d : action %d reward %d' % (episode, step , currentState[0], currentState[1], selectedAction, reward),end='\n')

                    if done:
                        #if reward < 0:
                            #print("out of range / not over Theashold",end='\n')
                        #else:
                            #print("Complete",end='\n')
                        break

                    #-------------step---------------
                    sensorData = self.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
                    #print("send," + str(currentState[0]) + "," + str(currentState[1]) + "recv=," + str(sensorData), end='\n')

                    currentState = self.env.set_diffState(sensorData)
                    NN_input = self.env.reshaped_sano_NNinput()
                    #print("NN_Input,=," + str(NN_input),end='\n')

                print('End Episode %d : steps %d : x %d : y %d : action %d reward %d' % (episode, step , currentState[0], currentState[1], selectedAction, reward),end='\n')

        except KeyboardInterrupt:
            self.ras.disconnect(self.ras.sock)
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

#start mein
print(keras.__version__) 
print(tf.__version__)

mclass = Main()
mclass.start()


#installing matplotlib https://hack-le.com/rpipython3-stretch/
#command:sudo apt install python3-matplotlib python3-numpy 
# uninstall mock


pi@raspberrypi:~/blue_program/Himawari $ sudo pip3 uninstall tensorflow
Uninstalling tensorflow-1.4.1:
  Would remove:
    /usr/local/bin/saved_model_cli
    /usr/local/bin/tensorboard
    /usr/local/lib/python3.5/dist-packages/external/*
    /usr/local/lib/python3.5/dist-packages/tensorflow-1.4.1.dist-info/*
    /usr/local/lib/python3.5/dist-packages/tensorflow/*
Proceed (y/n)? y
  Successfully uninstalled tensorflow-1.4.1

Traceback (most recent call last):
  File "0723_raspi_utf8.py", line 534, in <module>
    mclass.start()
  File "0723_raspi_utf8.py", line 87, in start
    self.ai_sano_Mode()
  File "0723_raspi_utf8.py", line 231, in ai_sano_Mode
    sensorData = self.set_degree_and_get_sensor(currentState[0], currentState[1], GPIO_PIN_PREDICT)                              
  File "0723_raspi_utf8.py", line 114, in set_degree_and_get_sensor
    data = self.get_sensor_data(GPIO_PIN_PREDICT)
  File "0723_raspi_utf8.py", line 98, in get_sensor_data
    rawdata += self.ras.sock.recv(RECV_SIZE)
TypeError: Can't convert 'bytes' object to str implicitly


sudo apt install libatlas-base-dev
sudo python3 -m pip install pybluez

sudo python3 -m pip install h5py
sudo apt-get install libhdf5-serial-dev


keras->2.2.4
tensorflow->1.14.0