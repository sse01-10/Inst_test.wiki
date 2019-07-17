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

    time.sleep(2)
    print("Entering main loop now",end='\n')
    retryCount = 0
    
    while 1:
        data = ''
        retryCount = 0
        
        while 1:
            try:
                ras.sock.send("1,XY," + str(80) + "," + str(70))
                time.sleep(4)
                
                while 1:
                    data += ras.sock.recv(1024)
                    print(data, end='\n')
                    if data.find('\n') > 0:                           
                        break                       
                    time.sleep(0.5)
                           
                print(data, end="")
                
                time.sleep(1)

                if data != "retry":
                    retryCount += 1
                    print("retry part:" + str(retryCount), end='\n')
                else:
                    data = ''
                    break
                                    
            except KeyboardInterrupt:
                ras.disconnect(ras.sock)

---------------------------------

# -*- coding: utf-8 -*-
# RN42.py
from time import sleep
import sys
import bluetooth

class RN42:
    def __init__(self, name, addr, num):
        """ Arduino with RN42"""
        self.__name = name     #Set Name
        self.__bdAddr = addr   #the address form the Arduino RN42
        self.__port = num      #Connect Port (RaspberryPi  to Arduino)
        self.__sock = bluetooth.BluetoothSocket(bluetooth.RFCOMM) #config

    @property
    def name(self):
        pass
    @name.getter
    def name(self):
        return self.__name
    @name.setter
    def name(self,name):
        self.__name = name

    @property
    def bdAddr(self):
        pass
    @bdAddr.getter
    def bdAddr(self):
        return self.__bdAddr
    @bdAddr.setter
    def bdAddr(self,value):
        self.__bdAddr = value
        return

    @property
    def port(self):
        pass
    @port.getter
    def port(self):
        return self.__port
    @port.setter
    def port(self,value):
        self.__port = value
        return

    @property
    def sock(self):
        pass
    @sock.getter
    def sock(self):
        return self.__sock
    @sock.setter
    def sock(self, value):
        self.__sock = value
    def reConnect(self, addr, num):
        self.__bdAddr = addr   #the address form the Arduino RN42
        self.__port = num      #Connect Port (RaspberryPi  to Arduino)
        self.__sock = bluetooth.BluetoothSocket(bluetooth.RFCOMM) #config

    def connectBluetooth(self, bdAddr, port):
        while(1):
            try:
                print self.__name + " : Connect......"
                self.__sock.connect((bdAddr,port))
                sleep(2)
                print self.__name + " : Successful Connected!!!"
                break
            except bluetooth.BluetoothError :
                print self.name + " : connecting failed"
                print "try connecting"
                self.reConnect(bdAddr, port)
                sleep(0.5)
            except KeyboardInterrupt:
                break

    def disConnect(self,sock):
        sock.close() 
--------------------------------

#include <SoftwareSerial.h>
#include <VarSpeedServo.h>

//縺ｾ縺壹�ｯ繝ｩ繝ｳ繝�繝�蜍穂ｽ懊〒繧ゅ�∝虚縺丈ｻ慕ｵ�縺ｿ繧剃ｽ懊ｋ

VarSpeedServo actuatorX;
VarSpeedServo actuatorY;

#define  DEBUG 0 //1:debug mode

#define SERVO_STEP  10  //DEG
#define STABILIZATION_TIME 1800  //ms
#define SEQUENCE_INTERVAL  1000  //ms
#define ADC_AVERAGING_POINTS  5.00000f
#define ADC_CHANNEL 5
#define ADC_VOLTS 5.00000f
#define ADC_RESOLUTION  1023.00000f

#define ERROR_FLOAT -1.0f
#define ERROR_INT -1

