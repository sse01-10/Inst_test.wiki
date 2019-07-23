#!/usr/bin/env python
# -*- coding: utf-8 -*-
from __future__ import print_function

from Simulator.envi_v4 import bias
from Simulator.loadData import load
import os
import numpy as np
import tensorflow as tf
import keras
from keras.optimizers import Adam
from keras import backend as K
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
            self,ai_sano_Mode()
        elif args[1] == MODE_DEBUG:
            print("Selected debug mode", end='\n')
            self.debugMode()
        else:
            print("Invalid args", end='\n')

    def get_sensor_data(self, pinNum):
        rawdata = ''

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


    def ai_sano_Mode(self):
        MAX_EPISODES = 5
        MAX_STEPS = 200

        try:
            #--------load model--------
            print("load model.",end='')
            DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
            MODEL_FILE_NAME = DIRECTORY_NAME + 'qiita08_r2d2_image_lstm.h5_model.h5'
            self.model = load_model(MODEL_FILE_NAME)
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
mclass = Main()
mclass.start()


#installing matplotlib https://hack-le.com/rpipython3-stretch/
#command:sudo apt install python3-matplotlib python3-numpy 
# uninstall mock


#include <SoftwareSerial.h>
#include <VarSpeedServo.h>

//まずはランダム動作でも、動く仕組みを作る

VarSpeedServo actuatorX;
VarSpeedServo actuatorY;

#define	DEBUG 0	//1:debug mode

#define SERVO_STEP  10  //DEG
#define STABILIZATION_TIME 1800  //ms
#define SEQUENCE_INTERVAL  1000  //ms
#define ADC_AVERAGING_POINTS  5.00000f
#define ADC_CHANNEL 5
#define ADC_VOLTS 5.00000f
#define ADC_RESOLUTION  1023.00000f

#define ERROR_FLOAT -1.0f
#define ERROR_INT -1

int adcArray[] = {0,1,2,3,4};

enum STATE
{
  STATE_IDLE = 0,
  STATE_MANUAL_RUNNING = 1,
  STATE_AUTO_RUNNING = 2,
  STATE_TEST = 3,
};

STATE currentState = STATE_IDLE;
char* command;

void setup()
{// put your setup code here, to run once:
   // for debug
  Serial.begin(BAUDRATE_DEBUG);
  
  Serial.print("Initialize.");
  
  actuatorX.attach(11,544,2600);
  actuatorY.attach(10);//,544,2600);
  Serial.print(".");

  actuatorX.write(0,60,true);
  actuatorY.write(50,60,true);
  Serial.print(".");

  delay(1000);
  actuatorX.detach();
  actuatorY.detach();
  Serial.print(".");
  
  BLESerial_Init();
 
  Serial.println(" complete!!");
}

void loop()
{
  // put your main code here, to run repeatedly:
  switch(currentState)
  {
    case STATE_IDLE:
      Command_Idle();
    break;
    
    case STATE_AUTO_RUNNING:
      Serial.println("Start Auto Run Mode");
      Command_AutoRun();
    break;

    //for debug
    case STATE_MANUAL_RUNNING:
      Serial.println("Start Manual Run Mode");
      Command_ManualRun();
    break;

    //for debug
    case STATE_TEST:
      Serial.println("Start Test Run Mode");
      Command_Test();
    break;
  }
  
  delay(SEQUENCE_INTERVAL);
}

void Command_Idle()
{
  String s = BLESerial_Read();
  char* rCommand = s.c_str();
  String c;
  
  //空データは無視するため
  if(rCommand[0] != '\0')
  {
    if(rCommand[INDEX_STATE] == '1')
    {
      currentState = STATE_MANUAL_RUNNING;
    }
    else if(rCommand[INDEX_STATE] == '2')
    {
      currentState = STATE_AUTO_RUNNING;     
    }
    else if(rCommand[INDEX_STATE] == '3')
    {
      currentState = STATE_TEST;
    }
    
    command = rCommand;
    c = rCommand;
    Serial.print("Recv Command : ");
    Serial.println(c);
  }
}


