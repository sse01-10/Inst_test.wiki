#include <SoftwareSerial.h>
#include <VarSpeedServo.h>

VarSpeedServo actuatorX;
VarSpeedServo actuatorY;

#define SERVO_STEP  10  //DEG
#define STABILIZATION_TIME 1800  //ms
#define ADC_AVERAGING_POINTS  5.00000f
#define ADC_CHANNEL 5
#define ADC_VOLTS 5.00000f
#define ADC_RESOLUTION  1023.00000f

#define ERROR_FLOAT -1.0f
#define ERROR_INT -1

int adcArray[] = {0,1,2,3,4};

//for debug
#define  DIRECTION_X 'X'
#define DIRECTION_Y 'Y'
#define INDEX_STATE 0
#define INDEX_DIRECTION 2
#define INDEX_CONTROL_VALUE 4
#define BAUDRATE_DEBUG  9600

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
{
   // for debug
  Serial.begin(BAUDRATE_DEBUG);
  
  Serial.print("Initialize.");
  // put your setup code here, to run once:
  actuatorX.attach(11,544,2600);
  actuatorY.attach(10);//,544,2600);

  actuatorX.write(0,60,true);
  actuatorY.write(50,60,true);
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
      Serial.println("Auto Run Mode");
      Command_AutoRun();
    break;

    //for debug
    case STATE_MANUAL_RUNNING:
      Serial.println("Manual Run Mode");
      Command_ManualRun();
    break;

    //for debug
    case STATE_TEST:
      Serial.println("Test Run Mode");
      Command_Test();
    break;
  }
  
  delay(STABILIZATION_TIME);
}

void Command_Idle()
{
  String s = BLESerial_Read();
  char* rCommand = s.c_str();
  String c;
  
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
    //Serial.print("Write degX = ");
    //Serial.println(degX);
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
      //Serial.print("Write degY = ");
      //Serial.println(degY);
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
    
    sTmp = adc;//((adc/ADC_AVERAGING_POINTS) * ADC_VOLTS / ADC_RESOLUTION);
    //Serial.print("Ch(ADC)[");
    //Serial.print(iCh);
    //Serial.print("] : value =");
    //Serial.println(sTmp);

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

/*------------------------*/
/*        debug           */
/*------------------------*/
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
  else
  {
    Serial.print("requenst Error:");
    Serial.println(directions);
  }

  delay(1000);
  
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
