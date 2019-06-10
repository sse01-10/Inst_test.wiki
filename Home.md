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

    def preprocess(self, observation):
        #最新版に合わせること
        return np.reshape(observation, (1,self.state_size))

    def get_initial_state(self, observation):
        #最新版に合わせること
        state = [observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)



class Main:
    #""" Main Class """
    GPIO_PIN_COLLECT = 27
    GPIO_POUT_LED = 28
    GPIO_PIN_PREDICT = 29
    GPIO.setmode(GPIO.BCM)
    GPIO.setup(GPIO_PIN_COLLECT,GPIO.IN)
    #0610追加pinの対応関係を調査
    GPIO.setup(GPIO_PIN_PREDICT,GPIO.IN)
    GPIO.setup(GPIO_POUT_LED,GPIO.OUT)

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
            if GPIO.input(pinNum) == GPIO.LOW:
                    #stop program
                    break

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
            #Manual = COMMAND_3だと仮定する
            ras.sock.send("3," + str(self.currentX) + "," + str(self,currentY))

            #周期性を持たせるため
            sleep(2)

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

    #Main loop
    while 1:
        
        data = ''
        try:
            #Alexaからnode-RED経由でIOがリモートコントロールされる
            if GPIO.input(GPIO_PIN_COLLECT) == GPIO.HIGH:
                self.collect_data()

            elif GPIO.input(GPIO_PIN_PREDICT) == GPIO.HIGH:
                self.predict()
            
        except KeyboardInterrupt:
            print("Key Interrupt")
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