void Command_AutoRun()
{
  for(int degX = 0; degX < 150; degX +=SERVO_STEP)
  {
#if DEBUG
    Serial.print("Write degX = ");
	Serial.println(degX);
#endif

    actuatorX.attach(11,544,2600);
    if(degX == 0)
    {
      actuatorX.write(50,60,true);
    }
    actuatorX.write(degX,60,true);
    delay(STABILIZATION_TIME);
    actuatorX.detach();
    
    for(int degY = 50; degY < 130; degY +=SERVO_STEP)
    {
#if DEBUG
		Serial.print("Write degY = ");
		Serial.println(degY);
#endif

      actuatorY.attach(10);//,544,2600);

      actuatorY.write(degY,60,true);
      delay(STABILIZATION_TIME);
      actuatorY.detach();
      String s = BLESerial_Read();
      char* rCommand = s.c_str();
      if(rCommand[0] == 'c')
      {
        currentState = STATE_IDLE;
        Serial.println("Cancel");
        return;
      }
      
      String responseWord = GetADCValue();
      String header = String(degX) + "," + String(degY) + ",";
      
      Serial.print("response : ");
      Serial.println(header + responseWord);
      
      BLESerial_Write(header + responseWord);
    }
  }
}

//max search
//maxの時の角度を設定し、再度値を取得する
//返送は角度と、値
void Command_MaxSearch()
{
	int maxADC = 0;
	int maxdegX, maxdegY;

	for (int degX = 0; degX < 150; degX += SERVO_STEP)
	{
#if DEBUG
		Serial.print("Write degX = ");
		Serial.println(degX);
#endif

		actuatorX.attach(11, 544, 2600);
		if (degX == 0)
		{
			actuatorX.write(50, 60, true);
		}
		actuatorX.write(degX, 60, true);
		delay(STABILIZATION_TIME);
		actuatorX.detach();

		for (int degY = 50; degY < 130; degY += SERVO_STEP)
		{
#if DEBUG
			Serial.print("Write degY = ");
			Serial.println(degY);
#endif

			actuatorY.attach(10);

			actuatorY.write(degY, 60, true);
			delay(STABILIZATION_TIME);
			actuatorY.detach();

			//定期的に読むのがNGの可能性がある
			String s = BLESerial_Read();
			char* rCommand = s.c_str();
			if (rCommand[0] == 'c')
			{
				currentState = STATE_IDLE;
				Serial.println("Cancel");
				return;
			}

			int tmp = GetADCValue_atChannel(ADC_CHANNEL-1);
			if (tmp > maxADC)
			{
				maxADC = tmp;
				maxdegX = degX;
				maxdegY = degY;
			}
		}

		actuatorX.write(maxdegX, 60, true);
		delay(STABILIZATION_TIME);
		actuatorX.detach();

		actuatorY.write(maxdegY, 60, true);
		delay(STABILIZATION_TIME);
		actuatorY.detach();

		String responseWord = GetADCValue();

		String header = String(maxdegX) + "," + String(maxdegY) + ",";

		Serial.print("Max ADC degX=");
		Serial.print(maxdegX);
		Serial.print(": degY=");
		Serial.println(maxdegY);

		Serial.println(header + responseWord);

		//fomat : x,y,adc[max]
		BLESerial_Write(header + responseWord);
	}
}

int GetADCValue_atChannel(int channel)
{
	int adc = 0;

	for (int cnt = 0; cnt < ADC_AVERAGING_POINTS; cnt++)
	{
		adc = analogRead(adcArray[iCh]);
		
	}

	return adc;
}

String GetADCValue()
{
  int adc = 0;
  int adc_sum = 0;
  String responseWord;
  String sTmp;

  for(int iCh = 0; iCh < ADC_CHANNEL; iCh++)
  {   
    for(int cnt = 0; cnt < ADC_AVERAGING_POINTS; cnt++)
    {
      adc = analogRead(adcArray[iCh]);
	  
    }

	adc_sum += adc

	//平均すると桁落ちするためADC積算値をそのまま出力するように変更
    sTmp = adc;//((adc/ADC_AVERAGING_POINTS) * ADC_VOLTS / ADC_RESOLUTION);
#if DEBUG
    Serial.print("Ch(ADC)[");
    Serial.print(iCh);
    Serial.print("] : value =");
    Serial.println(sTmp);
#endif
    responseWord += sTmp;
    if(iCh != ADC_CHANNEL-1)
    {
      responseWord += ",";
    }

	//before teacher
	if (iCh == ADC_CHANNEL - 2)
	{
		responseWord += adc_sum;
		responseWord += ",";
	}
  }
  
  return responseWord;
}



