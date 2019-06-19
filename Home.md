#include <SoftwareSerial.h>
#include <VarSpeedServo.h>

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

//vectorが無い場合
bool split_no_vector(char* chr, int size, char del, std::string retVal[3]) {
	std::string subStr;
	int index = 0;

	for (int i = 0; i < size; i++) {
		if (chr[i] == del) {
			if (index >= 3)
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
	if (index >= 3)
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
	String s_list[4] = ;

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
	{//バッファに１つまでしか入れていない。
		float fdegX = StringToFloat(commands[2]);
		float fdegY = StringToFloat(commands[3]);
		Serial.print("Write degX = ");
		Serial.print(fdegX);
		Serial.print(", Write degY = ");
		Serial.println(fdegY);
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
