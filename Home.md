
# -*- coding: utf-8 -*-
# Main.py
from __future__ import print_function

from RN42 import RN42
from time import sleep
import RPi.GPIO as GPIO
import sys
import time
import datetime
import numpy as np
from venv import bias

class QN:
    DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
    MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'
    WEIGHT_PAHT = 'Output\weight'

    def loadModel(self):
        model = load_model(MODEL_FILE_NAME)
        return model

    def build_network(self):

        l_input = Input(shape=(1,4,12))
        #reshapeする
        fltn = Dense(128, activation='relu', name="in_")(l_input)
        v = Dense(128, activation='relu', name="dense_v1_")(fltn)
        v = Dense(1, name="dense_v2_")(v)
        adv = Dense(128, activation='relu', name="dense_adv1_")(fltn)
        adv = Dense(self.num_actions, name="dense_adv2_")(adv)
        y = concatenate([v,adv])
        l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions,))(y)
        print(l_output)
        model = Model(input=l_input,output=l_output)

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



class Utility:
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
        #最新版に合わせること
        return np.reshape(observation, (1,self.state_size))

    def get_initial_state(self, observation):
        #最新版に合わせること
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
        self.currentDegX = random.randint(XdegMin,XdegMax)
        self.currentDegY = random.randint(YdegMin,YdegMax)

        self.currentState = []
        self.currentState.append(x)
        self.currentState.append(y)

        #self.state_size - 1??
        for i in range(self.state_size):
            self.currentState.append(0)

        #コピーを渡す??
        return self.currentState

    #reset後の初回のみ行う
    def set_currentState(self, observation):
        #取得したデータをもとに、配置
        tmpState = np.array(self.currentState)

        #生値をセットではなく、1023で割った値をセットする
        tmpState[2:8] = (observation[0:6] / self.ad_max)

        self.currentState = np.array(tmpState)

        #一応返す
        return self.currentState

    #evalでact後の取得データをここでセットする
    def set_diffState(self, nextObservation):
        tmpState = np.array(self.currentState)
        #ここで内部ステータスを更新する
        nextState = np.zeros(14)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]

        #生値をセットではなく、1023で割った値をセットする
        nextState[2:8] = (observation[0:6] / self.ad_max)

        # 差分
        nextState[8] = nextState[2] - tmpState[2]
        nextState[9] = nextState[3] - tmpState[3]
        nextState[10] = nextState[4] - tmpState[4]
        nextState[11] = nextState[5] - tmpState[5]
        nextState[12] = nextState[6] - tmpState[6]
        nextState[13] = nextState[7] - tmpState[7]

        #コピーして渡す
        self.currentState = np.array(nextState)

        return self.currentState

    def get_NNInput(self, isFirstPoint = False):
        #NNInputとして必要な情報のみを返す
        if isFirstPoint:
            return np.array(self.currentState[2:14])
        else:
            return np.array(self.currentState[2:14])

    #異常判定を含む
    #入力がactNumで、出力がdeg(10度単位)
    def update_degree(self, actNum):
        tmpState = np.array(self.currentState)
        self.selectedAction = act

        #0708 センサ値が閾値以上になっているかのフラグを追加
        parser = argparse.ArgumentParser()
        parser.add_argument('--isOverThreashold', type=bool, default=False, help='false:not goal position / true:goal position')
        args = parser.parse_args()

        #既に範囲外にも関わらず入ってきたら強制的にoutofRange
        if self.isOverRange == True:
            # print('out of range old')
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, args
        
        # range 判定必須
        #tmpState[0] = X軸, [1] = Y軸
        #※historyに追加されるのは[y,x,act]の順
        if act == 0:
            tmp = [tmpState[1],tmpState[0],"→"]
            self.history.append(tmp)    
            tmpState[0] += 1

        elif act == 1:
            tmp = [tmpState[1],tmpState[0],"←"]
            self.history.append(tmp)
            tmpState[0] -= 1
        elif act == 2:
            tmp = [tmpState[1],tmpState[0],"↓"]
            self.history.append(tmp)
            tmpState[1] += 1
        elif act == 3:
            tmp = [tmpState[1],tmpState[0],"↑"]
            self.history.append(tmp)
            tmpState[1] -= 1
        elif act == 4:
            tmp = [tmpState[1],tmpState[0],"●"]
            self.history.append(tmp)
            tmpState[0] += 0
            tmpState[1] += 0

        # update後の値 0 < x < width , 0 < y < height
        if tmpState[0] <= (self.width-1) and tmpState[0] >= 0 and tmpState[1] <= (self.height-1) and tmpState[1] >= 0:
            self.isOverRange = False
        else:
            # print('out of range')
            self.isOverRange = True
            self.reward = -1
            self.done = True
            return self.currentState, self.reward, self.done, args

        #ここで内部ステータスを更新する
        nextState = np.zeros(14)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]

        #次の状態はここでは更新できない
        nextState[2:8] = np.array(self.field[int(tmpState[0]),int(tmpState[1])][0:6])

        # 差分
        nextState[8] = nextState[2] - tmpState[2]
        nextState[9] = nextState[3] - tmpState[3]
        nextState[10] = nextState[4] - tmpState[4]
        nextState[11] = nextState[5] - tmpState[5]
        nextState[12] = nextState[6] - tmpState[6]
        nextState[13] = nextState[7] - tmpState[7]

        self.currentState = np.array(nextState)

        self.reward, self.done, args.isOverThreashold = self.get_reward(act)

         #例えば (0~12まで) self.currentState[:13], self.reward, self.done
        return self.currentState, self.reward, self.done, args