/*--------------------*/
/*      Utility       */
/*--------------------*/
float StringToFloat(String s)
{
  float result;
  char *ErrPtr;
  
  if(s=="") return ERROR_FLOAT;
  result=strtod(s.c_str(),&ErrPtr);
  if(*ErrPtr=='\0') {
    return result;
  } else {
    return ERROR_FLOAT;
  }
}

//vectorがある場合
#include <vector>

std::vector<std::string> split(char* chr, int size, char del) {
	std::vector<std::string> result;
	std::string subStr;

	for (int i = 0; i < size; i++) {
		if (chr[i] == del) {
			result.push_back(subStr);
			subStr.clear();
		}
		else {
			subStr += chr[i];
		}
	}

	result.push_back(subStr);
	return result;
}
/*　使用方法
	char del = ',';
	for (const auto subStr : split(chr, sizeof(chr), del)) {
		std::cout << subStr << '\n';
	}
*/

#define SIZE_INDEX  4

//vectorが無い場合
bool split_no_vector(char* chr, int size, char del, std::string retVal[SIZE_INDEX]) {
	std::string subStr;
	int index = 0;

	//delを0xXXの形式で比較する必要ある可能性

	for (int i = 0; i < size; i++) {
		if (chr[i] == del) {
			if (index >= SIZE_INDEX)
			{
				return false;
			}

			retVal[index++] = subStr;
			subStr.clear();
		}
		else {
			subStr += chr[i];
		}
	}

	//最後の要素はここで。
	if (index >= SIZE_INDEX)
	{
		return false;
	}

	retVal[index] = subStr;
	return true;
}
/*  使用方法
		//vector未使用時
		std::string s_list[3];
		bool isComplete = split_no_vector(chr, sizeof(chr), del, s_list);
		if (isComplete == false)
		{
			std::cout << "out of range error" << std::endl;
		}
		else
		{
			for (int i = 0; i < 3; i++)
			{
				std::cout << s_list[i] << std::endl;
			}
		}
*/

#define DIRECTION_X 'X'
#define DIRECTION_Y 'Y'
#define DIRECTION_XY 'XY'
#define	DIRECTION_ALL 'A'
#define INDEX_STATE 0
#define INDEX_DIRECTION 1
#define INDEX_CONTROL_VALUE_X 2
#define INDEX_CONTROL_VALUE_Y 3
#define BAUDRATE_DEBUG  9600

/*------------------------*/
/*  debug → 実運用       */
/*------------------------*/
void Command_ManualRun()
{
	String s_list[SIZE_INDEX];
	char splitter = ',';
	split_no_vector(commands, sizeof(commands), splitter, s_list);

	if (commands[1] == DIRECTION_X)
	{
		Serial.print("Write degX = ");
		float fdeg = StringToFloat(commands[2]);
		Serial.println(fdeg);
		actuatorX.write(fdeg, 30, true);
	}
	else if (commands[1] == DIRECTION_Y)
	{
		Serial.print("Write degY = ");
		float fdeg = StringToFloat(commands[2]);
		Serial.println(fdeg);
		//req. conversion degToPulse
		actuatorY.write(fdeg, 30, true);
	}
	else if (commands[1] == DIRECTION_XY)
	{
		//バッファに１つまでしか入れていない。
		//相対角度か絶対角度か。
		float fdegX = StringToFloat(commands[2]);
		float fdegY = StringToFloat(commands[3]);
		Serial.print("Write degX = ");
		Serial.print(fdegX);
		Serial.print(", Write degY = ");
		Serial.println(fdegY);

		//閾値を判定して、OKなら出力する。
		if (fdegX >= 0 && fdegX < 150)
		{
			actuatorX.write(fdegX, 30, true);
		}
		
		if(fdegY >= 50 && fdegY < 130)
		{
			actuatorY.write(fdegY, 30, true);
		}
	}
	else if (commands[1] == DIRECTION_ALL)
	{
		Serial.print("Request Max Search");
		Command_MaxSearch();
	}
	else
	{
		Serial.print("requenst Error:");
		Serial.println(directions);
	}

	delay(STABILIZATION_TIME);

	String responseWord = GetADCValue();

	BLESerial_Write(responseWord);

	currentState = STATE_IDLE;
}

