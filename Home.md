Welcome to the Inst_test wiki!

main<br>
　InstrumentWorker<br>

sub<br>
　calc<br>
　home<br>
　instrument<br>

#include <SoftwareSerial.h>
#include <Servo.h>

//pin・ｽﾌ抵ｿｽ`
//ADC pin

Servo actuatorX;
Servo actuatorY;

SoftwareSerial BLEtoSerial(2, 3); // RX, TX
#define	DIRECTION_X	'X'
#define	DIRECTION_Y	'Y'
#define	INDEX_DIRECTION	0
#define	INDEX_CONTROL_VALUE	1

#define	SERVO_STEP	10	//DEG
#define	WAIT_TIME	1000	//ms

//
//	ADC・ｽﾖ連
//
int adcArray[] = {0,1,2,3,4};

#define	ADC_AVERAGING_POINTS	5.0f
#define	ADC_CHANNEL	5
#define	ADC_VOLTS	5.0f
#define	ADC_RESOLUTION	1023.0f

//
//	utility・ｽﾖ連
//

#define	ERROR_FLOAT	-1.0f

enum STATE
{
	STATE_IDLE = 0,
	STATE_MANUAL_RUNNING = 1,
	STATE_AUTO_RUNNING = 2,
};

STATE currentState = STATE_IDLE;
char* command;

/*--------------*/
/*	・ｽ・ｽ・ｽ・ｽ・ｽ・ｽ・ｽ・ｽ・ｽ・ｽ	*/
/*--------------*/
void setup()
{
	// put your setup code here, to run once:
	actuatorX.attach(11);
  actuatorY.attach(12);
  
	BLEtoSerial.begin(115200);
	
	// for debug
	Serial.begin(9600);
}


/*--------------*/
/*1ms・ｽ・ｽ・ｽﾆの擾ｿｽ・ｽ・ｽ	*/
/*--------------*/
void loop()
{
	// put your main code here, to run repeatedly:
	switch(currentState)
	{
		case STATE_IDLE:
			Command_Idle();
		break;
	
		case STATE_MANUAL_RUNNING:
			Command_ManualRun();
		break;
		
		case STATE_AUTO_RUNNING:
			Command_AutoRun();
		break;
	}
	
	delay(WAIT_TIME);
}

void Command_Idle()
{
	//・ｽR・ｽ}・ｽ・ｽ・ｽh・ｽﾒゑｿｽ
	//・ｽ・ｽ・ｽ・ｽﾌコ・ｽ}・ｽ・ｽ・ｽh・ｽ・ｽ・ｽｯ趣ｿｽ黷ｽ・ｽ・ｽX・ｽe・ｽ[・ｽg・ｽ・ｽﾘゑｿｽﾖゑｿｽ・ｽ・ｽ
	char* rCommand = SerialRead(BLEtoSerial);
	
	if(rCommand != '\0')
	{
		currentState = STATE_RUNNING;
		command = rCommand;
		
		Serial.print("Recv Command : ");
		Serial.println(command);
	}
}

void Command_ManualRun()
{
	//・ｽ・ｽM・ｽf・ｽ[・ｽ^・ｽﾌ会ｿｽ・ｽ
	char direction = command[INDEX_DIRECTION];
	
	//3・ｽ・ｽ・ｽﾅ表・ｽ・ｽ (30 ・ｽ・ｽ '030', 1 ・ｽ・ｽ '001')
	String sdeg = &command[INDEX_CONTROL_VALUE];

	float fdeg = StringToFloat(sdeg);
	
	//map(value, fromLow, fromHigh, toLow, toHigh) 
	//整数部のみ、少数は切り捨てられる
	//value: 変換したい数値 
	//fromLow: 現在の範囲の下限 
	//fromHigh: 現在の範囲の上限 
	//toLow: 変換後の範囲の下限 
	//toHigh: 変換後の範囲の上限 
	int decToPulse = map(fdeg,0,1023,0,179);
	
	//・ｽ・ｽ・ｽs
	if(direction == DIRECTION_X)
	{
		Serial.print("Write degX = ")
		Serial.println(decToPulse);
    //req. conversion degToPulse
		actuatorX.write(decToPulse);
	}
	else if(direction == DIRECTION_Y)
	{
		Serial.print("Write degY = ")
		Serial.println(decToPulse);
		//req. conversion degToPulse
		actuatorY.write(decToPulse);
	}
	
	//・ｽﾝ定完・ｽ・ｽ・ｽﾒゑｿｽ
	delay(1000);
	
	//ADC・ｽf・ｽ[・ｽ^・ｽ謫ｾ
	String responseWord = GetADCValue();
	
	//・ｽﾔ托ｿｽ・ｽp・ｽf・ｽ[・ｽ^・ｽ・ｽ・ｽJ・ｽ・ｽ・ｽ}・ｽ・ｽﾘゑｿｽﾅ撰ｿｽ・ｽ`・ｽ・ｽ・ｽ・ｽ
	
	
	//・ｽﾔ托ｿｽ
	SerialWrite(BLEtoSerial, responseWord);
}