class Main:
    #""" Main Class """
    GPIO_PIN_COLLECT = 27
    GPIO_POUT_LED = 28
    GPIO_PIN_PREDICT = 29
    GPIO.setmode(GPIO.BCM)
    GPIO.setup(GPIO_PIN_COLLECT,GPIO.IN)
    #0610追加pinの対応関係を調査!!
    GPIO.setup(GPIO_PIN_PREDICT,GPIO.IN)
    GPIO.setup(GPIO_POUT_LED,GPIO.OUT)
    INTERVAL_TIME = 3

    #エッジ検出ができる（ローエネルギー）
    #GPIO.wait_for_edge(18, GPIO.RISING)
    
    #エッジ検出時のイベント処理ができる
    #イベントの登録その1
    #GPIO.add_event_detect(18, GPIO.RISING)
    #イベントの登録その2(別スレッドでコールバック関数を処理できる
    #GPIO.add_event_detect([チャンネル], [検出したいエッジ], callback=[コールバック関数名])
    #
    #イベントの検出  
    #if GPIO.event_detected(18):
    #エッジ検出イベント発生
    #else:
    #エッジ検出イベント未発生

    # Setting & Connect
    ras = RN42("ras", "00:06:66:8C:D5:EA", 1)
    ras.connectBluetooth(ras.bdAddr,ras.port)

    print("Entering main loop now",end='\n')

    #必要事項
    #1.通信の確立
    #2.モードの切り替え
    #  HIGHにするIOポートを切り替えることで実現する予定
    #  2.1.データ収集 (GPIO27)
    #  ==>現状で可能
    #  2.2.データ識別 (GPIO29??)
    #  ==>新規で追加
    
    #識別(実運用)流れ
    #(R側のみの記述)
    #1.ENVリセット
    #2.リセットで得た初期角度をAに指令
    #3.Aから初期状態を受け取る
    #while(True):
    #   4.状態をQに入力し、出力act[0-4]を受け取る
    #   5.受け取った状態から最大のものを選択
    #   If Max(act) == STOP:
    #       break
    #   6.現在の角度を計算しAに指令
    #   7.Aから更新された状態を受け取る
    #

    #終了判定止まったら終了にする
    #act[0-4]から最大値を算出するところ
    #現在の角度とMax(act)を計算するところ
    #終了判定するところ

    def get_data(self, pinNum):
        while 1:
            #if GPIO.input(pinNum) == GPIO.LOW:
                    #stop program
            #       break

            data += ras.sock.recv(1024)

            if data.find('\n') > 0:                           
                break      
            
            time.sleep(0.2)

        return data

    def collect_data(self):
        #start program
        ras.sock.send("2")
        print("start continus",end='\n')
        time.sleep(2)

        while 1:
            if GPIO.input(GPIO_PIN_COLLECT) == GPIO.LOW:
                print("stop",end='\n')
                ras.sock.send("c")
                time.sleep(3)
                tmp = ras.sock.recv(1024)
                break
            
            
            data = self.get_data(GPIO_PIN_COLLECT)
                       
            print(data, end="")
            data = ''


    #従来のenviを利用して、初期角度の取得や、範囲外の判定を行いたい。
    #開始したらLow、完了時はHIGH
    #ピンを分けて、sucsess　と　failedで分けたい
    def randomwl(self):
        done = False
        reward = 0.0
        currentState = []

        #---------初回のみ実施領域----------------
        GPIO.output(GPIO_POUT_LED, GPIO.LOW)
        utility = Utility()


        currentState = utility.initialize()
        print("Create env",end='\n')

        print("update Deg (initial),X=," + str(currentState[0]) + ",Y=," + str(currentState[1]),end='\n')

        ras.sock.send("1,XY," + str(currentState[0]) + "," + str(currentState[1]),end='\n')

        #周期性を持たせるため
        sleep(INTERVAL_TIME)

        #
        #(1,4,12)の型に変換する必要がある
        #最新版を見ながら作りこむ必要がある
        #

        sens = self.get_data(GPIO_PIN_PREDICT)
        
        #欲しいのはcurrentState[2:13]部分
        utility.set_currentState(sens)
        NN_input = utitliy.get_NNInput()
        print("NN_Input(initial),=," + NN_input,end='\n')

        # stateを4つコピーする
        preprocessed_NN_input = utility.get_initial_state(NN_input)

        #---------完了までのループ領域----------------
        while 1:

            #-----eval-----
            #本来はこれ。
            #NN_output = self.model.predict(feed_dict={self.s: [np.float32(preprocessed_NN_input)]})
            #print(NN_output,end='\n')
            #selectedAction = np.argmax(NN_output)
            
            #ランダム動作なので下記
            selectedAction = random.randint(0,5)
            
            print("selectedAction,actNum=," + str(selectedAction),end='\n')

            #actからステップ用の角度を算出する
            currentState, reward, done, _ = utility.update_degree(selectedAction)
            print("updateDeg,X=," + str(currentState[0]) + ",Y=," + str(currentState[1]),end='\n')

            if self.done:
                 #終わり
                if reward < 0:
                    print("out of range / not over Theashold",end='\n')
                else:
                    print("Complete",end='\n')

                #GPIO.output(GPIO_POUT_LED, GPIO.HIGH)
                break

            #-----step-----
            ras.sock.send("1,XY," + str(currentState[0]) + "," + str(currentState[1]))
            print("Send deg Complete,X=," + str(currentState[0]) + ",Y=," + str(currentState[1]),end='\n')

            #周期性を持たせるため
            sleep(INTERVAL_TIME)

            sens = self.get_data(GPIO_PIN_PREDICT)

            #NN_inputのために現在値から差分を計算する
            NN_input = utility.set_diffState(sens)

            #次のループのevalで利用
            preprocessed_NN_input = utility.preprocess(NN_input)







    def predict(self):
        qn = QN()
        #self.s, self.q_values, self.q_network = qn.build_network()
        self.model = qn.loadModel()
        print("load model",end='\n')

        #loadModel(with weight)

        utility = Utility()

        dummy = bias()
        self.env = dummy.make(tData, vData, args.env_name)
        print("Create env",end='\n')

        #ランダムにx,yが選択される
        self.currentX, self.currentY = self.env.reset()
        print("X=," + str(self.currentX) + ",Y=," + str(self.currentY),end='\n')

        #Manual = COMMAND_3だと仮定する
        ras.sock.send("3," + str(self.currentX) + "," + str(self,currentY),end='\n')

        #周期性を持たせるため
        sleep(INTERVAL_TIME)

        #
        #(1,4,12)の型に変換する必要がある
        #最新版を見ながら作りこむ必要がある
        #


        state = self.get_data(GPIO_PIN_PREDICT)

        NN_input = self.env.reshape_state(self, state)
        # stateを4つコピーする
        preprocessed_NN_input = utility.get_initial_state(NN_input)


        while 1:
            ras.sock.send("1,XY" + str(self.currentX) + "," + str(self,currentY))

            #周期性を持たせるため
            sleep(INTERVAL_TIME)

            state = self.get_data(GPIO_PIN_PREDICT)

            #NN_inputのために現在値から差分を計算する
            NN_input = self.env.reshape_state(self, state)

            preprocessed_NN_input = utility.preprocess(NN_input)

            NN_output = self.model.predict(feed_dict={self.s: [np.float32(preprocessed_NN_input)]})
            print(NN_output,end='\n')

            selectedAction = np.argmax(NN_output)

            #action = np.argmax(self.q_values.eval(feed_dict={self.s: [np.float32(state)]}))

            #ここで欲しいのはNN_output選択時の次のx,y(範囲外でないか、なども確認)
            self.currentX, self.currentY, self.reward, self.done = self.env.step(selectedAction)
            print("X=," + str(self.currentX) + ",Y=," + str(self.currentY),end='\n')

            if self.done:
                 #終わり
                if reward < 0:
                    print("out of range",end='\n')
                else:
                    print("Complete",end='\n')

                #できるかどうか
                GPIO.output(GPIO_POUT_LED) # highかlowにしたい
                break


    def random_without_gpio(self):
        #ランダムにx,yが選択される
        self.currentX = random.randint(1,10) * 10;
        self.currentY = random.randint(5,9) * 10;

        #debug print
        print("Generated Random value : X=," + str(self.currentX) + ",Y=," + str(self.currentY),end='\n')

        #読み違いが起こる、なぜ？ボーレートあってる？
        ras.sock.send("1,XY," + str(self.currentX) + "," + str(self,currentY),end='\n')
        #もしダメなら分ける
        #ras.sock.send("1,X," + str(self.currentX),end='\n')
        #ras.sock.send("1,Y," + str(self.currentY),end='\n')

        #周期性を持たせるため
        sleep(INTERVAL_TIME)

        state = self.get_data(GPIO_PIN_PREDICT)

        #selectedAction = np.argmax(NN_output)
        #0~4で取得
        selectedAction = random.randint(0,5) 
            
    #Main loop
    while 1:
        
        data = ''
        try:
            self.random_without_gpio();
            #self.randomwl();

        except KeyboardInterrupt:
            print("Key Interrupt")
            ras.disconnect(ras.sock)