# if 0
void Command_ManualRun()
{
  char directions = command[INDEX_DIRECTION];
  String sdeg = &command[INDEX_CONTROL_VALUE];
  float fdeg = StringToFloat(sdeg);

  if(directions == DIRECTION_X)
  {
    Serial.print("Write degX = ");
    Serial.println(fdeg);
    actuatorX.write(fdeg,30,true);
  }
  else if(directions == DIRECTION_Y)
  {
    Serial.print("Write degY = ");
    Serial.println(fdeg);
    //req. conversion degToPulse
    actuatorY.write(fdeg,30,true);
  }
  else if (directions == DIRECTION_XY)
  {//バッファに１つまでしか入れていない。
	String sdeg = &command[INDEX_CONTROL_VALUE];
	float fdeg = StringToFloat(sdeg);

	Serial.print("Write degX = ");
	Serial.print(fdeg);
	Serial.print(", Write degY = ");
	Serial.println(fdeg);
  }
  else
  {
    Serial.print("requenst Error:");
    Serial.println(directions);
  }

  delay(STABILIZATION_TIME);
  
  String responseWord = GetADCValue();

  BLESerial_Write(responseWord);

  currentState = STATE_IDLE;
}
#endif

void Command_Test()
{
  Serial.println("Write degX = 0");
  Serial.println("Write degY = 0");
  actuatorX.write(0,30,true);
  actuatorY.write(0,30,true);
  delay(2000);

  Serial.println("Write degX = 180");
  Serial.println("Write degY = 180");
  actuatorX.write(180,30,true);
  actuatorY.write(90,30,true);
  delay(2000);
 
  currentState = STATE_IDLE;
}

main--------------------------------


#include <SoftwareSerial.h>
SoftwareSerial BLEtoSerial(2, 3); // RX, TX

#define BAUDRATE_BLE  115200  

void BLESerial_Init()
{
  BLEtoSerial.begin(BAUDRATE_BLE);
}

String BLESerial_Read()
{
  String recvData = "";
  String abc = "";
  
  BLEtoSerial.listen();

  while(BLEtoSerial.available() > 0)
  {
    char rTmp = BLEtoSerial.read();
    recvData += rTmp;
  }

  return recvData;
}

void BLESerial_Write(String wword)
{
  BLEtoSerial.listen();

  delay(10);
  
  BLEtoSerial.println(wword);
}


--ble



--py mix
# -*- coding: utf-8 -*-
# Main.py
from __future__ import print_function

from RN42 import RN42
from time import sleep
import RPi.GPIO as GPIO
import sys
import time
import datetime
from venv import bias

class QN :
	DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
	MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'
	WEIGHT_PAHT = 'Output\weight'

	def loadModel(self) :
	model = load_model(MODEL_FILE_NAME)
	return model

	def build_network(self) :

	l_input = Input(shape = (1, 4, 12))
	#reshapeする
	fltn = Dense(128, activation = 'relu', name = "in_")(l_input)
	v = Dense(128, activation = 'relu', name = "dense_v1_")(fltn)
	v = Dense(1, name = "dense_v2_")(v)
	adv = Dense(128, activation = 'relu', name = "dense_adv1_")(fltn)
	adv = Dense(self.num_actions, name = "dense_adv2_")(adv)
	y = concatenate([v, adv])
	l_output = Lambda(lambda a : K.expand_dims(a[:, 0], -1) + a[:, 1 : ] - tf.stop_gradient(K.mean(a[:, 1 : ], keepdims = True)), output_shape = (self.num_actions, ))(y)
	print(l_output)
	model = Model(input = l_input, output = l_output)

	s = tf.placeholder(tf.float32, [None, 4, 12])
	q_values = model(s)


	#model_checpoint = ModelCheckpoint(
		#            filepath = ai_lib.MODEL_FILE_NAME,
		#            monitor = 'val_loss',
		#            verbose = 0,
		#            save_best_only = True,
		#            save_weights_only = False,
		#            mode = 'auto')



	return s, q_values, model



	class Utility :
	self.state_size = 12
	self.state_length = 4

	def preprocess(self, observation) :
	#最新版に合わせること
	return np.reshape(observation, (1, self.state_size))

	def get_initial_state(self, observation) :
	#最新版に合わせること
	state = [observation for _ in range(self.state_length)]

	return np.stack(state, axis = 0)



	class Main :