#define DIRECTION_X 'X'
#define DIRECTION_Y 'Y'
#define DIRECTION_XY 'XY'
#define INDEX_STATE 0
#define INDEX_DIRECTION 1
#define INDEX_CONTROL_VALUE_X 2
#define INDEX_CONTROL_VALUE_Y 3
#define BAUDRATE_DEBUG  9600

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
String str_cmd;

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
  str_cmd = BLESerial_Read();
  char* rCommand = str_cmd.c_str();
  String c;
  
  //遨ｺ繝�繝ｼ繧ｿ縺ｯ辟｡隕悶☆繧九◆繧�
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

String GetADCValue()
{
  int adc = 0;
  String responseWord;
  String sTmp;
  
  for(int iCh = 0; iCh < ADC_CHANNEL; iCh++)
  {   
    for(int cnt = 0; cnt < ADC_AVERAGING_POINTS; cnt++)
    {
      adc = analogRead(adcArray[iCh]);
    }
    
  //蟷ｳ蝮�縺吶ｋ縺ｨ譯∬誠縺｡縺吶ｋ縺溘ａADC遨咲ｮ怜�､繧偵◎縺ｮ縺ｾ縺ｾ蜃ｺ蜉帙☆繧九ｈ縺�縺ｫ螟画峩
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

#define SIZE_INDEX  4

//vector縺檎┌縺�蝣ｴ蜷�
bool split_no_vector(char* chr, int str_size, char del, String retVal[SIZE_INDEX]) {
  String subStr;
  int index = 0;

  for (int i = 0; i < str_size; i++) {
    //del縺ｯ1byte螟画鋤縺悟ｿ�隕√°繧ゅ��
    //Serial.println(command[i]);
    if (command[i] == del) {
      
      if (index >= SIZE_INDEX)
      {
        return false;
      }

      retVal[index++] = subStr;
      //Serial.println(subStr);
      subStr = "";
    }
    else {
      subStr += command[i];
    }
  }

  //譛�蠕後�ｮ隕∫ｴ�縺ｯ縺薙％縺ｧ縲�
  if (index >= SIZE_INDEX)
  {
    return false;
  }

  retVal[index] = subStr;
  return true;
}
/*  菴ｿ逕ｨ譁ｹ豕�
    //vector譛ｪ菴ｿ逕ｨ譎�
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


/*------------------------*/
/*  debug 竊� 螳滄°逕ｨ       */
/*------------------------*/
void Command_ManualRun()
{
  String s_list[SIZE_INDEX];
  char splitter = ',';
  String str = str_cmd;
  char* cstr = new char[str.length() + 1]; // 繝｡繝｢繝ｪ遒ｺ菫�
  cstr = &str[0];
  
  split_no_vector(cstr, str.length(), splitter, s_list);

  if (s_list[1] == DIRECTION_X)
  {
    Serial.print("Write degX = ");
    float fdeg = StringToFloat(s_list[2]);
    Serial.println(fdeg);
    actuatorX.write(fdeg, 30, true);
  }
  else if (s_list[1] == DIRECTION_Y)
  {
    Serial.print("Write degY = ");
    float fdeg = StringToFloat(s_list[2]);
    Serial.println(fdeg);
    //req. conversion degToPulse
    actuatorY.write(fdeg, 30, true);
  }
  else if (s_list[1] == DIRECTION_XY)
  {//繝舌ャ繝輔ぃ縺ｫ�ｼ代▽縺ｾ縺ｧ縺励°蜈･繧後※縺�縺ｪ縺�縲�
    float fdegX = StringToFloat(s_list[2]);
    float fdegY = StringToFloat(s_list[3]);
    Serial.print("Write degX = ");
    Serial.print(fdegX);
    Serial.print(", Write degY = ");
    Serial.println(fdegY);
  }
  else
  {
    Serial.print("requenst Error:");
    //Serial.println(s_list[0] + "," + s_list[1] + "," + s_list[2] + "," + s_list[3]);
    BLESerial_Write("retry");
  }

  delay(STABILIZATION_TIME);

  String responseWord = GetADCValue();

  BLESerial_Write(responseWord);

  currentState = STATE_IDLE;
}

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