#define SIZE_INDEX  4

bool split_no_vector(char* chr, int size, char del, std::string retVal[SIZE_INDEX]);

//パターン2
int mainoop_pt2()
{
	//入力をstringとして利用できる場合は有効
	std::string str = "";	//ここにコマンドを入れる。 ~~.c_str()でも可

	char* cstr = new char[str.size() + 1]; // メモリ確保
	cstr = &str[0];

	std::string s_list[SIZE_INDEX];
	bool isComplete = split_no_vector(cstr, str.length(), ',', s_list);
	if (isComplete == false)
	{
		Serial.println("out of range error");
	}
	else
	{
		for (int i = 0; i < 3; i++)
		{
			Serial.println(s_list[i]);
		}
	}

	return 0;
}


//パターン1
int mainoop_pt1()
{
	std::string str = "";	//ここにコマンドを入れる。 ~~.c_str()でも可
	
	char* cstr = new char[str.size() + 1]; // メモリ確保

	//これ使える？？？
	std::char_traits<char>::copy(cstr, str.c_str(), str.size() + 1);

	std::string s_list[SIZE_INDEX];
	bool isComplete = split_no_vector(cstr, str.length(), ',', s_list);
	if (isComplete == false)
	{
		Serial.println("out of range error");
	}
	else
	{
		for (int i = 0; i < 3; i++)
		{
			Serial.println(s_list[i]);
		}
	}

	delete[] cstr; // メモリ解放

	return 0;
}

bool split_no_vector(char* chr, int size, char del, std::string retVal[SIZE_INDEX])
{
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