void Command_AutoRun()
{
	for(int degX = 0; degX < 180; degX +=SERVO_STEP)
	{
		//req. conversion degToPulse
		
		Serial.print("Write degX = ")
		Serial.println(degX);
		
		actuatorX.write(degX);
		delay(WAIT_TIME);
		
		for(int degY = 0; degY < 180; degY +=SERVO_STEP)
		{
			Serial.print("Write degY = ")
			Serial.println(degY);
			
			//req. conversion degToPulse			
			actuatorY.write(degY);
			delay(WAIT_TIME);
			
			String responseWord = GetADCValue();
			
			Serial.print("response : ");
			Serial.println(responseWord);
			
			SerialWrite(responseWord);
		}
	}
}

/******************************************************** /
		analogRead・ｽﾌス・ｽy・ｽb・ｽN
		 ・ｽ`・ｽ・ｽ・ｽ・ｽ・ｽl・ｽ・ｽ・ｽ・ｽ・ｽF・ｽﾊ擾ｿｽ=6・ｽAmini=8・ｽAMega=16
		 AD・ｽR・ｽ・ｽ・ｽo・ｽ[・ｽ^・ｽﾌビ・ｽb・ｽg・ｽ・ｽ: 10・ｽr・ｽb・ｽg(0・ｽ・ｽ・ｽ・ｽ1023・ｽﾌ撰ｿｽ・ｽl)
		・ｽ譓・ｽd・ｽ・ｽ: 5V(・ｽ{・ｽ[・ｽh・ｽﾌ電・ｽ・ｽ・ｽd・ｽ・ｽ・ｽB・ｽ・ｽﾞにゑｿｽ・ｽ・ｽﾄは、3.3V・ｽﾌ場合・ｽ・ｽ・ｽ・ｽ・ｽ・ｽ)
		・ｽ・ｽ・ｽ・ｽ\: 1・ｽP・ｽﾊゑｿｽ・ｽ・ｽ・ｽ・ｽ・ｽ4.9mV(・ｽ譓・ｽd・ｽ・ｽ・ｽ・ｽ5V・ｽﾌ場合)
		・ｽ・ｽ・ｽ・ｽ・ｽ・ｽ・ｽ・ｽ: ・ｽ・ｽ100・ｽﾊ秒(0.0001・ｽb)
/ *********************************************************/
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
		
		sTmp = (adc/ADC_AVERAGING_POINTS) * ADC_VOLTS / ADC_RESOLUTION;
		Serial.print("Ch(ADC)[");
		Serial.print(iCh);
		Serial.print("] : value =");
		Serial.println(sTmp);
		
		responseWord += sTmp;
		if(iCh != ADC_CHANNEL-1)
		{
			responseWord += ",";
		}
	}
	
	return responseWord;
}


/*--------------*/
/*			Utility				*/
/*--------------*/
float StringToFloat(String s)
{
  float result;
  char *ErrPtr;
  
  if(s=="") return ERROR_FLOAT;
  result=strtod(s.c_str(),&ErrPtr);
  if(*ErrPtr=='\0') { // ・ｽ・ｽ・ｽ・ｽﾉ変奇ｿｽ・ｽﾅゑｿｽ・ｽ・ｽ
    return result;
  } else { // ・ｽﾏ奇ｿｽ・ｽﾅゑｿｽ・ｽﾈゑｿｽ・ｽ・ｽ・ｽ・ｽ
    return ERROR_FLOAT;
  }
}

char* SerialRead(SoftwareSerial serial)
{
	char* rData = NULL;
	serial.listen();
	
	if(serial.available() > 0)
	{
		rData = serial.read();
	}
	
	return rData;
}

void SerialWrite(SoftwareSerial serial, String word)
{
	serial.listen();

	delay(10);
	
	serial.println(word);
}