#""" Main Class """
	GPIO_PIN_COLLECT = 27
	GPIO_POUT_LED = 28
	GPIO_PIN_PREDICT = 29
	GPIO.setmode(GPIO.BCM)
	GPIO.setup(GPIO_PIN_COLLECT, GPIO.IN)
	#0610追加pinの対応関係を調査!!
	GPIO.setup(GPIO_PIN_PREDICT, GPIO.IN)
	GPIO.setup(GPIO_POUT_LED, GPIO.OUT)

	#エッジ検出ができる（ローエネルギー）
	#GPIO.wait_for_edge(18, GPIO.RISING)

	#エッジ検出時のイベント処理ができる
	#イベントの登録その1
	#GPIO.add_event_detect(18, GPIO.RISING)
	#イベントの登録その2(別スレッドでコールバック関数を処理できる
		#GPIO.add_event_detect([チャンネル], [検出したいエッジ], callback = [コールバック関数名])
#
		#イベントの検出
#if GPIO.event_detected(18):
		#エッジ検出イベント発生
#else:
		#エッジ検出イベント未発生

		# Setting & Connect
		ras = RN42("ras", "00:06:66:8C:D5:EA", 1)
		ras.connectBluetooth(ras.bdAddr, ras.port)

		print("Entering main loop now", end = '\n')

		#必要事項
		#1.通信の確立
		#2.モードの切り替え
		#  HIGHにするIOポートを切り替えることで実現する予定
		#  2.1.データ収集(GPIO27)
#  ==>現状で可能
		#  2.2.データ識別(GPIO29 ? ? )
#  ==>新規で追加

		#識別(実運用)流れ
#(R側のみの記述)
		#1.ENVリセット
		#2.リセットで得た初期角度をAに指令
		#3.Aから初期状態を受け取る
		#while (True) :
		#   4.状態をQに入力し、出力act[0 - 4]を受け取る
		#   5.受け取った状態から最大のものを選択
		#   If Max(act) == STOP:
#       break
#   6.現在の角度を計算しAに指令
#   7.Aから更新された状態を受け取る
#

#終了判定止まったら終了にする
#act[0 - 4]から最大値を算出するところ
#現在の角度とMax(act)を計算するところ
#終了判定するところ

def get_data(self, pinNum) :
	while 1 :
		if GPIO.input(pinNum) == GPIO.LOW :
			#stop program
			break

			data += ras.sock.recv(1024)

			if data.find('\n') > 0:
break

time.sleep(0.2)

return data

def collect_data(self) :
	#start program
	ras.sock.send("2")
	print("start continus", end = '\n')
	time.sleep(2)

	while 1:
if GPIO.input(GPIO_PIN_COLLECT) == GPIO.LOW :
	print("stop", end = '\n')
	ras.sock.send("c")
	time.sleep(3)
	tmp = ras.sock.recv(1024)
	break


	data = self.get_data(GPIO_PIN_COLLECT)

	print(data, end = "")
	data = ''


	#開始したらLow、完了時はHIGH
	#ピンを分けて、sucsess　と　failedで分けたい
	def randomwl(self) :
	GPIO.output(GPIO_POUT_LED, GPIO.LOW)
	utility = Utility()

	dummy = bias()
	self.env = dummy.make(tData, vData, args.env_name)
	print("Create env", end = '\n')

	#ランダムにx, yが選択される
	self.currentX, self.currentY = self.env.reset()
	print("X=," + str(self.currentX) + ",Y=," + str(self.currentY), end = '\n')

	#Manual = COMMAND_3だと仮定する
	ras.sock.send("3," + str(self.currentX) + "," + str(self, currentY), end = '\n')

	#周期性を持たせるため
	sleep(2)

#
#(1,4,12)の型に変換する必要がある
	#最新版を見ながら作りこむ必要がある
#


	state = self.get_data(GPIO_PIN_PREDICT)

	NN_input = self.env.reshape_state(self, state)
	# stateを4つコピーする
	preprocessed_NN_input = utility.get_initial_state(NN_input)


	while 1:
ras.sock.send("1,XY," + str(self.currentX) + "," + str(self, currentY))
#文字数カウントの場合は下記
#ras.sock.send("1XY," + str(self.currentX) + "," + str(self, currentY))

#周期性を持たせるため
sleep(2)

state = self.get_data(GPIO_PIN_PREDICT)

#NN_inputのために現在値から差分を計算する
NN_input = self.env.reshape_state(self, state)

preprocessed_NN_input = utility.preprocess(NN_input)

#NN_output = self.model.predict(feed_dict = { self.s: [np.float32(preprocessed_NN_input)] })
#print(NN_output, end = '\n')

#selectedAction = np.argmax(NN_output)
selectedAction = random.randint(0, 5)

#action = np.argmax(self.q_values.eval(feed_dict = { self.s: [np.float32(state)] }))

#ここで欲しいのはNN_output選択時の次のx, y(範囲外でないか、なども確認)
self.currentX, self.currentY, self.reward, self.done = self.env.step(selectedAction)
print("X=," + str(self.currentX) + ",Y=," + str(self.currentY), end = '\n')

if self.done:
#終わり
if reward < 0:
print("out of range", end = '\n')
else:
print("Complete", end = '\n')

GPIO.output(GPIO_POUT_LED, GPIO.HIGH)
break





def predict(self) :
	qn = QN()
	#self.s, self.q_values, self.q_network = qn.build_network()
	self.model = qn.loadModel()
	print("load model", end = '\n')

	#loadModel(with weight)

	utility = Utility()

	dummy = bias()
	self.env = dummy.make(tData, vData, args.env_name)
	print("Create env", end = '\n')

	#ランダムにx, yが選択される
	self.currentX, self.currentY = self.env.reset()
	print("X=," + str(self.currentX) + ",Y=," + str(self.currentY), end = '\n')

	#Manual = COMMAND_3だと仮定する
	ras.sock.send("3," + str(self.currentX) + "," + str(self, currentY), end = '\n')

	#周期性を持たせるため
	sleep(2)

#
#(1,4,12)の型に変換する必要がある
	#最新版を見ながら作りこむ必要がある
#


	state = self.get_data(GPIO_PIN_PREDICT)

	NN_input = self.env.reshape_state(self, state)
	# stateを4つコピーする
	preprocessed_NN_input = utility.get_initial_state(NN_input)


	while 1:
ras.sock.send("1,XY" + str(self.currentX) + "," + str(self, currentY))

#周期性を持たせるため
sleep(2)

state = self.get_data(GPIO_PIN_PREDICT)

#NN_inputのために現在値から差分を計算する
NN_input = self.env.reshape_state(self, state)

preprocessed_NN_input = utility.preprocess(NN_input)

NN_output = self.model.predict(feed_dict = { self.s: [np.float32(preprocessed_NN_input)] })
print(NN_output, end = '\n')

selectedAction = np.argmax(NN_output)

#action = np.argmax(self.q_values.eval(feed_dict = { self.s: [np.float32(state)] }))

#ここで欲しいのはNN_output選択時の次のx, y(範囲外でないか、なども確認)
self.currentX, self.currentY, self.reward, self.done = self.env.step(selectedAction)
print("X=," + str(self.currentX) + ",Y=," + str(self.currentY), end = '\n')

if self.done:
#終わり
if reward < 0:
print("out of range", end = '\n')
else:
print("Complete", end = '\n')

#できるかどうか
GPIO.output(GPIO_POUT_LED) # highかlowにしたい
break

#Main loop
while 1:

data = ''
try :
	#Alexaからnode - RED経由でIOがリモートコントロールされる
	if GPIO.input(GPIO_PIN_COLLECT) == GPIO.HIGH:
self.collect_data()

elif GPIO.input(GPIO_PIN_PREDICT) == GPIO.HIGH :
	#うまく動いたら
	#self.predict()
	self.randomwl();

except KeyboardInterrupt :
print("Key Interrupt")
ras.disconnect(ras.sock)

-------------------- -

# -*- coding: utf-8 -*-
# Main.py
from __future__ import print_function

from RN42 import RN42
from time import sleep
import RPi.GPIO as GPIO
import sys
import time
import datetime

class Main :
#""" Main Class """
	GPIO.setmode(GPIO.BCM)
	#GPIO.setup(4, GPIO.OUT)
	GPIO.setup(27, GPIO.IN)

	while 1:
data = ''
try :
	if GPIO.input(27) == GPIO.HIGH :
		print("High state")
		#break
	else :
		print("low state")
		time.sleep(1)

		except KeyboardInterrupt :
GPIO.cleanup()
ras.disconnect(ras.sock)


