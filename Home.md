
from PIL import Image
import os
import sys
import random
import numpy as np
import matplotlib.pyplot as plt

class bias(object):
    def __init__(self):
        self.width = 15
        self.height = 8
        self.channel = 6
        self.additionalChannel = 6
        self.index_teacher = 5
        self.input_dim = self.channel + self.additionalChannel + 2
        self.maze_list = []
        self.maze_current = []
        self.test_list = []
        self.display_list = []

        self.currentState = []
        self.threshold = 0.95
        self.currentMax = 0
        self.currentTarget = []
        self.oldState = []
        self.is_overRange = False
        
        #平均化前+正規化
        npx218 = np.loadtxt('v3\\20190218_t.csv',delimiter=",") #緑
        npx219 = np.loadtxt('v3\\20190219_t.csv',delimiter=",") #緑
        npx220 = np.loadtxt('v3\\20190220_t.csv',delimiter=",") #90度
        npx222 = np.loadtxt('v3\\20190222_t.csv',delimiter=",") #緑
        npx223 = np.loadtxt('v3\\20190223_t.csv',delimiter=",") #緑
        npx226 = np.loadtxt('v3\\20190226_t.csv',delimiter=",") #オレンジ
        npx227 = np.loadtxt('v3\\20190227_t.csv',delimiter=",") #オレンジ
        npx228 = np.loadtxt('v3\\20190228_t.csv',delimiter=",") #オレンジ
        
        npx225_test = np.loadtxt('v3\\20190225_t.csv',delimiter=",") #緑
        #平均化前、角度90（変更）

        npx = []

        npx.extend(npx218)
        npx.extend(npx219)
        npx.extend(npx220)
        npx.extend(npx222)
        npx.extend(npx223)
        npx.extend(npx226)
        npx.extend(npx227)
        npx.extend(npx228)

        self.maze_list = np.reshape(npx,[-1,self.width,self.height,self.channel])

        self.test_list = np.reshape(npx225_test,[-1,self.width,self.height,self.channel])

        self.limit_pos_H_x = 15
        self.limit_pos_L_x = 0
        self.limit_pos_H_y = 8
        self.limit_pos_L_y = 0

    def reset(self,isTest=False):
        if isTest == True:
            self.test_list = self.maze_list[random.randint(0,len(self.maze_list[0]) - 1)]
        else:
            self.maze_current = self.maze_list[random.randint(0,len(self.maze_list[0]) - 1)]
        # x,y,ch0~4
        
        x = random.randint(0,self.width - 1)
        y = random.randint(0,self.height - 1)
        # ch0~4
        self.currentTarget = []
        self.currentState = []
        self.currentState.append(x)
        self.currentState.append(y)
        
        for i in self.maze_current[x,y]:
            self.currentState.append(i)
        self.display_list = self.maze_current

        #前回との差分を追加(teacherも入れる。)
        for j in range(self.additionalChannel):
            self.currentState.append(0)
        self.oldState = self.currentState
        self.is_overRanged = False


    def display(self, point=None):
        disp = []
        tmpMax = 0.0
        self.currentMax = 0.0
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                x_list.append(self.maze_current[x,y,self.index_teacher])

            disp.append(x_list)
            tmpMax = max(x_list)
            if tmpMax > self.currentMax:
                self.currentMax = tmpMax

        self.display_list = disp
        self.threshold = self.currentMax * 0.9

        #set targetList
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                a = self.maze_current[x,y,self.channel - 1]
                if self.maze_current[x,y,self.channel - 1] > self.threshold:
                    x_list.append([x,y])
            self.currentTarget.extend(x_list)
    

        disp[self.currentState[1]][self.currentState[0]] = 0.0

    def is_completed(self):
        if self.currentState[self.index_teacher + 1] > self.threshold:
            is_completed = True
        else:
            is_completed = False

        return is_completed


    def get_reward(self):
        reward = 0
        if self.currentState[self.index_teacher + 1] > self.threshold:
            reward = 100

        if self.is_overRanged:
            reward = -100

        return reward
    
    def checkOverRange(self,state):
        self.is_overRanged = False

        if state[0] >= self.limit_pos_H_x or state[0] < self.limit_pos_L_x:
            self.is_overRanged = True
        elif state[1] >= self.limit_pos_H_y or state[1] < self.limit_pos_L_y:
            self.is_overRanged = True

        return self.is_overRanged

    def get_state(self):
        return self.currentState

    def get_enable_actions(self, state):
        
        next_action_states = []
        next_action_num = []
        if state[0] + 1 < self.width and state[0] + 1 >= 0  and state[1] < self.height and state[1] >= 0:
            next_action_state = []
            next_action_state.extend((state[0] + 1,state[1]))
            next_action_state.extend(self.maze_current[int(state[0]+1),int(state[1])])
            next_action_states.append(next_action_state)
            next_action_num.append(0)

        if state[0] - 1 >= 0 and state[0] - 1 < self.width and state[1] < self.height and state[1] >= 0:
            next_action_state = []
            next_action_state.extend((state[0] - 1,state[1]))
            next_action_state.extend(self.maze_current[int(state[0]-1),int(state[1])])
            next_action_states.append(next_action_state)
            next_action_num.append(1)

        if state[1] + 1 < self.height and state[1] + 1 >= 0 and state[0] < self.width and state[0] >= 0:
            next_action_state = []
            next_action_state.extend((state[0] ,state[1]+1))
            next_action_state.extend(self.maze_current[int(state[0]),int(state[1]+1)])
            next_action_states.append(next_action_state)
            next_action_num.append(2)

        if state[1] - 1 >= 0 and state[1] - 1 < self.height and state[0] < self.width and state[0] >= 0:
            next_action_state = []
            next_action_state.extend((state[0] ,state[1]-1))
            next_action_state.extend(self.maze_current[int(state[0]),int(state[1]-1)])
            next_action_states.append(next_action_state)
            next_action_num.append(3)

        #stopは無条件で追加
        #stop_action_state = []
        #stop_action_state.extend((state[0] ,state[1]))
        #stop_action_state.extend(self.maze_current[int(state[0]),int(state[1])])
        #next_action_states.append(stop_action_state)
        #next_action_num.append(4)

        return next_action_states,next_action_num

    def updateStateDiff(self):
        #self.oldState = self.currentState
        tmpState = self.currentState
        for i in range(self.additionalChannel):
            self.currentState[self.channel + 1 + i] = self.currentState[i + 2] - self.oldState[i + 2]

        self.oldState = tmpState

        return self.currentState

    #for debug
    def get_target(self):
        return self.currentTarget

    def action(self, state, action_number):
        next_state = state

        if action_number == 0:
            next_state[0] += 1
        elif action_number == 1:
            next_state[0] -= 1
        elif action_number == 2:
            next_state[1] += 1
        elif action_number == 3:
            next_state[1] -= 1

        #ここで内部ステータスを更新する
        next_action_state = np.zeros(14)
        next_action_state[0] = next_state[0]
        next_action_state[1] = next_state[1]
        next_action_state[2] = self.maze_current[int(next_state[0]),int(next_state[1])][0]
        next_action_state[3] = self.maze_current[int(next_state[0]),int(next_state[1])][1]
        next_action_state[4] = self.maze_current[int(next_state[0]),int(next_state[1])][2]
        next_action_state[5] = self.maze_current[int(next_state[0]),int(next_state[1])][3]
        next_action_state[6] = self.maze_current[int(next_state[0]),int(next_state[1])][4]
        next_action_state[7] = self.maze_current[int(next_state[0]),int(next_state[1])][5]

        #next_action_state.extend(self.maze_current[int(next_state[0]),int(next_state[1])])
        
        next_action_state[8] = next_action_state[2] - state[2]
        next_action_state[9] = next_action_state[3] - state[3]
        next_action_state[10] = next_action_state[4] - state[4]
        next_action_state[11] = next_action_state[5] - state[5]
        next_action_state[12] = next_action_state[6] - state[6]
        next_action_state[13] = next_action_state[7] - state[7]

        #おかしかったらreshapeする
        #next_action_state = np.reshape(next_action_state,(1,13))

        self.oldState = self.currentState
        self.currentState = next_action_state

        #dummy = self.checkOverRange(next_state)
        return self.currentState



DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'


# coding: shift-JI
import tensorflow as tf
from keras.models import Sequential
from keras.layers import Dense, Activation, Flatten
from keras.optimizers import Adam, RMSprop
from collections import deque
from keras import backend as K
from keras.callbacks import EarlyStopping
from keras import metrics


# [1]損失関数の定義
# 損失関数にhuber関数を使用します
# 参考https://github.com/jaara/AI-blog/blob/master/CartPole-DQN.py
def huberloss(y_true, y_pred):
    err = y_true - y_pred
    cond = K.abs(err) < 1.0
    L2 = 0.5 * K.square(err)
    L1 = (K.abs(err) - 0.5)
    loss = tf.where(cond, L2, L1)  # Keras does not cover where function in tensorflow :-(
    return K.mean(loss)

class DQN:

    def __init__(self, learning_rate=0.01, state_size=6, action_size=5, hidden_size=64):
        self.memory = deque(maxlen=100000) 
        self.epsilon = 1.0
        self.e_decay = 0.9999#0.9999 # epsilon decay rate
        self.e_min = 0.001 # minimum rate of epsilon
        self.alpha = 0.9

        model = Sequential()
        model.add(Dense(hidden_size, input_dim=state_size, activation='relu'))
        #model.add(Flatten())
        model.add(Dense(hidden_size, activation='relu'))
        model.add(Dense(hidden_size, activation='relu'))
        model.add(Dense(4, activation='linear'))
        self.optimizer = Adam(lr=learning_rate)
        # model.compile(loss='mse', optimizer=self.optimizer)
        model.compile(loss=huberloss, optimizer=self.optimizer)
        #model.compile(loss="mse", optimizer=RMSprop(lr=0.001),
        #metrics=[metrics.categorical_crossentropy, metrics.mae,
        #metrics.categorical_accuracy])
        self.model = model
        #self.early_stopping = EarlyStopping(monitor = 'val_loss', patience =
        #3, verbose = 1)
        self.model.summary()

    def choice_action(self, episode, state, movables_number):
        self.epsilon = self.e_min + self.e_decay / (1.0 + episode)
        if self.epsilon >= np.random.uniform(0, 1):    
            return random.choice(movables_number)

        else:
            return self.choice_best_action_number(state,movables_number)

    def choice_random_action(self,movables_number):
        return random.choice(movables_number)

    def choice_best_action_number(self, state,movables_number):
        #0~3までの数値が返ってくる。
        best_actions_num = []
        max_action_value = -999

        reshaped_state = self.reshapeAndScaleForTain(state)
        predicted_act_vals = self.model.predict(np.reshape(reshaped_state,(1,6)))
        #もでrの出力がなんか逆、、、、
        predicted_act_vals = self.loopListToSinglendArray(predicted_act_vals,1)
        
        # 最大値探索の時にmovablesに入っていない要素は範囲を超えてしまっている。
        # 選ばせないようにしたいから。
        predicted_movables_act = [max_action_value,max_action_value,max_action_value,max_action_value]#,max_action_value]

        for number in movables_number:
            #←array([0., 0., 0., 0.])
            #→array([[ 0.        ,  0.        , -0.00715196,  0.        ]],
                    #dtype=float32)
            predicted_movables_act[number] = predicted_act_vals[number]#self.loopListToSinglendArray(predicted_act_vals[number],1)

        #選択可能なものの中で最大値探索
        i = 0
        for act_val in predicted_movables_act:
            if act_val > max_action_value:
                best_actions_num = [i,]
                max_action_value = act_val
            elif act_val == max_action_value:
                best_actions_num.append(i)
            i += 1

        #同じ価値が複数含まれる可能性がある & 毎回同じ値を選択しないようにするため。
        return random.choice(best_actions_num)

    def scalling_frex(self,target,step,num):
        scaledData = []
        i = 0.0
        currentStep = 0.00
        index = 0

        for i in target:
            currentStep = 0.00

            while True:
                #量子化誤差があるため、指定桁数より大きめでクロップする
                if i <= round(currentStep,num + 2):
                    scaledData.append(round(currentStep, num))
                    break

                currentStep += step

            index += 1
        
        return scaledData

    def reshapeAndScaleForTain(self,state):
        validData = []
        #リスト形式
        #validData.extend(state[8:])
        validData.extend(state[2:8])

        #スケールする
        validData = self.scalling_frex(validData,0.1,1)

        return validData


    def remember_memory(self, state, action_number, reward, next_state, next_state_movables, is_completed):
        self.memory.append((state, action_number, reward, next_state, next_state_movables, is_completed))


    def replay_experience(self, batch_size):
        #足りない場合は実施しない
        if len(self.memory) < batch_size:
            return

        batch_size = min(batch_size, len(self.memory))
        inputs = np.zeros((batch_size,6))
        targets = np.zeros((batch_size, 4))
        minibatch = random.sample(self.memory, batch_size)
    
        for i in range(batch_size):
            state, action_number, reward, next_state, next_state_movables, is_completed = minibatch[i]
            state = self.reshapeAndScaleForTain(state)
            inputs[i:i + 1] = state
            target = reward
            max_action_value = -9999
            
            if is_completed:
                target = reward
            else:
                next_rewards = []
                best_actions = []
                next_state = self.reshapeAndScaleForTain(next_state)
                retmainQs = self.model.predict(np.reshape(next_state,(1,6)))
                #retmainQs.flatten()
                #argmaxなので添え字が返ってくる (最初に見つかったMAXなので注意)
                #next_action_num = np.argmax(retmainQs)

                #最大値探索
                i = 0
                for retmainQ in retmainQs:
                    for Q in retmainQ:
                        if Q > max_action_value:
                            best_actions_num = [i,]
                            max_action_value = Q
                        elif Q == max_action_value:
                            best_actions_num.append(i)
                        i += 1
                    break
                #同じ価値が複数含まれる可能性がある & 毎回同じ値を選択しないようにするため。
                next_action_num = random.choice(best_actions_num)

                #predictの戻り値をチェック
                target = reward + self.alpha * self.model.predict(np.reshape(next_state,(1,6)))[0][next_action_num]

            targets[i] = self.model.predict(np.reshape(state,(1,6)))
            #選択した行動のみ更新するため上書き
            targets[i][action_number] = target

        #targetsは無効値が0になっている。→怪しい
        self.model.fit(inputs, targets, epochs=1, verbose=1) #callbacks = [self.early_stopping])
        
        #減衰はもともとここにあった
        #if self.epsilon > self.e_min:
        #    self.epsilon *= self.e_decay


    def unison_shuffled_copies3(a, b, c):
        p = np.random.permutation(len(a))
        return a[p], b[p], c[p]

    def ndArrayToList(self, ndState):
        return ndState.tolist()

    def listTondArray(self, listState):
        return np.array(listState)

    def loopListToSinglendArray(self, loopList, cnt):
        #要素数が分かれば処理可能
        if cnt == 1:
            #shapeはこういう形式 (3,)
            return np.reshape(loopList,len(loopList[0]))
        elif cnt == 2:
            return np.reshape(loopList,len(loopList[0][0]))

episodes = 500
times = 200

dqn = DQN()
env = bias()

print("train start")

if True:
    for e in range(episodes):
        env.reset()
        state = env.get_state()
        print("e=",e)
        #閾値決めもここでやってる
        env.display()

        #初回は差分がないからランダムに動かす
        movables_state, movables_num = env.get_enable_actions(state)
        action_number = dqn.choice_random_action(movables_num)        
        state = env.action(state,action_number)

        score = 0
        for time in range(times):
            #state = env.updateStateDiff()
            #print("state=",state)

            movables_state, movables_num = env.get_enable_actions(state)
            action_number = dqn.choice_action(e,state, movables_num)

            next_state = env.action(state, action_number)

            if action_number == 4:
                is_completed = True
            else:
                is_completed = False

            is_completed = env.is_completed()
            reward = env.get_reward()
            score = score + reward
            #next_state = action
            #env.set_state(next_state)
            next_state_movables, nexnext_movables_num = env.get_enable_actions(next_state)
            dqn.remember_memory(state, action_number, reward, next_state, next_state_movables, is_completed)
            if is_completed or time == (times - 1):
                #print("")
                if e % 10 == 0:
                    print("episode: {}, score: {}, time {}".format(e, score, time))
                break
            state = next_state

        dqn.replay_experience(128)


print("train complete!")

print("test start")

#def test(self,env,dqn):
if True:
    for ii in range(50):
        #testモードで実施
        env.reset(True)
        state = env.get_state()

        #閾値決めもここでやってる
        env.display()

        #初回は差分がないからランダムに動かす
        movables_state, movables_num = env.get_enable_actions(state)
        action_number = dqn.choice_random_action(movables_num)        
        state = env.action(state,action_number)

        score = 0
        for time in range(times):

            movables_state, movables_num = env.get_enable_actions(state)
            action_number = dqn.choice_best_action_number(state, movables_num)

            next_state = env.action(state, action_number)

            if action_number == 4:
                is_completed = True
            else:
                is_completed = False

            is_completed = env.is_completed()
            reward = env.get_reward()
            score = score + reward

            if is_completed or time == (times - 1):
                #print("")
                if e % 10 == 0:
                    print("episode: {}, score: {}, time {}".format(e, score, time))
                break
            state = next_state


#self.test(env,dqn)

print("test complete!")


C:\ProgramData\Anaconda3\lib\site-packages\h5py\__init__.py:36:	FutureWarning:	Conversion	of	the	second	argument	of	issubdtype	from	`float`	to	`np.floating`	is	deprecated.	In	future,	it	will	be	treated	as	`np.float64	==	np.dtype(float).type`.			
	from	._conv	import	register_converters	as	_register_converters																					
Using	TensorFlow	backend.																									
_________________________________________________________________																											
Layer	(type)	Output	Shape	Param	#																						
=================================================================																											
dense_1	(Dense)	(None,	64)	448																							
_________________________________________________________________																											
dense_2	(Dense)	(None,	64)	4160																							
_________________________________________________________________																											
dense_3	(Dense)	(None,	64)	4160																							
_________________________________________________________________																											
dense_4	(Dense)	(None,	5)	325																							
=================================================================																											
Total	params:	9,093																									
Trainable	params:	9,093																									
Non-trainable	params:	0																									
_________________________________________________________________																											
train	start																										
e=	0																										
state=	[13.	2	0.47159091	0.28834356	0.828125	0.33333333																					
	0.49880668	0.39285714	-0.08522727	-0.05521472	-0.05729167	-0.03125																					
	-0.09785203	0.02976191]																									
state=	[13.	3	0.55681818	0.34355828	0.88541667	0.36458333																					
	0.59665871	0.36309524	0.08522727	0.05521472	0.05729167	0.03125																					
	0.09785203	-0.02976191]																									
state=	[14.	3	0.40340909	0.28834356	0.81770833	0.34895833																					
	0.4725537	0.3452381	-0.15340909	-0.05521472	-0.06770833	-0.015625																					
	-0.12410501	-0.01785714]																									
state=	[	1.40E+01	4.00E+00	3.86E-01	3.50E-01																						
	7.92E-01	3.28E-01	4.68E-01	2.62E-01																							
	-1.70E-02	6.13E-02	-2.60E-02	-2.08E-02																							
	-4.77E-03	-8.33333330e-02]																									
state=	[	1.40E+01	5.00E+00	3.24E-01	3.37E-01																						
	7.19E-01	3.07E-01	3.94E-01	2.38E-01																							
	-6.25E-02	-1.23E-02	-7.29E-02	-2.08E-02																							
	-7.40E-02	-2.38095240e-02]																									
state=	[1.40000000e+01	4.00E+00	3.86E-01	3.50E-01																							
	7.92E-01	3.28E-01	4.68E-01	2.62E-01																							
	6.25E-02	1.23E-02	7.29E-02	2.08E-02																							
	7.40E-02	2.38095240e-02]																									
state=	[13.	4	0.4375	0.27607362	0.83854167	0.359375																					
	0.49642005	0.36904762	0.05113636	-0.07361963	0.046875	0.03125																					
	0.02863962	0.10714286]																									
state=	[	1.30E+01	3.00E+00	5.57E-01	3.44E-01																						
	8.85E-01	3.65E-01	5.97E-01	3.63E-01																							
	1.19E-01	6.75E-02	4.69E-02	5.21E-03																							
	1.00E-01	-5.95238100e-03]																									
state=	[	1.30E+01	4.00E+00	4.38E-01	2.76E-01																						
	8.39E-01	3.59E-01	4.96E-01	3.69E-01																							
	-1.19E-01	-6.75E-02	-4.69E-02	-5.21E-03																							
	-1.00E-01	5.95238100e-03]																									
state=	[14.	4	0.38636364	0.34969325	0.79166667	0.328125																					
	0.46778043	0.26190476	-0.05113636	0.07361963	-0.046875	-0.03125																					
	-0.02863962	-0.10714286]																									
state=	[13.	4	0.4375	0.27607362	0.83854167	0.359375																					
	0.49642005	0.36904762	0.05113636	-0.07361963	0.046875	0.03125																					
	0.02863962	0.10714286]																									
state=	[14.	4	0.38636364	0.34969325	0.79166667	0.328125																					
	0.46778043	0.26190476	-0.05113636	0.07361963	-0.046875	-0.03125																					
	-0.02863962	-0.10714286]																									
state=	[13.	4	0.4375	0.27607362	0.83854167	0.359375																					
	0.49642005	0.36904762	0.05113636	-0.07361963	0.046875	0.03125																					
	0.02863962	0.10714286]																									
state=	[13.	5	0.35795455	0.3006135	0.83854167	0.38020833																					
	0.48210024	0.3452381	-0.07954545	0.02453988	0	0.02083333																					
	-0.01431981	-0.02380952]																									
state=	[14.	5	0.32386364	0.33742331	0.71875	0.30729167																					
	0.39379475	0.23809524	-0.03409091	0.03680982	-0.11979167	-0.07291667																					
	-0.08830549	-0.10714286]																									
episode:	0,	score:	0,	time	14																						
e=	1																										
state=	[	6.00E+00	4.00E+00	4.72E-01	7.48E-01																						
	7.81E-01	3.54E-01	6.66E-01	8.10E-01																							
	-1.02E-01	-2.45E-02	5.21E-03	-1.04E-01																							
	-9.79E-02	-7.73809520e-02]																									
e=	2																										
state=	[11.	4	0.43181818	0.39263804	0.875	0.38020833																					
	0.56563246	0.51190476	0	0	0	0																					
	0	0	]																								
2019/3/12	29:43.1	I	T:\src\github\tensorflow\tensorflow\core\platform\cpu_feature_guard.cc:140]	Your	CPU	supports	instructions	that	this	TensorFlow	binary	was	not	compiled	to	use:	AVX2										
2019/3/12	29:43.3	I	T:\src\github\tensorflow\tensorflow\core\common_runtime\gpu\gpu_device.cc:1356]	Found	device	0	with	properties:																			
name:	GeForce	GTX	1080	major:	6	minor:	1	memoryClockRate(GHz):	1.7335																		
pciBusID:	0000:01:00.0																										
totalMemory:	8.00GiB	freeMemory:	6.59GiB																								
2019/3/12	29:43.4	I	T:\src\github\tensorflow\tensorflow\core\common_runtime\gpu\gpu_device.cc:1435]	Adding	visible	gpu	devices:	0																			
2019/3/12	29:43.9	I	T:\src\github\tensorflow\tensorflow\core\common_runtime\gpu\gpu_device.cc:923]	Device	interconnect	StreamExecutor	with	strength	1	edge	matrix:																
2019/3/12	29:43.9	I	T:\src\github\tensorflow\tensorflow\core\common_runtime\gpu\gpu_device.cc:929]	0																							
2019/3/12	29:43.9	I	T:\src\github\tensorflow\tensorflow\core\common_runtime\gpu\gpu_device.cc:942]	0:00	N																						
2019/3/12	29:43.9	I	T:\src\github\tensorflow\tensorflow\core\common_runtime\gpu\gpu_device.cc:1053]	Created	TensorFlow	device	(/job:localhost/replica:0/task:0/device:GPU:0	with	6370	MB	memory)	->	physical	GPU	(device:	0,	name:	GeForce	GTX	1080,	pci	bus	id:	0000:01:00.0,	compute	capability:	6.1)
state=	[10.	4	0.47727273	0.57055215	0.92708333	0.40104167																					
	0.68735084	0.5952381	0.04545455	0.17791411	0.05208333	0.02083333																					
	0.12171838	0.08333333]																									
state=	[10.	3	0.39204545	0.5398773	0.84895833	0.35416667																					
	0.5823389	0.61309524	-0.08522727	-0.03067485	-0.078125	-0.046875																					
	-0.10501193	0.01785714]																									
state=	[11.	3	0.5	0.50306748	0.86979167	0.35416667																					
	0.62291169	0.48809524	0.10795455	-0.03680982	0.02083333	0																					
	0.04057279	-0.125	]																								
e=	3																										
state=	[	7	1	0.49431818	0.78527607	0.50520833	0.203125																				
	0.49403341	0.63690476	0.16477273	0.06748466	-0.10416667	-0.03125																					
	0.03341289	-0.03571429]																									
state=	[	8	1	0.32954545	0.71779141	0.609375	0.234375																				
	0.46062053	0.67261905	-0.16477273	-0.06748466	0.10416667	0.03125																					
	-0.03341289	0.03571429]																									
state=	[	8	2	0.35795455	0.70552147	0.640625	0.1875																				
	0.46062053	0.60714286	0.02840909	-0.01226994	0.03125	-0.046875																					
	0	-0.06547619]																									
state=	[9.00000000e+00	2.00E+00	3.64E-01	7.12E-01																							
	7.97E-01	2.86E-01	5.82E-01	6.55E-01																							
	5.68E-03	6.13E-03	1.56E-01	9.90E-02																							
	1.22E-01	4.76190480e-02]																									
state=	[	9	1	0.30681818	0.68098159	0.703125	0.25520833																				
	0.48926014	0.64285714	-0.05681818	-0.03067485	-0.09375	-0.03125																					
	-0.09307876	-0.01190476]																									
state=	[	8	1	0.32954545	0.71779141	0.609375	0.234375																				
	0.46062053	0.67261905	0.02272727	0.03680982	-0.09375	-0.02083333																					
	-0.02863962	0.02976191]																									
state=	[	9	1	0.30681818	0.68098159	0.703125	0.25520833																				
	0.48926014	0.64285714	-0.02272727	-0.03680982	0.09375	0.02083333																					
	0.02863962	-0.02976191]																									
state=	[10.	1	0.38636364	0.62576687	0.78645833	0.3125																					
	0.56563246	0.60119048	0.07954545	-0.05521472	0.08333333	0.05729167																					
	0.07637231	-0.04166667]																									
state=	[11.	1	0.375	0.45398773	0.76041667	0.203125																					
	0.43198091	0.45238095	-0.01136364	-0.17177914	-0.02604167	-0.109375																					
	-0.13365155	-0.14880952]																									
state=	[11.	2	0.46022727	0.52760736	0.84895833	0.27604167																					
	0.57040573	0.47619048	0.08522727	0.07361963	0.08854167	0.07291667																					
	0.13842482	0.02380952]																									
state=	[	1.20E+01	2.00E+00	5.06E-01	4.23E-01																						
	8.54E-01	3.02E-01	5.63E-01	4.05E-01																							
	4.55E-02	-1.04E-01	5.21E-03	2.60E-02																							
	-7.16E-03	-7.14285710e-02]																									
state=	[12.	3	0.46590909	0.31901841	0.796875	0.25520833																					
	0.45823389	0.3452381	-0.03977273	-0.10429448	-0.05729167	-0.046875																					
	-0.10501193	-0.05952381]																									
state=	[12.	2	0.50568182	0.42331288	0.85416667	0.30208333																					
	0.56324582	0.4047619	0.03977273	0.10429448	0.05729167	0.046875																					
	0.10501193	0.05952381]																									
state=	[	1.30E+01	2.00E+00	4.60E-01	2.76E-01																						
	8.75E-01	3.18E-01	5.04E-01	3.99E-01																							
	-4.55E-02	-1.47E-01	2.08E-02	1.56E-02																							
	-5.97E-02	-5.95238100e-03]																									
state=	[	1.40E+01	2.00E+00	4.26E-01	2.52E-01																						
	8.13E-01	3.23E-01	4.53E-01	3.21E-01																							
	-3.41E-02	-2.45E-02	-6.25E-02	5.21E-03																							
	-5.01E-02	-7.73809530e-02]																									
state=	[	1.40E+01	3.00E+00	4.15E-01	2.58E-01																						
	7.55E-01	2.66E-01	3.99E-01	2.44E-01																							
	-1.14E-02	6.13E-03	-5.73E-02	-5.73E-02																							
	-5.49E-02	-7.73809520e-02]																									
state=	[	1.30E+01	3.00E+00	4.26E-01	2.09E-01																						
	7.76E-01	2.60E-01	3.91E-01	2.92E-01																							
	1.14E-02	-4.91E-02	2.08E-02	-5.21E-03																							
	-7.16E-03	4.76190480e-02]																									
state=	[	1.40E+01	3.00E+00	4.15E-01	2.58E-01																						
	7.55E-01	2.66E-01	3.99E-01	2.44E-01																							
	-1.14E-02	4.91E-02	-2.08E-02	5.21E-03																							
	7.16E-03	-4.76190480e-02]																									
state=	[	1.30E+01	3.00E+00	4.26E-01	2.09E-01																						
	7.76E-01	2.60E-01	3.91E-01	2.92E-01																							
	1.14E-02	-4.91E-02	2.08E-02	-5.21E-03																							
	-7.16E-03	4.76190480e-02]																									
state=	[	1.40E+01	3.00E+00	4.15E-01	2.58E-01																						
	7.55E-01	2.66E-01	3.99E-01	2.44E-01																							
	-1.14E-02	4.91E-02	-2.08E-02	5.21E-03																							
	7.16E-03	-4.76190480e-02]																									
e=	4																										
state=	[	8	6	0.32954545	0.43558282	0.796875	0.28645833																				
	0.46062053	0.58333333	-0.11931818	-0.04294479	-0.14583333	-0.140625																					
	-0.19809069	-0.03571429]																									
state=	[	8	7	0.34659091	0.31901841	0.82291667	0.32291667																				
	0.45107399	0.54166667	0.01704545	-0.11656442	0.02604167	0.03645833																					
	-0.00954654	-0.04166667]																									
state=	[	9	7	0.40909091	0.29447853	0.83333333	0.34375																				
	0.48210024	0.47619048	0.0625	-0.02453988	0.01041667	0.02083333																					
	0.03102625	-0.06547619]																									
state=	[	1.00E+01	7.00E+00	4.94E-01	3.01E-01																						
	9.17E-01	4.11E-01	5.89E-01	4.23E-01																							
	8.52E-02	6.13E-03	8.33E-02	6.77E-02																							
	1.07E-01	-5.35714280e-02]																									
state=	[	1.10E+01	7.00E+00	4.15E-01	2.21E-01																						
	8.54E-01	4.17E-01	4.99E-01	3.39E-01																							
	-7.95E-02	-7.98E-02	-6.25E-02	5.21E-03																							
	-9.07E-02	-8.33333340e-02]																									
state=	[12.	7	0.34659091	0.25766871	0.77083333	0.36458333																					
	0.42243437	0.19642857	-0.06818182	0.03680982	-0.08333333	-0.05208333																					
	-0.07637231	-0.14285714]																									
state=	[	1.30E+01	7.00E+00	2.90E-01	3.62E-01																						
	7.66E-01	4.22E-01	4.63E-01	3.04E-01																							
	-5.68E-02	1.04E-01	-5.21E-03	5.73E-02																							
	4.06E-02	1.07142858e-01]																									
state=	[14.	7	0.22159091	0.32515337	0.59375	0.328125																					
	0.29832936	0.25595238	-0.06818182	-0.03680982	-0.171875	-0.09375																					
	-0.1646778	-0.04761905]																									
e=	5																										
state=	[	7	7	0.40909091	0.42944785	0.90104167	0.40625																				
	0.59427208	0.60714286	0.05113636	0.0797546	0.01041667	0.015625																					
	0.06443914	-0.01190476]																									
state=	[	8	7	0.35795455	0.34969325	0.890625	0.390625																				
	0.52983294	0.61904762	-0.05113636	-0.0797546	-0.01041667	-0.015625																					
	-0.06443914	0.01190476]																									
state=	[	9.00E+00	7.00E+00	4.83E-01	3.62E-01																						
	9.27E-01	3.96E-01	6.06E-01	5.18E-01																							
	1.25E-01	1.23E-02	3.65E-02	5.21E-03																							
	7.64E-02	-1.01190476e-01]																									
state=	[10.	7	0.47159091	0.24539877	0.82291667	0.32291667																					
	0.47494033	0.33333333	-0.01136364	-0.11656442	-0.10416667	-0.07291667																					
	-0.13126492	-0.18452381]																									
e=	6																										
state=	[	3	6	0.52272727	0.4601227	0.63020833	0.66666667																				
	0.64916468	0.73809524	0.09090909	-0.03067485	-0.0625	0.078125																					
	0.03341289	0.01190476]																									
state=	[	4	6	0.43181818	0.49079755	0.69270833	0.58854167																				
	0.61575179	0.72619048	-0.09090909	0.03067485	0.0625	-0.078125																					
	-0.03341289	-0.01190476]																									
state=	[	5.00E+00	6.00E+00	3.58E-01	5.40E-01																						
	8.18E-01	5.94E-01	6.63E-01	8.10E-01																							
	-7.39E-02	4.91E-02	1.25E-01	5.21E-03																							
	4.77E-02	8.33333340e-02]																									
state=	[	6	6	0.30113636	0.52760736	0.85416667	0.5																				
	0.60859189	0.79761905	-0.05681818	-0.01226994	0.03645833	-0.09375																					
	-0.0548926	-0.01190476]																									
state=	[	7	6	0.28409091	0.44171779	0.75520833	0.26041667																				
	0.41288783	0.60714286	-0.01704545	-0.08588957	-0.09895833	-0.23958333																					
	-0.19570406	-0.19047619]																									
state=	[7.	5	0.28409091	0.58282209	0.80208333	0.32291667																					
	0.51789976	0.76190476	0	0.14110429	0.046875	0.0625																					
	0.10501193	0.1547619	]																								
state=	[	8	5	0.35227273	0.60736196	0.859375	0.3125																				
	0.57756563	0.68452381	0.06818182	0.02453988	0.05729167	-0.01041667																					
	0.05966587	-0.07738095]																									
state=	[	9	5	0.32386364	0.48466258	0.84375	0.28645833																				
	0.49880668	0.61904762	-0.02840909	-0.12269939	-0.015625	-0.02604167																					
	-0.07875895	-0.06547619]																									
e=	7																										
state=	[	4	1	0.80113636	0.94478528	0.5	0.40104167																				
	0.77326969	0.89880952	-0.01704545	0.06134969	0.11979167	0.09375																					
	0.11455847	0.08333333]																									
e=	8																										
state=	[12.	5	0.41477273	0.23312883	0.796875	0.34375																					
	0.44391408	0.33928571	0	0	0	0																					
	0	0	]																								
state=	[	1.20E+01	6.00E+00	3.64E-01	2.45E-01																						
	8.23E-01	3.96E-01	4.63E-01	3.27E-01																							
	-5.11E-02	1.23E-02	2.60E-02	5.21E-02																							
	1.91E-02	-1.19047620e-02]																									
state=	[	1.30E+01	6.00E+00	3.58E-01	3.25E-01																						
	7.71E-01	3.65E-01	4.53E-01	2.38E-01																							
	-5.68E-03	7.98E-02	-5.21E-02	-3.13E-02																							
	-9.55E-03	-8.92857140e-02]																									
state=	[	1.40E+01	6.00E+00	2.90E-01	3.62E-01																						
	7.50E-01	4.01E-01	4.46E-01	3.39E-01																							
	-6.82E-02	3.68E-02	-2.08E-02	3.65E-02																							
	-7.16E-03	1.01190476e-01]																									
state=	[14.	7	0.25	0.33128834	0.61979167	0.33333333																					
	0.32696897	0.24404762	-0.03977273	-0.03067485	-0.13020833	-0.06770833																					
	-0.11933174	-0.0952381	]																								
state=	[	1.30E+01	7.00E+00	2.61E-01	2.94E-01																						
	7.40E-01	4.06E-01	4.06E-01	2.98E-01																							
	1.14E-02	-3.68E-02	1.20E-01	7.29E-02																							
	7.88E-02	5.35714290e-02]																									
state=	[	1.40E+01	7.00E+00	2.50E-01	3.31E-01																						
	6.20E-01	3.33E-01	3.27E-01	2.44E-01																							
	-1.14E-02	3.68E-02	-1.20E-01	-7.29E-02																							
	-7.88E-02	-5.35714290e-02]																									
state=	[	1.30E+01	7.00E+00	2.61E-01	2.94E-01																						
	7.40E-01	4.06E-01	4.06E-01	2.98E-01																							
	1.14E-02	-3.68E-02	1.20E-01	7.29E-02																							
	7.88E-02	5.35714290e-02]																									
state=	[	1.40E+01	7.00E+00	2.50E-01	3.31E-01																						
	6.20E-01	3.33E-01	3.27E-01	2.44E-01																							
	-1.14E-02	3.68E-02	-1.20E-01	-7.29E-02																							
	-7.88E-02	-5.35714290e-02]																									
state=	[	1.30E+01	7.00E+00	2.61E-01	2.94E-01																						
	7.40E-01	4.06E-01	4.06E-01	2.98E-01																							
	1.14E-02	-3.68E-02	1.20E-01	7.29E-02																							
	7.88E-02	5.35714290e-02]																									
state=	[	1.40E+01	7.00E+00	2.50E-01	3.31E-01																						
	6.20E-01	3.33E-01	3.27E-01	2.44E-01																							
	-1.14E-02	3.68E-02	-1.20E-01	-7.29E-02																							
	-7.88E-02	-5.35714290e-02]																									
state=	[	1.30E+01	7.00E+00	2.61E-01	2.94E-01																						
	7.40E-01	4.06E-01	4.06E-01	2.98E-01																							
	1.14E-02	-3.68E-02	1.20E-01	7.29E-02																							
	7.88E-02	5.35714290e-02]																									
state=	[	1.40E+01	7.00E+00	2.50E-01	3.31E-01																						
	6.20E-01	3.33E-01	3.27E-01	2.44E-01																							
	-1.14E-02	3.68E-02	-1.20E-01	-7.29E-02																							
	-7.88E-02	-5.35714290e-02]																									
state=	[	1.30E+01	7.00E+00	2.61E-01	2.94E-01																						
	7.40E-01	4.06E-01	4.06E-01	2.98E-01																							
	1.14E-02	-3.68E-02	1.20E-01	7.29E-02																							
	7.88E-02	5.35714290e-02]																									
state=	[	1.40E+01	7.00E+00	2.50E-01	3.31E-01																						
	6.20E-01	3.33E-01	3.27E-01	2.44E-01																							
	-1.14E-02	3.68E-02	-1.20E-01	-7.29E-02																							
	-7.88E-02	-5.35714290e-02]																									
e=	9																										
state=	[	4	3	0.75568182	0.89570552	0.71875	0.49479167																				
	0.87828162	0.96428571	0.06818182	0.00613497	-0.06770833	0.04166667																					
	0.01909308	0.03571428]																									
state=	[	5	3	0.6875	0.88957055	0.78645833	0.453125																				
	0.85918854	0.92857143	-0.06818182	-0.00613497	0.06770833	-0.04166667																					
	-0.01909308	-0.03571428]																									
state=	[	6	3	0.52840909	0.79754601	0.80208333	0.40104167																				
	0.7398568	0.88690476	-0.15909091	-0.09202454	0.015625	-0.05208333																					
	-0.11933174	-0.04166667]																									
state=	[	7.00E+00	3.00E+00	4.60E-01	8.04E-01																						
	8.91E-01	4.32E-01	7.68E-01	8.39E-01																							
	-6.82E-02	6.13E-03	8.85E-02	3.13E-02																							
	2.86E-02	-4.76190480e-02]																									
state=	[	8	3	0.375	0.70552147	0.84895833	0.38020833																				
	0.65155131	0.77380952	-0.08522727	-0.09815951	-0.04166667	-0.05208333																					
	-0.11694511	-0.06547619]																									
state=	[	8	2	0.44318182	0.7607362	0.79166667	0.35416667																				
	0.66348449	0.71428571	0.06818182	0.05521472	-0.05729167	-0.02604167																					
	0.01193317	-0.05952381]																									
state=	[	9.00E+00	2.00E+00	4.49E-01	7.24E-01																						
	8.39E-01	3.59E-01	6.75E-01	6.55E-01																							
	5.68E-03	-3.68E-02	4.69E-02	5.21E-03																							
	1.19E-02	-5.95238090e-02]																									
state=	[	1.00E+01	2.00E+00	4.89E-01	6.50E-01																						
	9.38E-01	4.27E-01	7.40E-01	6.49E-01																							
	3.98E-02	-7.36E-02	9.90E-02	6.77E-02																							
	6.44E-02	-5.95238100e-03]																									
state=	[	9.00E+00	2.00E+00	4.49E-01	7.24E-01																						
	8.39E-01	3.59E-01	6.75E-01	6.55E-01																							
	-3.98E-02	7.36E-02	-9.90E-02	-6.77E-02																							
	-6.44E-02	5.95238100e-03]																									
state=	[	1.00E+01	2.00E+00	4.89E-01	6.50E-01																						
	9.38E-01	4.27E-01	7.40E-01	6.49E-01																							
	3.98E-02	-7.36E-02	9.90E-02	6.77E-02																							
	6.44E-02	-5.95238100e-03]																									
state=	[11.	2	0.44318182	0.50306748	0.83854167	0.34895833																					
	0.5823389	0.54166667	-0.04545455	-0.14723926	-0.09895833	-0.078125																					
	-0.1575179	-0.10714286]																									
state=	[12.	2	0.53409091	0.47852761	0.9375	0.421875																					
	0.68973747	0.51785714	0.09090909	-0.02453988	0.09895833	0.07291667																					
	0.10739857	-0.02380952]																									
state=	[13.	2	0.47727273	0.29447853	0.84375	0.36458333																					
	0.52505967	0.41666667	-0.05681818	-0.18404908	-0.09375	-0.05729167																					
	-0.1646778	-0.10119048]																									
state=	[	1.40E+01	2.00E+00	4.72E-01	2.94E-01																						
	8.49E-01	3.96E-01	5.39E-01	3.75E-01																							
	-5.68E-03	0.00E+00	5.21E-03	3.13E-02																							
	1.43E-02	-4.16666670e-02]																									
state=	[	1.40E+01	3.00E+00	5.00E-01	3.44E-01																						
	8.23E-01	3.59E-01	5.42E-01	3.04E-01																							
	2.84E-02	4.91E-02	-2.60E-02	-3.65E-02																							
	2.39E-03	-7.14285710e-02]																									
e=	10																										
state=	[	3	2	0.86931818	0.92638037	0.484375	0.41145833																				
	0.79236277	0.89285714	0.05681818	-0.01226994	-0.10416667	0.00520833																					
	-0.02625298	-0.02380952]																									
state=	[	4	2	0.8125	0.93865031	0.58854167	0.40625																				
	0.81861575	0.91666667	-0.05681818	0.01226994	0.10416667	-0.00520833																					
	0.02625298	0.02380952]																									
state=	[	5	2	0.72727273	0.88957055	0.61979167	0.328125																				
	0.74224344	0.80357143	-0.08522727	-0.04907975	0.03125	-0.078125																					
	-0.07637232	-0.11309524]																									
state=	[	6	2	0.55681818	0.80981595	0.70833333	0.328125																				
	0.68019093	0.76190476	-0.17045455	-0.0797546	0.08854167	0																					
	-0.06205251	-0.04166667]																									
state=	[7.00000000e+00	2.00E+00	5.63E-01	8.71E-01																							
	8.02E-01	4.01E-01	7.83E-01	7.98E-01																							
	5.68E-03	6.13E-02	9.38E-02	7.29E-02																							
	1.03E-01	3.57142860e-02]																									
state=	[	8	2	0.48295455	0.82822086	0.85416667	0.40104167																				
	0.75656325	0.75	-0.07954545	-0.04294478	0.05208333	0																					
	-0.02625298	-0.04761905]																									
state=	[	9.00E+00	2.00E+00	4.03E-01	7.12E-01																						
	8.70E-01	3.91E-01	6.80E-01	7.44E-01																							
	-7.95E-02	-1.17E-01	1.56E-02	-1.04E-02																							
	-7.64E-02	-5.95238100e-03]																									
state=	[10.	2	0.48295455	0.68711656	0.90104167	0.390625																					
	0.71837709	0.63095238	0.07954545	-0.02453988	0.03125	0																					
	0.03818616	-0.11309524]																									
state=	[	1.10E+01	2.00E+00	4.60E-01	5.52E-01																						
	9.06E-01	3.85E-01	6.56E-01	6.01E-01																							
	-2.27E-02	-1.35E-01	5.21E-03	-5.21E-03																							
	-6.21E-02	-2.97619050e-02]																									
state=	[12.	2	0.50568182	0.41717791	0.84895833	0.30729167																					
	0.56085919	0.41666667	0.04545455	-0.13496932	-0.05729167	-0.078125																					
	-0.09546539	-0.18452381]																									
episode:	10,	score:	0,	time	9																						
e=	11																										
state=	[	5	3	0.65909091	0.81595092	0.60416667	0.29166667																				
	0.66109785	0.78571429	0.14772727	0.04294478	-0.15625	-0.07291667																					
	-0.02625298	-0.07738095]																									
state=	[	6	3	0.51136364	0.77300614	0.76041667	0.36458333																				
	0.68735084	0.86309524	-0.14772727	-0.04294478	0.15625	0.07291667																					
	0.02625298	0.07738095]																									
state=	[	7	3	0.39204545	0.70552147	0.69791667	0.265625																				
	0.53699284	0.74404762	-0.11931818	-0.06748466	-0.0625	-0.09895833																					
	-0.150358	-0.11904762]																									
state=	[	8.00E+00	3.00E+00	3.98E-01	6.99E-01																						
	7.71E-01	2.92E-01	5.82E-01	6.73E-01																							
	5.68E-03	-6.13E-03	7.29E-02	2.60E-02																							
	4.53E-02	-7.14285710e-02]																									
state=	[	9	3	0.36931818	0.62576687	0.78125	0.28125																				
	0.54176611	0.61904762	-0.02840909	-0.07361963	0.01041667	-0.01041667																					
	-0.04057279	-0.05357143]																									
state=	[10.	3	0.42045455	0.60122699	0.89583333	0.38541667																					
	0.65393795	0.6547619	0.05113636	-0.02453988	0.11458333	0.10416667																					
	0.11217184	0.03571429]																									
state=	[	1.10E+01	3.00E+00	4.26E-01	3.99E-01																						
	8.54E-01	3.39E-01	5.37E-01	5.00E-01																							
	5.68E-03	-2.02E-01	-4.17E-02	-4.69E-02																							
	-1.17E-01	-1.54761905e-01]																									
state=	[12.	3	0.49431818	0.34969325	0.828125	0.296875																					
	0.51551313	0.36904762	0.06818182	-0.04907975	-0.02604167	-0.04166667																					
	-0.02147971	-0.13095238]																									
state=	[	1.30E+01	3.00E+00	4.55E-01	2.45E-01																						
	8.18E-01	3.28E-01	4.68E-01	3.57E-01																							
	-3.98E-02	-1.04E-01	-1.04E-02	3.13E-02																							
	-4.77E-02	-1.19047620e-02]																									
state=	[	1.40E+01	3.00E+00	3.86E-01	2.33E-01																						
	7.66E-01	2.76E-01	3.87E-01	2.80E-01																							
	-6.82E-02	-1.23E-02	-5.21E-02	-5.21E-02																							
	-8.11E-02	-7.73809520e-02]																									
state=	[	1.40E+01	4.00E+00	3.47E-01	3.01E-01																						
	7.55E-01	2.60E-01	3.84E-01	2.08E-01																							
	-3.98E-02	6.75E-02	-1.04E-02	-1.56E-02																							
	-2.39E-03	-7.14285720e-02]																									
state=	[13.	4	0.4375	0.26993865	0.84895833	0.359375																					
	0.49880668	0.35714286	0.09090909	-0.03067485	0.09375	0.09895833																					
	0.11455847	0.14880952]																									
state=	[14.	4	0.34659091	0.3006135	0.75520833	0.26041667																					
	0.38424821	0.20833333	-0.09090909	0.03067485	-0.09375	-0.09895833																					
	-0.11455847	-0.14880952]																									
state=	[13.	4	0.4375	0.26993865	0.84895833	0.359375																					
	0.49880668	0.35714286	0.09090909	-0.03067485	0.09375	0.09895833																					
	0.11455847	0.14880952]																									
state=	[14.	4	0.34659091	0.3006135	0.75520833	0.26041667																					
	0.38424821	0.20833333	-0.09090909	0.03067485	-0.09375	-0.09895833																					
	-0.11455847	-0.14880952]																									
state=	[13.	4	0.4375	0.26993865	0.84895833	0.359375																					
	0.49880668	0.35714286	0.09090909	-0.03067485	0.09375	0.09895833																					
	0.11455847	0.14880952]																									
state=	[14.	4	0.34659091	0.3006135	0.75520833	0.26041667																					
	0.38424821	0.20833333	-0.09090909	0.03067485	-0.09375	-0.09895833																					
	-0.11455847	-0.14880952]																									
e=	12																										
state=	[	2	5	0.69886364	0.55214724	0.51041667	0.703125																				
	0.72076372	0.79761905	0.17613636	0.01840491	-0.04166667	0.11979167																					
	0.11694511	-0.01785714]																									
state=	[	3	5	0.52272727	0.53374233	0.55208333	0.58333333																				
	0.60381862	0.81547619	-0.17613636	-0.01840491	0.04166667	-0.11979167																					
	-0.11694511	0.01785714]																									
state=	[	4	5	0.46022727	0.58282209	0.65104167	0.53125																				
	0.61813843	0.83928571	-0.0625	0.04907975	0.09895833	-0.05208333																					
	0.01431981	0.02380952]																									
state=	[	5	5	0.375	0.57055215	0.67708333	0.42708333																				
	0.54176611	0.79166667	-0.08522727	-0.01226994	0.02604167	-0.10416667																					
	-0.07637232	-0.04761905]																									
state=	[	6	5	0.3125	0.56441718	0.703125	0.31770833																				
	0.47494033	0.71428571	-0.0625	-0.00613497	0.02604167	-0.109375																					
	-0.06682578	-0.07738095]																									
state=	[	7.00E+00	5.00E+00	3.24E-01	5.83E-01																						
	7.71E-01	3.13E-01	5.16E-01	7.08E-01																							
	1.14E-02	1.84E-02	6.77E-02	-5.21E-03																							
	4.06E-02	-5.95238100e-03]																									
state=	[8.00000000e+00	5.00E+00	3.24E-01	5.89E-01																							
	8.70E-01	3.44E-01	5.78E-01	7.14E-01																							
	0.00E+00	6.13E-03	9.90E-02	3.13E-02																							
	6.21E-02	5.95238100e-03]																									
state=	[	9	5	0.42613636	0.57055215	0.9375	0.41666667																				
	0.6778043	0.67261905	0.10227273	-0.01840491	0.06770833	0.07291667																					
	0.10023866	-0.04166667]																									
state=	[	1.00E+01	5.00E+00	4.77E-01	4.97E-01																						
	9.27E-01	4.11E-01	6.63E-01	5.65E-01																							
	5.11E-02	-7.36E-02	-1.04E-02	-5.21E-03																							
	-1.43E-02	-1.07142858e-01]																									
state=	[11.	5	0.43181818	0.33128834	0.875	0.38541667																					
	0.54415274	0.45833333	-0.04545455	-0.16564417	-0.05208333	-0.02604167																					
	-0.11933174	-0.10714286]																									
state=	[12.	5	0.40909091	0.23312883	0.8125	0.35416667																					
	0.45346062	0.35119048	-0.02272727	-0.09815951	-0.0625	-0.03125																					
	-0.09069212	-0.10714286]																									
state=	[11.	5	0.43181818	0.33128834	0.875	0.38541667																					
	0.54415274	0.45833333	0.02272727	0.09815951	0.0625	0.03125																					
	0.09069212	0.10714286]																									
state=	[12.	5	0.40909091	0.23312883	0.8125	0.35416667																					
	0.45346062	0.35119048	-0.02272727	-0.09815951	-0.0625	-0.03125																					
	-0.09069212	-0.10714286]																									
state=	[	1.30E+01	5.00E+00	4.09E-01	3.25E-01																						
	8.23E-01	3.70E-01	5.01E-01	2.80E-01																							
	0.00E+00	9.20E-02	1.04E-02	1.56E-02																							
	4.77E-02	-7.14285710e-02]																									
state=	[	1.40E+01	5.00E+00	2.90E-01	3.25E-01																						
	6.67E-01	3.23E-01	3.58E-01	2.74E-01																							
	-1.19E-01	0.00E+00	-1.56E-01	-4.69E-02																							
	-1.43E-01	-5.95238100e-03]																									
state=	[1.30000000e+01	5.00E+00	4.09E-01	3.25E-01																							
	8.23E-01	3.70E-01	5.01E-01	2.80E-01																							
	1.19E-01	0.00E+00	1.56E-01	4.69E-02																							
	1.43E-01	5.95238100e-03]																									
state=	[	1.40E+01	5.00E+00	2.90E-01	3.25E-01																						
	6.67E-01	3.23E-01	3.58E-01	2.74E-01																							
	-1.19E-01	0.00E+00	-1.56E-01	-4.69E-02																							
	-1.43E-01	-5.95238100e-03]																									
state=	[	1.40E+01	6.00E+00	2.44E-01	3.13E-01																						
	7.03E-01	3.65E-01	3.70E-01	3.04E-01																							
	-4.55E-02	-1.23E-02	3.65E-02	4.17E-02																							
	1.19E-02	2.97619050e-02]																									
state=	[	1.40E+01	7.00E+00	2.22E-01	3.25E-01																						
	5.94E-01	3.28E-01	2.98E-01	2.56E-01																							
	-2.27E-02	1.23E-02	-1.09E-01	-3.65E-02																							
	-7.16E-02	-4.76190480e-02]																									
state=	[13.	7	0.28977273	0.36196319	0.765625	0.421875																					
	0.46300716	0.30357143	0.06818182	0.03680982	0.171875	0.09375																					
	0.1646778	0.04761905]																									
state=	[14.	7	0.22159091	0.32515337	0.59375	0.328125																					
	0.29832936	0.25595238	-0.06818182	-0.03680982	-0.171875	-0.09375																					
	-0.1646778	-0.04761905]																									
state=	[13.	7	0.28977273	0.36196319	0.765625	0.421875																					
	0.46300716	0.30357143	0.06818182	0.03680982	0.171875	0.09375																					
	0.1646778	0.04761905]																									
state=	[14.	7	0.22159091	0.32515337	0.59375	0.328125																					
	0.29832936	0.25595238	-0.06818182	-0.03680982	-0.171875	-0.09375																					
	-0.1646778	-0.04761905]																									
state=	[	1.40E+01	6.00E+00	2.44E-01	3.13E-01																						
	7.03E-01	3.65E-01	3.70E-01	3.04E-01																							
	2.27E-02	-1.23E-02	1.09E-01	3.65E-02																							
	7.16E-02	4.76190480e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	2ms/step	-	loss:	2.10E-04																				
e=	13																										
state=	[	1.30E+01	5.00E+00	3.01E-01	2.33E-01																						
	7.55E-01	3.18E-01	3.65E-01	2.74E-01																							
	3.98E-02	-6.75E-02	-5.21E-03	5.21E-03																							
	-9.55E-03	-5.95238100e-03]																									
state=	[	1.40E+01	5.00E+00	2.61E-01	3.01E-01																						
	7.60E-01	3.13E-01	3.75E-01	2.80E-01																							
	-3.98E-02	6.75E-02	5.21E-03	-5.21E-03																							
	9.55E-03	5.95238100e-03]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	132us/step	-	loss:	4.64E-05																				
e=	14																										
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	5	3	0.60795455	0.80981595	0.72916667	0.40625																				
	0.74701671	0.9047619	-0.07954545	-0.03680982	0.10416667	0.06770833																					
	0.03102625	0.07142857]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.14772727	0.05521472	-0.07291667	0.00520833																					
	0.05250597	-0.04761905]																									
state=	[	3	3	0.75	0.84662577	0.60416667	0.54166667																				
	0.82577566	0.9702381	-0.00568182	-0.01840491	-0.05208333	0.13020833																					
	0.02625298	0.11309524]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.00568182	0.01840491	0.05208333	-0.13020833																					
	-0.02625298	-0.11309524]																									
state=	[	5	3	0.60795455	0.80981595	0.72916667	0.40625																				
	0.74701671	0.9047619	-0.14772727	-0.05521472	0.07291667	-0.00520833																					
	-0.05250597	0.04761905]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.14772727	0.05521472	-0.07291667	0.00520833																					
	0.05250597	-0.04761905]																									
state=	[	3	3	0.75	0.84662577	0.60416667	0.54166667																				
	0.82577566	0.9702381	-0.00568182	-0.01840491	-0.05208333	0.13020833																					
	0.02625298	0.11309524]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.00568182	0.01840491	0.05208333	-0.13020833																					
	-0.02625298	-0.11309524]																									
state=	[	5	3	0.60795455	0.80981595	0.72916667	0.40625																				
	0.74701671	0.9047619	-0.14772727	-0.05521472	0.07291667	-0.00520833																					
	-0.05250597	0.04761905]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.14772727	0.05521472	-0.07291667	0.00520833																					
	0.05250597	-0.04761905]																									
state=	[	3	3	0.75	0.84662577	0.60416667	0.54166667																				
	0.82577566	0.9702381	-0.00568182	-0.01840491	-0.05208333	0.13020833																					
	0.02625298	0.11309524]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.00568182	0.01840491	0.05208333	-0.13020833																					
	-0.02625298	-0.11309524]																									
state=	[	5	3	0.60795455	0.80981595	0.72916667	0.40625																				
	0.74701671	0.9047619	-0.14772727	-0.05521472	0.07291667	-0.00520833																					
	-0.05250597	0.04761905]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.14772727	0.05521472	-0.07291667	0.00520833																					
	0.05250597	-0.04761905]																									
state=	[	3	3	0.75	0.84662577	0.60416667	0.54166667																				
	0.82577566	0.9702381	-0.00568182	-0.01840491	-0.05208333	0.13020833																					
	0.02625298	0.11309524]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.00568182	0.01840491	0.05208333	-0.13020833																					
	-0.02625298	-0.11309524]																									
state=	[	5	3	0.60795455	0.80981595	0.72916667	0.40625																				
	0.74701671	0.9047619	-0.14772727	-0.05521472	0.07291667	-0.00520833																					
	-0.05250597	0.04761905]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.14772727	0.05521472	-0.07291667	0.00520833																					
	0.05250597	-0.04761905]																									
state=	[	3	3	0.75	0.84662577	0.60416667	0.54166667																				
	0.82577566	0.9702381	-0.00568182	-0.01840491	-0.05208333	0.13020833																					
	0.02625298	0.11309524]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.00568182	0.01840491	0.05208333	-0.13020833																					
	-0.02625298	-0.11309524]																									
state=	[	5	3	0.60795455	0.80981595	0.72916667	0.40625																				
	0.74701671	0.9047619	-0.14772727	-0.05521472	0.07291667	-0.00520833																					
	-0.05250597	0.04761905]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.14772727	0.05521472	-0.07291667	0.00520833																					
	0.05250597	-0.04761905]																									
state=	[	3	3	0.75	0.84662577	0.60416667	0.54166667																				
	0.82577566	0.9702381	-0.00568182	-0.01840491	-0.05208333	0.13020833																					
	0.02625298	0.11309524]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.00568182	0.01840491	0.05208333	-0.13020833																					
	-0.02625298	-0.11309524]																									
state=	[	5	3	0.60795455	0.80981595	0.72916667	0.40625																				
	0.74701671	0.9047619	-0.14772727	-0.05521472	0.07291667	-0.00520833																					
	-0.05250597	0.04761905]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.14772727	0.05521472	-0.07291667	0.00520833																					
	0.05250597	-0.04761905]																									
state=	[	3	3	0.75	0.84662577	0.60416667	0.54166667																				
	0.82577566	0.9702381	-0.00568182	-0.01840491	-0.05208333	0.13020833																					
	0.02625298	0.11309524]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.00568182	0.01840491	0.05208333	-0.13020833																					
	-0.02625298	-0.11309524]																									
state=	[	5	3	0.60795455	0.80981595	0.72916667	0.40625																				
	0.74701671	0.9047619	-0.14772727	-0.05521472	0.07291667	-0.00520833																					
	-0.05250597	0.04761905]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.14772727	0.05521472	-0.07291667	0.00520833																					
	0.05250597	-0.04761905]																									
state=	[	3	3	0.75	0.84662577	0.60416667	0.54166667																				
	0.82577566	0.9702381	-0.00568182	-0.01840491	-0.05208333	0.13020833																					
	0.02625298	0.11309524]																									
state=	[	4	3	0.75568182	0.86503067	0.65625	0.41145833																				
	0.79952267	0.85714286	0.00568182	0.01840491	0.05208333	-0.13020833																					
	-0.02625298	-0.11309524]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.03977273	-0.00613497	-0.08854167	-0.04166667																					
	-0.07875895	0.04761905]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	5.00E+00	2.00E+00	6.88E-01	8.47E-01																						
	6.25E-01	3.39E-01	7.16E-01	8.33E-01																							
	-2.84E-02	-1.23E-02	5.73E-02	-3.13E-02																							
	-4.77E-03	-7.14285720e-02]																									
state=	[	6	2	0.625	0.85276074	0.70833333	0.34895833																				
	0.73508353	0.7797619	-0.0625	0.00613497	0.08333333	0.01041667																					
	0.01909308	-0.05357143]																									
state=	[	5	2	0.6875	0.84662577	0.625	0.33854167																				
	0.71599045	0.83333333	0.0625	-0.00613497	-0.08333333	-0.01041667																					
	-0.01909308	0.05357143]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	0.02840909	0.01226994	-0.05729167	0.03125																					
	0.00477327	0.07142857]																									
state=	[	3	2	0.86931818	0.95092025	0.54166667	0.46354167																				
	0.85202864	0.92857143	0.15340909	0.09202454	-0.02604167	0.09375																					
	0.13126492	0.02380952]																									
state=	[	4	2	0.71590909	0.85889571	0.56770833	0.36979167																				
	0.72076372	0.9047619	-0.15340909	-0.09202454	0.02604167	-0.09375																					
	-0.13126492	-0.02380952]																									
state=	[	4	1	0.80681818	0.95705522	0.53125	0.421875																				
	0.80429594	0.91071429	0.09090909	0.09815951	-0.03645833	0.05208333																					
	0.08353222	0.00595238]																									
state=	[	3	1	0.85227273	0.94478528	0.47395833	0.41145833																				
	0.7875895	0.92261905	0.04545455	-0.01226994	-0.05729167	-0.01041667																					
	-0.01670644	0.01190476]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.00568182	-0.06748466	-0.07291667	-0.046875																					
	-0.08353222	-0.06547619]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	2	1	0.84659091	0.87730061	0.40104167	0.36458333																				
	0.70405728	0.85714286	-0.08522727	-0.05521472	-0.06770833	-0.11979167																					
	-0.14319809	-0.05357143]																									
state=	[1.	1	0.93181818	0.93251534	0.46875	0.484375																					
	0.84725537	0.91071429	0.08522727	0.05521472	0.06770833	0.11979167																					
	0.14319809	0.05357143]																									
state=	[	1	2	0.83522727	0.83435583	0.421875	0.53645833																				
	0.77088305	0.92261905	-0.09659091	-0.09815951	-0.046875	0.05208333																					
	-0.07637231	0.01190476]																									
state=	[	1	3	0.875	0.83435583	0.46875	0.609375																				
	0.8424821	0.89880952	0.03977273	0	0.046875	0.07291667																					
	0.07159905	-0.02380952]																									
state=	[	0	3	0.82954545	0.78527607	0.4375	0.59895833																				
	0.78520286	0.91071429	-0.04545455	-0.04907975	-0.03125	-0.01041667																					
	-0.05727924	0.01190476]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.01704545	0.01226994	0.15104167	0.16666667																					
	0.1575179	0.05952381]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
state=	[0.	4	0.84659091	0.79754601	0.58854167	0.765625																					
	0.94272076	0.9702381	0.07954545	0.0797546	0.07291667	0.07291667																					
	0.13126492	0.04166667]																									
state=	[	1	4	0.76704545	0.71779141	0.515625	0.69270833																				
	0.81145585	0.92857143	-0.07954545	-0.0797546	-0.07291667	-0.07291667																					
	-0.13126492	-0.04166667]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	3.16E-06																				
e=	15																										
state=	[11.	4	0.48863636	0.44785276	0.92708333	0.421875																					
	0.65393795	0.52380952	0.02272727	0.14110429	0.05729167	0.02604167																					
	0.1026253	0.10119048]																									
state=	[11.	3	0.48863636	0.47852761	0.84895833	0.34895833																					
	0.59665871	0.48214286	0	0.03067485	-0.078125	-0.07291667																					
	-0.05727924	-0.04166667]																									
state=	[11.	2	0.45454545	0.54601227	0.90625	0.41145833																					
	0.66348449	0.61904762	-0.03409091	0.06748466	0.05729167	0.0625																					
	0.06682578	0.13690476]																									
state=	[	1.10E+01	1.00E+00	4.49E-01	5.95E-01																						
	8.96E-01	4.11E-01	6.75E-01	6.37E-01																							
	-5.68E-03	4.91E-02	-1.04E-02	0.00E+00																							
	1.19E-02	1.78571430e-02]																									
state=	[	1.10E+01	0.00E+00	5.23E-01	6.81E-01																						
	8.91E-01	4.01E-01	7.33E-01	5.83E-01																							
	7.39E-02	8.59E-02	-5.21E-03	-1.04E-02																							
	5.73E-02	-5.35714290e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	117us/step	-	loss:	3.14E-06																				
e=	16																										
state=	[	9	2	0.40340909	0.71165644	0.86979167	0.390625																				
	0.68019093	0.74404762	-0.07954545	0.02453988	-0.03125	0																					
	-0.03818616	0.11309524]																									
state=	[10.	2	0.48295455	0.68711656	0.90104167	0.390625																					
	0.71837709	0.63095238	0.07954545	-0.02453988	0.03125	0																					
	0.03818616	-0.11309524]																									
state=	[	1.10E+01	2.00E+00	4.60E-01	5.52E-01																						
	9.06E-01	3.85E-01	6.56E-01	6.01E-01																							
	-2.27E-02	-1.35E-01	5.21E-03	-5.21E-03																							
	-6.21E-02	-2.97619050e-02]																									
state=	[12.	2	0.50568182	0.41717791	0.84895833	0.30729167																					
	0.56085919	0.41666667	0.04545455	-0.13496932	-0.05729167	-0.078125																					
	-0.09546539	-0.18452381]																									
state=	[13.	2	0.50568182	0.31288344	0.890625	0.32291667																					
	0.54653938	0.38095238	0	-0.10429448	0.04166667	0.015625																					
	-0.01431981	-0.03571429]																									
state=	[14.	2	0.45454545	0.26993865	0.86979167	0.29166667																					
	0.48448687	0.30952381	-0.05113636	-0.04294479	-0.02083333	-0.03125																					
	-0.06205251	-0.07142857]																									
state=	[	1.40E+01	3.00E+00	4.43E-01	3.07E-01																						
	8.39E-01	2.76E-01	4.73E-01	2.56E-01																							
	-1.14E-02	3.68E-02	-3.13E-02	-1.56E-02																							
	-1.19E-02	-5.35714290e-02]																									
state=	[14.	4	0.29545455	0.28220859	0.80208333	0.29166667																					
	0.39140812	0.28571429	-0.14772727	-0.02453988	-0.03645833	0.015625																					
	-0.08114558	0.0297619	]																								
state=	[14.	5	0.22727273	0.25153374	0.69270833	0.25																					
	0.28162291	0.21428571	-0.06818182	-0.03067485	-0.109375	-0.04166667																					
	-0.1097852	-0.07142857]																									
state=	[	1.40E+01	6.00E+00	2.22E-01	3.01E-01																						
	7.14E-01	3.23E-01	3.41E-01	2.80E-01																							
	-5.68E-03	4.91E-02	2.08E-02	7.29E-02																							
	5.97E-02	6.54761910e-02]																									
state=	[14.	7	0.1875	0.28220859	0.60416667	0.29166667																					
	0.25536993	0.22023809	-0.03409091	-0.01840491	-0.109375	-0.03125																					
	-0.08591885	-0.05952381]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.79E-06																				
e=	17																										
state=	[	1.00E+01	1.00E+00	4.55E-01	7.24E-01																						
	9.06E-01	4.17E-01	7.35E-01	7.02E-01																							
	-6.25E-02	9.20E-02	5.21E-03	4.69E-02																							
	3.34E-02	1.42857142e-01]																									
state=	[	9.00E+00	1.00E+00	4.83E-01	8.22E-01																						
	8.70E-01	4.11E-01	7.66E-01	7.08E-01																							
	2.84E-02	9.82E-02	-3.65E-02	-5.21E-03																							
	3.10E-02	5.95238100e-03]																									
state=	[	8.00E+00	1.00E+00	4.94E-01	8.16E-01																						
	7.71E-01	3.59E-01	6.99E-01	6.96E-01																							
	1.14E-02	-6.13E-03	-9.90E-02	-5.21E-02																							
	-6.68E-02	-1.19047620e-02]																									
state=	[	8.00E+00	2.00E+00	4.77E-01	8.22E-01																						
	8.75E-01	4.22E-01	7.71E-01	7.80E-01																							
	-1.70E-02	6.13E-03	1.04E-01	6.25E-02																							
	7.16E-02	8.33333340e-02]																									
state=	[	7	2	0.50568182	0.79754601	0.74479167	0.33854167																				
	0.67541766	0.76190476	0.02840909	-0.02453988	-0.13020833	-0.08333333																					
	-0.09546539	-0.01785714]																									
state=	[	6	2	0.5625	0.81595092	0.703125	0.359375																				
	0.69689738	0.8452381	0.05681818	0.01840491	-0.04166667	0.02083333																					
	0.02147971	0.08333333]																									
state=	[	5	2	0.73295455	0.93251534	0.69791667	0.421875																				
	0.84009546	0.91666667	0.17045455	0.11656442	-0.00520833	0.0625																					
	0.14319809	0.07142857]																									
state=	[	4	2	0.80681818	0.95092025	0.609375	0.42708333																				
	0.84009546	0.93452381	0.07386364	0.01840491	-0.08854167	0.00520833																					
	0	0.01785714]																									
state=	[	3	2	0.8125	0.92638037	0.546875	0.4375																				
	0.80906921	0.95833333	0.00568182	-0.02453988	-0.0625	0.01041667																					
	-0.03102625	0.02380952]																									
state=	[	2	2	0.81818182	0.86503067	0.421875	0.41145833																				
	0.71837709	0.88690476	0.00568182	-0.06134969	-0.125	-0.02604167																					
	-0.09069212	-0.07142857]																									
state=	[	1	2	0.91477273	0.86503067	0.41145833	0.515625																				
	0.80190931	0.86309524	0.09659091	0	-0.01041667	0.10416667																					
	0.08353222	-0.02380952]																									
state=	[	0	2	0.875	0.8404908	0.390625	0.5																				
	0.75894988	0.86904762	-0.03977273	-0.02453988	-0.02083333	-0.015625																					
	-0.04295943	0.00595238]																									
state=	[0.	3	0.91477273	0.86503067	0.48958333	0.66666667																					
	0.90692124	0.92857143	0.03977273	0.02453988	0.09895833	0.16666667																					
	0.14797136	0.05952381]																									
state=	[	0	4	0.82386364	0.74846626	0.515625	0.69270833																				
	0.84725537	0.9047619	-0.09090909	-0.11656442	0.02604167	0.02604167																					
	-0.05966587	-0.02380952]																									
state=	[	0	5	0.78977273	0.70552147	0.66145833	0.84895833																				
	0.95465394	0.95833333	-0.03409091	-0.04294479	0.14583333	0.15625																					
	0.10739857	0.05357143]																									
state=	[	0	6	0.61931818	0.52760736	0.703125	0.890625																				
	0.85202864	0.95833333	-0.17045455	-0.17791411	0.04166667	0.04166667																					
	-0.1026253	0	]																								
state=	[	0.00E+00	7.00E+00	5.57E-01	4.29E-01																						
	7.86E-01	9.58E-01	8.57E-01	9.23E-01																							
	-6.25E-02	-9.82E-02	8.33E-02	6.77E-02																							
	4.77E-03	-3.57142850e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.09E-06																				
e=	18																										
state=	[	6.00E+00	4.00E+00	4.43E-01	7.30E-01																						
	7.45E-01	3.28E-01	6.18E-01	8.04E-01																							
	-5.68E-02	-6.13E-02	6.25E-02	4.17E-02																							
	0.00E+00	-5.95238100e-03]																									
state=	[	6.00E+00	3.00E+00	5.00E-01	7.91E-01																						
	6.82E-01	2.86E-01	6.18E-01	8.10E-01																							
	5.68E-02	6.13E-02	-6.25E-02	-4.17E-02																							
	0.00E+00	5.95238100e-03]																									
state=	[	6	2	0.44318182	0.73619632	0.53125	0.17708333																				
	0.45346062	0.68452381	-0.05681818	-0.05521472	-0.15104167	-0.109375																					
	-0.1646778	-0.125	]																								
state=	[	6	1	0.57386364	0.8404908	0.47916667	0.28645833																				
	0.575179	0.76785714	0.13068182	0.10429448	-0.05208333	0.109375																					
	0.12171838	0.08333333]																									
state=	[	6.00E+00	0.00E+00	5.80E-01	8.40E-01																						
	3.54E-01	2.86E-01	5.20E-01	7.20E-01																							
	5.68E-03	0.00E+00	-1.25E-01	0.00E+00																							
	-5.49E-02	-4.76190480e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	6.97E-07																				
e=	19																										
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	-0.02840909	0.01840491	0.02083333	0.02604167																					
	0.01670644	-0.01190476]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
state=	[	3	0	0.86363636	0.96319018	0.45833333	0.421875																				
	0.79713604	0.88095238	0.02840909	-0.01840491	-0.02083333	-0.02604167																					
	-0.01670644	0.01190476]																									
state=	[	3	1	0.90340909	0.96932515	0.453125	0.375																				
	0.79236277	0.8452381	0.03977273	0.00613497	-0.00520833	-0.046875																					
	-0.00477327	-0.03571429]																									
state=	[	3	0	0.86363636	0.96319018	0.45833333	0.421875																				
	0.79713604	0.88095238	-0.03977273	-0.00613497	0.00520833	0.046875																					
	0.00477327	0.03571429]																									
state=	[	3	1	0.90340909	0.96932515	0.453125	0.375																				
	0.79236277	0.8452381	0.03977273	0.00613497	-0.00520833	-0.046875																					
	-0.00477327	-0.03571429]																									
state=	[	3	0	0.86363636	0.96319018	0.45833333	0.421875																				
	0.79713604	0.88095238	-0.03977273	-0.00613497	0.00520833	0.046875																					
	0.00477327	0.03571429]																									
state=	[	3	1	0.90340909	0.96932515	0.453125	0.375																				
	0.79236277	0.8452381	0.03977273	0.00613497	-0.00520833	-0.046875																					
	-0.00477327	-0.03571429]																									
state=	[	3	0	0.86363636	0.96319018	0.45833333	0.421875																				
	0.79713604	0.88095238	-0.03977273	-0.00613497	0.00520833	0.046875																					
	0.00477327	0.03571429]																									
state=	[	3	1	0.90340909	0.96932515	0.453125	0.375																				
	0.79236277	0.8452381	0.03977273	0.00613497	-0.00520833	-0.046875																					
	-0.00477327	-0.03571429]																									
state=	[	3	0	0.86363636	0.96319018	0.45833333	0.421875																				
	0.79713604	0.88095238	-0.03977273	-0.00613497	0.00520833	0.046875																					
	0.00477327	0.03571429]																									
state=	[	3	1	0.90340909	0.96932515	0.453125	0.375																				
	0.79236277	0.8452381	0.03977273	0.00613497	-0.00520833	-0.046875																					
	-0.00477327	-0.03571429]																									
state=	[	3	0	0.86363636	0.96319018	0.45833333	0.421875																				
	0.79713604	0.88095238	-0.03977273	-0.00613497	0.00520833	0.046875																					
	0.00477327	0.03571429]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	-0.02840909	0.01840491	0.02083333	0.02604167																					
	0.01670644	-0.01190476]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
state=	[	4	1	0.82386364	0.96319018	0.52604167	0.42708333																				
	0.81384248	0.91071429	-0.01136364	-0.01840491	0.046875	-0.02083333																					
	0	0.04166667]																									
state=	[	4	0	0.83522727	0.98159509	0.47916667	0.44791667																				
	0.81384248	0.86904762	0.01136364	0.01840491	-0.046875	0.02083333																					
	0	-0.04166667]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	4.12E-07																				
e=	20																										
state=	[14.	7	0.23295455	0.34355828	0.671875	0.3125																					
	0.33890215	0.21428571	0	0	0	0																					
	0	0	]																								
episode:	20,	score:	0,	time	0																						
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	3.49E-07																				
e=	21																										
state=	[12.	2	0.40909091	0.35582822	0.84895833	0.27604167																					
	0.48210024	0.45238095	0.06818182	-0.09202454	0.046875	0.0625																					
	0.04295943	-0.04761905]																									
state=	[	1.30E+01	2.00E+00	3.98E-01	2.02E-01																						
	7.60E-01	1.93E-01	3.39E-01	2.98E-01																							
	-1.14E-02	-1.53E-01	-8.85E-02	-8.33E-02																							
	-1.43E-01	-1.54761904e-01]																									
state=	[1.20000000e+01	2.00E+00	4.09E-01	3.56E-01																							
	8.49E-01	2.76E-01	4.82E-01	4.52E-01																							
	1.14E-02	1.53E-01	8.85E-02	8.33E-02																							
	1.43E-01	1.54761904e-01]																									
state=	[11.	2	0.34090909	0.44785276	0.80208333	0.21354167																					
	0.43914081	0.5	-0.06818182	0.09202454	-0.046875	-0.0625																					
	-0.04295943	0.04761905]																									
state=	[12.	2	0.40909091	0.35582822	0.84895833	0.27604167																					
	0.48210024	0.45238095	0.06818182	-0.09202454	0.046875	0.0625																					
	0.04295943	-0.04761905]																									
state=	[	1.30E+01	2.00E+00	3.98E-01	2.02E-01																						
	7.60E-01	1.93E-01	3.39E-01	2.98E-01																							
	-1.14E-02	-1.53E-01	-8.85E-02	-8.33E-02																							
	-1.43E-01	-1.54761904e-01]																									
state=	[1.20000000e+01	2.00E+00	4.09E-01	3.56E-01																							
	8.49E-01	2.76E-01	4.82E-01	4.52E-01																							
	1.14E-02	1.53E-01	8.85E-02	8.33E-02																							
	1.43E-01	1.54761904e-01]																									
state=	[11.	2	0.34090909	0.44785276	0.80208333	0.21354167																					
	0.43914081	0.5	-0.06818182	0.09202454	-0.046875	-0.0625																					
	-0.04295943	0.04761905]																									
state=	[12.	2	0.40909091	0.35582822	0.84895833	0.27604167																					
	0.48210024	0.45238095	0.06818182	-0.09202454	0.046875	0.0625																					
	0.04295943	-0.04761905]																									
state=	[	1.30E+01	2.00E+00	3.98E-01	2.02E-01																						
	7.60E-01	1.93E-01	3.39E-01	2.98E-01																							
	-1.14E-02	-1.53E-01	-8.85E-02	-8.33E-02																							
	-1.43E-01	-1.54761904e-01]																									
state=	[13.	3	0.47159091	0.25153374	0.83854167	0.23958333																					
	0.44630072	0.27380952	0.07386364	0.04907975	0.078125	0.046875																					
	0.10739857	-0.02380952]																									
state=	[12.	3	0.40340909	0.26380368	0.75520833	0.19791667																					
	0.36515513	0.31547619	-0.06818182	0.01226994	-0.08333333	-0.04166667																					
	-0.08114558	0.04166667]																									
state=	[	1.30E+01	3.00E+00	4.72E-01	2.52E-01																						
	8.39E-01	2.40E-01	4.46E-01	2.74E-01																							
	6.82E-02	-1.23E-02	8.33E-02	4.17E-02																							
	8.11E-02	-4.16666660e-02]																									
state=	[14.	3	0.48863636	0.35582822	0.875	0.40104167																					
	0.58472554	0.35714286	0.01704545	0.10429448	0.03645833	0.16145833																					
	0.13842482	0.08333333]																									
state=	[13.	3	0.47159091	0.25153374	0.83854167	0.23958333																					
	0.44630072	0.27380952	-0.01704545	-0.10429448	-0.03645833	-0.16145833																					
	-0.13842482	-0.08333333]																									
state=	[12.	3	0.40340909	0.26380368	0.75520833	0.19791667																					
	0.36515513	0.31547619	-0.06818182	0.01226994	-0.08333333	-0.04166667																					
	-0.08114558	0.04166667]																									
state=	[	1.30E+01	3.00E+00	4.72E-01	2.52E-01																						
	8.39E-01	2.40E-01	4.46E-01	2.74E-01																							
	6.82E-02	-1.23E-02	8.33E-02	4.17E-02																							
	8.11E-02	-4.16666660e-02]																									
state=	[14.	3	0.48863636	0.35582822	0.875	0.40104167																					
	0.58472554	0.35714286	0.01704545	0.10429448	0.03645833	0.16145833																					
	0.13842482	0.08333333]																									
state=	[13.	3	0.47159091	0.25153374	0.83854167	0.23958333																					
	0.44630072	0.27380952	-0.01704545	-0.10429448	-0.03645833	-0.16145833																					
	-0.13842482	-0.08333333]																									
state=	[12.	3	0.40340909	0.26380368	0.75520833	0.19791667																					
	0.36515513	0.31547619	-0.06818182	0.01226994	-0.08333333	-0.04166667																					
	-0.08114558	0.04166667]																									
state=	[	1.30E+01	3.00E+00	4.72E-01	2.52E-01																						
	8.39E-01	2.40E-01	4.46E-01	2.74E-01																							
	6.82E-02	-1.23E-02	8.33E-02	4.17E-02																							
	8.11E-02	-4.16666660e-02]																									
state=	[14.	3	0.48863636	0.35582822	0.875	0.40104167																					
	0.58472554	0.35714286	0.01704545	0.10429448	0.03645833	0.16145833																					
	0.13842482	0.08333333]																									
state=	[13.	3	0.47159091	0.25153374	0.83854167	0.23958333																					
	0.44630072	0.27380952	-0.01704545	-0.10429448	-0.03645833	-0.16145833																					
	-0.13842482	-0.08333333]																									
state=	[12.	3	0.40340909	0.26380368	0.75520833	0.19791667																					
	0.36515513	0.31547619	-0.06818182	0.01226994	-0.08333333	-0.04166667																					
	-0.08114558	0.04166667]																									
state=	[	1.30E+01	3.00E+00	4.72E-01	2.52E-01																						
	8.39E-01	2.40E-01	4.46E-01	2.74E-01																							
	6.82E-02	-1.23E-02	8.33E-02	4.17E-02																							
	8.11E-02	-4.16666660e-02]																									
state=	[14.	3	0.48863636	0.35582822	0.875	0.40104167																					
	0.58472554	0.35714286	0.01704545	0.10429448	0.03645833	0.16145833																					
	0.13842482	0.08333333]																									
state=	[13.	3	0.47159091	0.25153374	0.83854167	0.23958333																					
	0.44630072	0.27380952	-0.01704545	-0.10429448	-0.03645833	-0.16145833																					
	-0.13842482	-0.08333333]																									
state=	[12.	3	0.40340909	0.26380368	0.75520833	0.19791667																					
	0.36515513	0.31547619	-0.06818182	0.01226994	-0.08333333	-0.04166667																					
	-0.08114558	0.04166667]																									
state=	[	1.30E+01	3.00E+00	4.72E-01	2.52E-01																						
	8.39E-01	2.40E-01	4.46E-01	2.74E-01																							
	6.82E-02	-1.23E-02	8.33E-02	4.17E-02																							
	8.11E-02	-4.16666660e-02]																									
state=	[13.	2	0.39772727	0.20245399	0.76041667	0.19270833																					
	0.33890215	0.29761905	-0.07386364	-0.04907975	-0.078125	-0.046875																					
	-0.10739857	0.02380952]																									
state=	[14.	2	0.52840909	0.34355828	0.90104167	0.421875																					
	0.61813843	0.38690476	0.13068182	0.14110429	0.140625	0.22916667																					
	0.27923628	0.08928571]																									
state=	[13.	2	0.39772727	0.20245399	0.76041667	0.19270833																					
	0.33890215	0.29761905	-0.13068182	-0.14110429	-0.140625	-0.22916667																					
	-0.27923628	-0.08928571]																									
state=	[1.20000000e+01	2.00E+00	4.09E-01	3.56E-01																							
	8.49E-01	2.76E-01	4.82E-01	4.52E-01																							
	1.14E-02	1.53E-01	8.85E-02	8.33E-02																							
	1.43E-01	1.54761904e-01]																									
state=	[11.	2	0.34090909	0.44785276	0.80208333	0.21354167																					
	0.43914081	0.5	-0.06818182	0.09202454	-0.046875	-0.0625																					
	-0.04295943	0.04761905]																									
state=	[12.	2	0.40909091	0.35582822	0.84895833	0.27604167																					
	0.48210024	0.45238095	0.06818182	-0.09202454	0.046875	0.0625																					
	0.04295943	-0.04761905]																									
state=	[	1.30E+01	2.00E+00	3.98E-01	2.02E-01																						
	7.60E-01	1.93E-01	3.39E-01	2.98E-01																							
	-1.14E-02	-1.53E-01	-8.85E-02	-8.33E-02																							
	-1.43E-01	-1.54761904e-01]																									
state=	[1.20000000e+01	2.00E+00	4.09E-01	3.56E-01																							
	8.49E-01	2.76E-01	4.82E-01	4.52E-01																							
	1.14E-02	1.53E-01	8.85E-02	8.33E-02																							
	1.43E-01	1.54761904e-01]																									
state=	[11.	2	0.34090909	0.44785276	0.80208333	0.21354167																					
	0.43914081	0.5	-0.06818182	0.09202454	-0.046875	-0.0625																					
	-0.04295943	0.04761905]																									
state=	[12.	2	0.40909091	0.35582822	0.84895833	0.27604167																					
	0.48210024	0.45238095	0.06818182	-0.09202454	0.046875	0.0625																					
	0.04295943	-0.04761905]																									
state=	[	1.30E+01	2.00E+00	3.98E-01	2.02E-01																						
	7.60E-01	1.93E-01	3.39E-01	2.98E-01																							
	-1.14E-02	-1.53E-01	-8.85E-02	-8.33E-02																							
	-1.43E-01	-1.54761904e-01]																									
state=	[1.20000000e+01	2.00E+00	4.09E-01	3.56E-01																							
	8.49E-01	2.76E-01	4.82E-01	4.52E-01																							
	1.14E-02	1.53E-01	8.85E-02	8.33E-02																							
	1.43E-01	1.54761904e-01]																									
state=	[11.	2	0.34090909	0.44785276	0.80208333	0.21354167																					
	0.43914081	0.5	-0.06818182	0.09202454	-0.046875	-0.0625																					
	-0.04295943	0.04761905]																									
state=	[12.	2	0.40909091	0.35582822	0.84895833	0.27604167																					
	0.48210024	0.45238095	0.06818182	-0.09202454	0.046875	0.0625																					
	0.04295943	-0.04761905]																									
state=	[	1.30E+01	2.00E+00	3.98E-01	2.02E-01																						
	7.60E-01	1.93E-01	3.39E-01	2.98E-01																							
	-1.14E-02	-1.53E-01	-8.85E-02	-8.33E-02																							
	-1.43E-01	-1.54761904e-01]																									
state=	[1.20000000e+01	2.00E+00	4.09E-01	3.56E-01																							
	8.49E-01	2.76E-01	4.82E-01	4.52E-01																							
	1.14E-02	1.53E-01	8.85E-02	8.33E-02																							
	1.43E-01	1.54761904e-01]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	6.82E-02	1.29E-01	1.04E-02	0.00E+00																							
	8.35E-02	-1.19047620e-02]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	2.27E-02	4.91E-02	-5.21E-02	-3.65E-02																							
	-1.19E-02	-4.16666670e-02]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[14.	0	0.49431818	0.33742331	0.921875	0.44270833																					
	0.62052506	0.48809524	0.02272727	-0.04294478	0.08854167	0.18229167																					
	0.11694511	0.10119048]																									
state=	[13.	0	0.47159091	0.3803681	0.83333333	0.26041667																					
	0.50357995	0.38690476	-0.02272727	0.04294478	-0.08854167	-0.18229167																					
	-0.11694511	-0.10119048]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.30E+01	0.00E+00	4.72E-01	3.80E-01																						
	8.33E-01	2.60E-01	5.04E-01	3.87E-01																							
	5.68E-03	-1.53E-01	-5.21E-02	-3.65E-02																							
	-9.79E-02	-1.19047619e-01]																									
state=	[	1.20E+01	0.00E+00	4.66E-01	5.34E-01																						
	8.85E-01	2.97E-01	6.01E-01	5.06E-01																							
	-5.68E-03	1.53E-01	5.21E-02	3.65E-02																							
	9.79E-02	1.19047619e-01]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	1.14E-02	-4.91E-02	-2.60E-02	-2.08E-02																							
	-3.58E-02	-6.54761910e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
state=	[11.	1	0.3125	0.47239264	0.73958333	0.171875																					
	0.38902148	0.48214286	-0.16477273	-0.01226994	-0.11979167	-0.10416667																					
	-0.17661098	0.04166667]																									
state=	[12.	1	0.47727273	0.48466258	0.859375	0.27604167																					
	0.56563246	0.44047619	0.16477273	0.01226994	0.11979167	0.10416667																					
	0.17661098	-0.04166667]																									
state=	[	1.30E+01	1.00E+00	4.49E-01	3.31E-01																						
	8.85E-01	2.97E-01	5.16E-01	4.29E-01																							
	-2.84E-02	-1.53E-01	2.60E-02	2.08E-02																							
	-5.01E-02	-1.19047610e-02]																									
state=	[	1.20E+01	1.00E+00	4.77E-01	4.85E-01																						
	8.59E-01	2.76E-01	5.66E-01	4.40E-01																							
	2.84E-02	1.53E-01	-2.60E-02	-2.08E-02																							
	5.01E-02	1.19047610e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.98E-07																				
e=	22																										
state=	[	9	7	0.45454545	0.32515337	0.85416667	0.36458333																				
	0.53221957	0.47619048	-0.01136364	-0.09202454	-0.05208333	-0.04166667																					
	-0.08353222	-0.08333333]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.98E-07																				
e=	23																										
state=	[9.	1	0.48295455	0.82208589	0.86979167	0.41145833																					
	0.76610979	0.70833333	0.06818182	0.07361963	0.09895833	0.05208333																					
	0.12649165	0.02380952]																									
state=	[	9	0	0.41477273	0.74846626	0.77083333	0.359375																				
	0.63961814	0.68452381	-0.06818182	-0.07361963	-0.09895833	-0.05208333																					
	-0.12649165	-0.02380952]																									
state=	[9.	1	0.48295455	0.82208589	0.86979167	0.41145833																					
	0.76610979	0.70833333	0.06818182	0.07361963	0.09895833	0.05208333																					
	0.12649165	0.02380952]																									
state=	[	9	0	0.41477273	0.74846626	0.77083333	0.359375																				
	0.63961814	0.68452381	-0.06818182	-0.07361963	-0.09895833	-0.05208333																					
	-0.12649165	-0.02380952]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	140us/step	-	loss:	1.21E-07																				
e=	24																										
state=	[	8	4	0.35795455	0.66871166	0.875	0.375																				
	0.63961814	0.76785714	-0.03977273	-0.03067485	0.10416667	0.08333333																					
	0.05727924	0.09523809]																									
state=	[	7.00E+00	4.00E+00	4.26E-01	7.36E-01																						
	8.39E-01	3.44E-01	6.63E-01	7.74E-01																							
	6.82E-02	6.75E-02	-3.65E-02	-3.13E-02																							
	2.39E-02	5.95238100e-03]																									
state=	[	6	4	0.46590909	0.6993865	0.76041667	0.34375																				
	0.6300716	0.79166667	0.03977273	-0.03680982	-0.078125	0																					
	-0.03341289	0.01785714]																									
state=	[	6	5	0.375	0.64417178	0.84895833	0.45833333																				
	0.66348449	0.83928571	-0.09090909	-0.05521472	0.08854167	0.11458333																					
	0.03341289	0.04761905]																									
state=	[	5.00E+00	5.00E+00	4.38E-01	6.38E-01																						
	7.60E-01	5.05E-01	6.68E-01	8.63E-01																							
	6.25E-02	-6.13E-03	-8.85E-02	4.69E-02																							
	4.77E-03	2.38095240e-02]																									
state=	[	6.00E+00	5.00E+00	3.75E-01	6.44E-01																						
	8.49E-01	4.58E-01	6.63E-01	8.39E-01																							
	-6.25E-02	6.13E-03	8.85E-02	-4.69E-02																							
	-4.77E-03	-2.38095240e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	102us/step	-	loss:	1.14E-07																				
e=	25																										
state=	[8.	6	0.39772727	0.48466258	0.84375	0.32291667																					
	0.54653938	0.58333333	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	8.96E-08																				
e=	26																										
state=	[10.	7	0.38636364	0.12883436	0.75520833	0.20833333																					
	0.31026253	0.17261905	0.01136364	-0.11042945	-0.03645833	-0.01041667																					
	-0.05966587	-0.20833333]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	140us/step	-	loss:	5.75E-08																				
e=	27																										
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[	1.30E+01	6.00E+00	3.52E-01	3.25E-01																						
	7.60E-01	3.59E-01	4.44E-01	2.38E-01																							
	2.27E-02	-6.75E-02	-1.04E-02	-4.17E-02																							
	-4.06E-02	-8.33333330e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	6.14E-08																				
e=	28																										
state=	[14.	0	0.51704545	0.35582822	0.93229167	0.41666667																					
	0.6300716	0.4702381	0.07386364	0.08588957	0.078125	0.05729167																					
	0.12649165	0.07142857]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	4.70E-08																				
e=	29																										
state=	[14.	2	0.45454545	0.26993865	0.86979167	0.29166667																					
	0.48448687	0.30952381	-0.05113636	-0.04294479	-0.02083333	-0.03125																					
	-0.06205251	-0.07142857]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[	1.40E+01	2.00E+00	4.55E-01	2.70E-01																						
	8.70E-01	2.92E-01	4.84E-01	3.10E-01																							
	-2.84E-02	-1.23E-02	1.56E-02	3.65E-02																							
	7.16E-03	2.38095240e-02]																									
state=	[	1.40E+01	1.00E+00	4.83E-01	2.82E-01																						
	8.54E-01	2.55E-01	4.77E-01	2.86E-01																							
	2.84E-02	1.23E-02	-1.56E-02	-3.65E-02																							
	-7.16E-03	-2.38095240e-02]																									
state=	[14.	0	0.41477273	0.23312883	0.796875	0.22916667																					
	0.39140812	0.3452381	-0.06818182	-0.04907976	-0.05729167	-0.02604167																					
	-0.08591885	0.05952381]																									
state=	[13.	0	0.47727273	0.41104294	0.91666667	0.34375																					
	0.59427208	0.5	0.0625	0.17791411	0.11979167	0.11458333																					
	0.20286396	0.1547619	]																								
state=	[	1.20E+01	0.00E+00	5.28E-01	5.77E-01																						
	9.06E-01	3.70E-01	6.87E-01	5.30E-01																							
	5.11E-02	1.66E-01	-1.04E-02	2.60E-02																							
	9.31E-02	2.97619050e-02]																									
state=	[	1.30E+01	0.00E+00	4.77E-01	4.11E-01																						
	9.17E-01	3.44E-01	5.94E-01	5.00E-01																							
	-5.11E-02	-1.66E-01	1.04E-02	-2.60E-02																							
	-9.31E-02	-2.97619050e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	4.02E-08																				
e=	30																										
state=	[	4	3	0.71590909	0.7791411	0.46875	0.30208333																				
	0.61336515	0.76190476	0.13068182	0	-0.11979167	0																					
	0	-0.08928571]																									
episode:	30,	score:	0,	time	0																						
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	3.56E-08																				
e=	31																										
state=	[	5	1	0.72727273	0.93251534	0.60416667	0.43229167																				
	0.79952267	0.89880952	-0.00568182	-0.00613497	0.08854167	-0.00520833																					
	0.03341289	0.03571429]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	3.43E-08																				
e=	32																										
state=	[1.	1	0.94886364	0.90797546	0.42708333	0.42708333																					
	0.79952267	0.83333333	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	117us/step	-	loss:	3.36E-08																				
e=	33																										
state=	[0.	2	0.90909091	0.87116564	0.42708333	0.515625																					
	0.80906921	0.86904762	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	3.57E-08																				
e=	34																										
state=	[	9	1	0.47727273	0.79754601	0.84375	0.390625																				
	0.7326969	0.66666667	-0.02272727	-0.03067485	0.06770833	0.02083333																					
	0.01909308	-0.03571428]																									
state=	[	8	1	0.5	0.82822086	0.77604167	0.36979167																				
	0.71360382	0.70238095	0.02272727	0.03067485	-0.06770833	-0.02083333																					
	-0.01909308	0.03571428]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	2.57E-08																				
e=	35																										
state=	[	4	6	0.50568182	0.61349693	0.84375	0.671875																				
	0.80190931	0.80952381	0.13636364	0.11042945	-0.09895833	-0.13541667																					
	-0.0071599	-0.05952381]																									
state=	[	4	7	0.36931818	0.50306748	0.94270833	0.80729167																				
	0.80906921	0.86904762	-0.13636364	-0.11042945	0.09895833	0.13541667																					
	0.0071599	0.05952381]																									
state=	[	3	7	0.43181818	0.44171779	0.82291667	0.77604167																				
	0.74224344	0.79761905	0.0625	-0.06134969	-0.11979167	-0.03125																					
	-0.06682578	-0.07142857]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	3.16E-08																				
e=	36																										
state=	[3.	1	0.85227273	0.93251534	0.4375	0.375																					
	0.74940334	0.89880952	0.01704545	0.06134969	0.08333333	0.09375																					
	0.11217184	0.08928571]																									
state=	[	4	1	0.83522727	0.93251534	0.44791667	0.33854167																				
	0.73031026	0.80357143	-0.01704545	0	0.01041667	-0.03645833																					
	-0.01909308	-0.0952381	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	2.85E-08																				
e=	37																										
state=	[	5	0	0.71590909	0.89570552	0.453125	0.36458333																				
	0.68019093	0.76785714	-0.09090909	-0.03067485	0.03645833	0.015625																					
	-0.02625298	0	]																								
state=	[	6	0	0.67045455	0.9202454	0.61458333	0.44791667																				
	0.78281623	0.83928571	-0.04545455	0.02453988	0.16145833	0.08333333																					
	0.1026253	0.07142857]																									
state=	[	5	0	0.71590909	0.89570552	0.453125	0.36458333																				
	0.68019093	0.76785714	0.04545455	-0.02453988	-0.16145833	-0.08333333																					
	-0.1026253	-0.07142857]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	3.00E-08																				
e=	38																										
state=	[	0	5	0.69318182	0.51533742	0.44270833	0.69270833																				
	0.66825776	0.80357143	-0.11363636	-0.15337423	0.04166667	0.02083333																					
	-0.07875895	-0.01785714]																									
state=	[	0.00E+00	6.00E+00	6.53E-01	4.48E-01																						
	6.04E-01	8.28E-01	7.61E-01	8.10E-01																							
	-3.98E-02	-6.75E-02	1.61E-01	1.35E-01																							
	9.31E-02	5.95238100e-03]																									
state=	[	0	7	0.48863636	0.26380368	0.65625	0.90625																				
	0.68019093	0.82738095	-0.16477273	-0.18404908	0.05208333	0.078125																					
	-0.08114558	0.01785714]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	3.19E-08																				
e=	39																										
state=	[13.	0	0.47727273	0.41104294	0.91666667	0.34375																					
	0.59427208	0.5	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	2.66E-08																				
e=	40																										
state=	[	6.00E+00	6.00E+00	3.01E-01	5.28E-01																						
	8.54E-01	5.00E-01	6.09E-01	7.98E-01																							
	-2.27E-02	-7.36E-02	7.81E-02	1.09E-01																							
	4.77E-02	-5.95238100e-03]																									
state=	[	6	7	0.32386364	0.41717791	0.82291667	0.484375																				
	0.55369928	0.6547619	0.02272727	-0.11042945	-0.03125	-0.015625																					
	-0.0548926	-0.14285714]																									
episode:	40,	score:	0,	time	1																						
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	2.44E-08																				
e=	41																										
state=	[	1.00E+00	7.00E+00	5.68E-01	3.87E-01																						
	7.14E-01	8.70E-01	7.71E-01	8.10E-01																							
	-4.55E-02	-1.17E-01	3.13E-02	-5.21E-03																							
	-5.25E-02	-1.30952380e-01]																									
state=	[	2.00E+00	7.00E+00	5.23E-01	4.11E-01																						
	7.60E-01	8.33E-01	7.66E-01	8.10E-01																							
	-4.55E-02	2.45E-02	4.69E-02	-3.65E-02																							
	-4.77E-03	0.00000000e+00]																									
state=	[	3	7	0.40340909	0.42331288	0.8125	0.73958333																				
	0.70167064	0.7797619	-0.11931818	0.01226994	0.05208333	-0.09375																					
	-0.06443914	-0.0297619	]																								
state=	[	4	7	0.38636364	0.49693252	0.92708333	0.796875																				
	0.80190931	0.8452381	-0.01704545	0.07361963	0.11458333	0.05729167																					
	0.10023866	0.06547619]																									
state=	[	3	7	0.40340909	0.42331288	0.8125	0.73958333																				
	0.70167064	0.7797619	0.01704545	-0.07361963	-0.11458333	-0.05729167																					
	-0.10023866	-0.06547619]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	3.18E-08																				
e=	42																										
state=	[6.	1	0.60795455	0.87116564	0.671875	0.41145833																					
	0.74701671	0.85119048	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	2.44E-08																				
e=	43																										
state=	[	6	4	0.48863636	0.7607362	0.875	0.45833333																				
	0.76849642	0.88690476	-0.03409091	0	0.13020833	0.11458333																					
	0.09785203	0.07738095]																									
state=	[	6	5	0.39772727	0.66871166	0.89583333	0.49479167																				
	0.72076372	0.86309524	-0.09090909	-0.09202454	0.02083333	0.03645833																					
	-0.0477327	-0.02380952]																									
state=	[	5	5	0.5	0.71165644	0.88020833	0.58854167																				
	0.81622912	0.91666667	0.10227273	0.04294479	-0.015625	0.09375																					
	0.09546539	0.05357143]																									
state=	[	4	5	0.63068182	0.7607362	0.85416667	0.66145833																				
	0.91169451	0.9047619	0.13068182	0.04907975	-0.02604167	0.07291667																					
	0.09546539	-0.01190476]																									
state=	[	4.00E+00	6.00E+00	4.38E-01	5.64E-01																						
	8.18E-01	6.67E-01	7.40E-01	8.45E-01																							
	-1.93E-01	-1.96E-01	-3.65E-02	5.21E-03																							
	-1.72E-01	-5.95238100e-02]																									
state=	[	3	6	0.56818182	0.59509203	0.78125	0.72916667																				
	0.81861575	0.83333333	0.13068182	0.03067485	-0.03645833	0.0625																					
	0.07875895	-0.01190476]																									
state=	[	3	7	0.44886364	0.48466258	0.90104167	0.86458333																				
	0.8424821	0.88095238	-0.11931818	-0.11042945	0.11979167	0.13541667																					
	0.02386635	0.04761905]																									
state=	[	2	7	0.52840909	0.44785276	0.81770833	0.890625																				
	0.8353222	0.8452381	0.07954545	-0.03680982	-0.08333333	0.02604167																					
	-0.0071599	-0.03571429]																									
state=	[	3	7	0.44886364	0.48466258	0.90104167	0.86458333																				
	0.8424821	0.88095238	-0.07954545	0.03680982	0.08333333	-0.02604167																					
	0.0071599	0.03571429]																									
state=	[	4	7	0.32954545	0.43558282	0.84375	0.70833333																				
	0.67541766	0.78571429	-0.11931818	-0.04907976	-0.05729167	-0.15625																					
	-0.16706444	-0.09523809]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	2.38E-08																				
e=	44																										
state=	[8.	4	0.34090909	0.65030675	0.83333333	0.29166667																					
	0.56801909	0.69642857	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	2.17E-08																				
e=	45																										
state=	[	1.10E+01	0.00E+00	4.77E-01	6.20E-01																						
	8.39E-01	3.65E-01	6.49E-01	5.71E-01																							
	-6.82E-02	1.84E-02	-9.38E-02	-5.73E-02																							
	-9.07E-02	5.95238100e-03]																									
state=	[11.	1	0.52272727	0.58895705	0.94791667	0.43229167																					
	0.73747017	0.60119048	0.04545455	-0.03067485	0.109375	0.06770833																					
	0.08830549	0.0297619	]																								
state=	[12.	1	0.46022727	0.4601227	0.86458333	0.38020833																					
	0.59904535	0.53571429	-0.0625	-0.12883436	-0.08333333	-0.05208333																					
	-0.13842482	-0.06547619]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.98E-08																				
e=	46																										
state=	[	1.10E+01	0.00E+00	4.32E-01	6.07E-01																						
	8.59E-01	3.91E-01	6.47E-01	6.19E-01																							
	-7.39E-02	6.75E-02	0.00E+00	1.56E-02																							
	2.39E-03	1.07142857e-01]																									
state=	[	1.20E+01	0.00E+00	5.06E-01	5.40E-01																						
	8.59E-01	3.75E-01	6.44E-01	5.12E-01																							
	7.39E-02	-6.75E-02	0.00E+00	-1.56E-02																							
	-2.39E-03	-1.07142857e-01]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	2.01E-08																				
e=	47																										
state=	[	5	6	0.44886364	0.62576687	0.890625	0.609375																				
	0.77565633	0.7797619	0.11931818	0.17791411	0.02083333	-0.02083333																					
	0.11933174	0.03571429]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	2.41E-08																				
e=	48																										
state=	[	9	6	0.42045455	0.41717791	0.84375	0.33333333																				
	0.53460621	0.53571429	0.01704545	-0.13496932	-0.078125	-0.07291667																					
	-0.11455847	-0.14880952]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	2.41E-08																				
e=	49																										
state=	[2.	5	0.75	0.73619632	0.71875	0.828125																					
	0.96658711	0.97619048	0.09659091	0.04294479	0.01041667	0.16145833																					
	0.13603819	0.0952381	]																								
state=	[	3	5	0.65340909	0.69325153	0.70833333	0.66666667																				
	0.83054893	0.88095238	-0.09659091	-0.04294479	-0.01041667	-0.16145833																					
	-0.13603819	-0.0952381	]																								
state=	[	4	5	0.5625	0.71165644	0.8125	0.65104167																				
	0.84009546	0.93452381	-0.09090909	0.01840491	0.10416667	-0.015625																					
	0.00954654	0.05357143]																									
state=	[	5	5	0.52840909	0.74233129	0.89583333	0.59895833																				
	0.85202864	0.91666667	-0.03409091	0.03067485	0.08333333	-0.05208333																					
	0.01193318	-0.01785714]																									
state=	[	5	6	0.39204545	0.60736196	0.90625	0.65104167																				
	0.77088305	0.88095238	-0.13636364	-0.13496933	0.01041667	0.05208333																					
	-0.08114559	-0.03571429]																									
state=	[	6.00E+00	6.00E+00	3.92E-01	6.13E-01																						
	9.58E-01	5.89E-01	7.68E-01	8.33E-01																							
	0.00E+00	6.13E-03	5.21E-02	-6.25E-02																							
	-2.39E-03	-4.76190480e-02]																									
state=	[	7	6	0.38068182	0.5398773	0.86979167	0.41666667																				
	0.61575179	0.69642857	-0.01136364	-0.07361963	-0.08854167	-0.171875																					
	-0.15274463	-0.13690476]																									
state=	[	8	6	0.36363636	0.47852761	0.86979167	0.38541667																				
	0.57040573	0.66666667	-0.01704545	-0.06134969	0	-0.03125																					
	-0.04534606	-0.0297619	]																								
state=	[	9.00E+00	6.00E+00	3.86E-01	4.17E-01																						
	8.75E-01	3.70E-01	5.51E-01	5.95E-01																							
	2.27E-02	-6.13E-02	5.21E-03	-1.56E-02																							
	-1.91E-02	-7.14285720e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	117us/step	-	loss:	2.28E-08																				
e=	50																										
state=	[11.	1	0.51704545	0.61349693	0.9375	0.4375																					
	0.74224344	0.60714286	0.02272727	0.11656442	0.08854167	0.08333333																					
	0.13365155	0.11904762]																									
state=	[	1.10E+01	0.00E+00	4.38E-01	6.07E-01																						
	8.65E-01	3.96E-01	6.54E-01	6.19E-01																							
	-7.95E-02	-6.13E-03	-7.29E-02	-4.17E-02																							
	-8.83E-02	1.19047620e-02]																									
state=	[	1.10E+01	1.00E+00	5.17E-01	6.13E-01																						
	9.38E-01	4.38E-01	7.42E-01	6.07E-01																							
	7.95E-02	6.13E-03	7.29E-02	4.17E-02																							
	8.83E-02	-1.19047620e-02]																									
state=	[12.	1	0.53977273	0.5398773	0.91145833	0.40104167																					
	0.69451074	0.51190476	0.02272727	-0.07361963	-0.02604167	-0.03645833																					
	-0.0477327	-0.0952381	]																								
state=	[12.	2	0.53977273	0.4601227	0.890625	0.38020833																					
	0.64439141	0.45833333	0	-0.0797546	-0.02083333	-0.02083333																					
	-0.05011933	-0.05357143]																									
state=	[	1.20E+01	3.00E+00	4.83E-01	3.07E-01																						
	8.80E-01	3.96E-01	5.63E-01	4.40E-01																							
	-5.68E-02	-1.53E-01	-1.04E-02	1.56E-02																							
	-8.11E-02	-1.78571430e-02]																									
state=	[12.	4	0.50568182	0.31901841	0.828125	0.33854167																					
	0.5274463	0.35119048	0.02272727	0.01226994	-0.05208333	-0.05729167																					
	-0.03579952	-0.08928571]																									
state=	[	1.20E+01	5.00E+00	4.66E-01	2.64E-01																						
	7.97E-01	3.28E-01	4.70E-01	2.98E-01																							
	-3.98E-02	-5.52E-02	-3.13E-02	-1.04E-02																							
	-5.73E-02	-5.35714280e-02]																									
state=	[12.	6	0.40909091	0.28834356	0.86458333	0.421875																					
	0.52983294	0.33928571	-0.05681818	0.02453988	0.06770833	0.09375																					
	0.05966587	0.04166667]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.11931818	-0.0797546	-0.125	-0.05729167																					
	-0.16467781	-0.10714286]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	0.01704545	0.1411043	0.046875	0.06770833																					
	0.11455847	0.06547619]																									
state=	[12.	7	0.28977273	0.20858896	0.73958333	0.36458333																					
	0.36515513	0.23214286	-0.01704545	-0.1411043	-0.046875	-0.06770833																					
	-0.11455847	-0.06547619]																									
state=	[12.	6	0.40909091	0.28834356	0.86458333	0.421875																					
	0.52983294	0.33928571	0.11931818	0.0797546	0.125	0.05729167																					
	0.16467781	0.10714286]																									
state=	[13.	6	0.35227273	0.32515337	0.76041667	0.359375																					
	0.44391408	0.23809524	-0.05681818	0.03680982	-0.10416667	-0.0625																					
	-0.08591886	-0.10119048]																									
state=	[13.	7	0.30681818	0.34969325	0.78645833	0.43229167																					
	0.4797136	0.29761905	-0.04545455	0.02453988	0.02604167	0.07291667																					
	0.03579952	0.05952381]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.62E-01																						
	6.51E-01	3.44E-01	3.68E-01	2.44E-01																							
	-3.41E-02	1.23E-02	-1.35E-01	-8.85E-02																							
	-1.12E-01	-5.35714290e-02]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[14.	5	0.35227273	0.35582822	0.74479167	0.34375																					
	0.44152745	0.25	0.02272727	-0.03680982	-0.02604167	-0.05729167																					
	-0.04295943	-0.07142857]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	-0.02272727	0.03680982	0.02604167	0.05729167																					
	0.04295943	0.07142857]																									
state=	[14.	7	0.27272727	0.36196319	0.65104167	0.34375																					
	0.36754177	0.24404762	-0.05681818	-0.03067485	-0.11979167	-0.05729167																					
	-0.11694511	-0.07738095]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[14.	5	0.35227273	0.35582822	0.74479167	0.34375																					
	0.44152745	0.25	0.02272727	-0.03680982	-0.02604167	-0.05729167																					
	-0.04295943	-0.07142857]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	-0.02272727	0.03680982	0.02604167	0.05729167																					
	0.04295943	0.07142857]																									
state=	[14.	7	0.27272727	0.36196319	0.65104167	0.34375																					
	0.36754177	0.24404762	-0.05681818	-0.03067485	-0.11979167	-0.05729167																					
	-0.11694511	-0.07738095]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[14.	5	0.35227273	0.35582822	0.74479167	0.34375																					
	0.44152745	0.25	0.02272727	-0.03680982	-0.02604167	-0.05729167																					
	-0.04295943	-0.07142857]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	-0.02272727	0.03680982	0.02604167	0.05729167																					
	0.04295943	0.07142857]																									
state=	[14.	7	0.27272727	0.36196319	0.65104167	0.34375																					
	0.36754177	0.24404762	-0.05681818	-0.03067485	-0.11979167	-0.05729167																					
	-0.11694511	-0.07738095]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[14.	5	0.35227273	0.35582822	0.74479167	0.34375																					
	0.44152745	0.25	0.02272727	-0.03680982	-0.02604167	-0.05729167																					
	-0.04295943	-0.07142857]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	-0.02272727	0.03680982	0.02604167	0.05729167																					
	0.04295943	0.07142857]																									
state=	[14.	7	0.27272727	0.36196319	0.65104167	0.34375																					
	0.36754177	0.24404762	-0.05681818	-0.03067485	-0.11979167	-0.05729167																					
	-0.11694511	-0.07738095]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[14.	5	0.35227273	0.35582822	0.74479167	0.34375																					
	0.44152745	0.25	0.02272727	-0.03680982	-0.02604167	-0.05729167																					
	-0.04295943	-0.07142857]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	-0.02272727	0.03680982	0.02604167	0.05729167																					
	0.04295943	0.07142857]																									
state=	[14.	7	0.27272727	0.36196319	0.65104167	0.34375																					
	0.36754177	0.24404762	-0.05681818	-0.03067485	-0.11979167	-0.05729167																					
	-0.11694511	-0.07738095]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[14.	5	0.35227273	0.35582822	0.74479167	0.34375																					
	0.44152745	0.25	0.02272727	-0.03680982	-0.02604167	-0.05729167																					
	-0.04295943	-0.07142857]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	-0.02272727	0.03680982	0.02604167	0.05729167																					
	0.04295943	0.07142857]																									
state=	[14.	7	0.27272727	0.36196319	0.65104167	0.34375																					
	0.36754177	0.24404762	-0.05681818	-0.03067485	-0.11979167	-0.05729167																					
	-0.11694511	-0.07738095]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[14.	5	0.35227273	0.35582822	0.74479167	0.34375																					
	0.44152745	0.25	0.02272727	-0.03680982	-0.02604167	-0.05729167																					
	-0.04295943	-0.07142857]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	-0.02272727	0.03680982	0.02604167	0.05729167																					
	0.04295943	0.07142857]																									
state=	[14.	7	0.27272727	0.36196319	0.65104167	0.34375																					
	0.36754177	0.24404762	-0.05681818	-0.03067485	-0.11979167	-0.05729167																					
	-0.11694511	-0.07738095]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[14.	5	0.35227273	0.35582822	0.74479167	0.34375																					
	0.44152745	0.25	0.02272727	-0.03680982	-0.02604167	-0.05729167																					
	-0.04295943	-0.07142857]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	-0.02272727	0.03680982	0.02604167	0.05729167																					
	0.04295943	0.07142857]																									
state=	[14.	7	0.27272727	0.36196319	0.65104167	0.34375																					
	0.36754177	0.24404762	-0.05681818	-0.03067485	-0.11979167	-0.05729167																					
	-0.11694511	-0.07738095]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	0.05681818	0.03067485	0.11979167	0.05729167																					
	0.11694511	0.07738095]																									
state=	[14.	5	0.35227273	0.35582822	0.74479167	0.34375																					
	0.44152745	0.25	0.02272727	-0.03680982	-0.02604167	-0.05729167																					
	-0.04295943	-0.07142857]																									
state=	[14.	6	0.32954545	0.39263804	0.77083333	0.40104167																					
	0.48448687	0.32142857	-0.02272727	0.03680982	0.02604167	0.05729167																					
	0.04295943	0.07142857]																									
state=	[14.	7	0.27272727	0.36196319	0.65104167	0.34375																					
	0.36754177	0.24404762	-0.05681818	-0.03067485	-0.11979167	-0.05729167																					
	-0.11694511	-0.07738095]																									
episode:	50,	score:	0,	time	199																						
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	2.12E-08																				
e=	51																										
state=	[	1.00E+01	2.00E+00	4.32E-01	6.13E-01																						
	8.07E-01	3.02E-01	5.85E-01	5.54E-01																							
	6.82E-02	-9.82E-02	1.04E-02	1.56E-02																							
	2.39E-03	-1.01190476e-01]																									
state=	[10.	1	0.38636364	0.62576687	0.78645833	0.3125																					
	0.56563246	0.60119048	-0.04545455	0.01226994	-0.02083333	0.01041667																					
	-0.01909308	0.04761905]																									
state=	[10.	2	0.43181818	0.61349693	0.80729167	0.30208333																					
	0.58472554	0.55357143	0.04545455	-0.01226994	0.02083333	-0.01041667																					
	0.01909308	-0.04761905]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	102us/step	-	loss:	1.57E-08																				
e=	52																										
state=	[	1.20E+01	3.00E+00	4.66E-01	3.19E-01																						
	7.97E-01	2.55E-01	4.58E-01	3.45E-01																							
	3.98E-02	1.10E-01	2.08E-02	-5.21E-03																							
	6.68E-02	5.35714280e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.37E-08																				
e=	53																										
state=	[0.	4	0.82954545	0.74233129	0.52083333	0.734375																					
	0.86873508	0.91071429	0.09659091	0.16564417	0.17708333	0.04166667																					
	0.2052506	0.05357143]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.22E-08																				
e=	54																										
state=	[8.	1	0.50568182	0.85889571	0.83854167	0.4375																					
	0.7875895	0.76785714	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	98us/step	-	loss:	1.35E-08																				
e=	55																										
state=	[10.	4	0.48863636	0.58282209	0.92708333	0.41145833																					
	0.70167064	0.60119048	0.02272727	0.11656442	0.07291667	0.06770833																					
	0.11933174	0.10714286]																									
state=	[10.	3	0.46022727	0.59509203	0.84895833	0.34895833																					
	0.6300716	0.57142857	-0.02840909	0.01226994	-0.078125	-0.0625																					
	-0.07159905	-0.0297619	]																								
state=	[10.	4	0.48863636	0.58282209	0.92708333	0.41145833																					
	0.70167064	0.60119048	0.02840909	-0.01226994	0.078125	0.0625																					
	0.07159905	0.0297619	]																								
state=	[11.	4	0.51704545	0.44785276	0.88020833	0.375																					
	0.62291169	0.45238095	0.02840909	-0.13496932	-0.046875	-0.03645833																					
	-0.07875895	-0.14880952]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.15E-08																				
e=	56																										
state=	[0.	4	0.77840909	0.6993865	0.5	0.734375																					
	0.82100239	0.95833333	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.25E-08																				
e=	57																										
state=	[13.	0	0.47727273	0.3803681	0.83333333	0.34895833																					
	0.54653938	0.46428571	-0.06818182	-0.02453988	-0.078125	-0.03645833																					
	-0.09069212	0.01785714]																									
state=	[13.	1	0.54545455	0.40490797	0.91145833	0.38541667																					
	0.6372315	0.44642857	0.06818182	0.02453988	0.078125	0.03645833																					
	0.09069212	-0.01785714]																									
state=	[14.	1	0.49431818	0.29447853	0.828125	0.33854167																					
	0.51312649	0.33333333	-0.05113636	-0.11042945	-0.08333333	-0.046875																					
	-0.12410501	-0.11309524]																									
state=	[1.40000000e+01	2.00E+00	5.28E-01	3.37E-01																							
	8.91E-01	3.91E-01	5.97E-01	3.45E-01																							
	3.41E-02	4.29E-02	6.25E-02	5.21E-02																							
	8.35E-02	1.19047620e-02]																									
state=	[	1.40E+01	3.00E+00	4.26E-01	2.94E-01																						
	8.39E-01	3.75E-01	5.06E-01	3.57E-01																							
	-1.02E-01	-4.29E-02	-5.21E-02	-1.56E-02																							
	-9.07E-02	1.19047620e-02]																									
state=	[	1.40E+01	4.00E+00	3.75E-01	3.56E-01																						
	8.44E-01	3.91E-01	5.18E-01	3.33E-01																							
	-5.11E-02	6.13E-02	5.21E-03	1.56E-02																							
	1.19E-02	-2.38095240e-02]																									
state=	[	1.30E+01	4.00E+00	4.20E-01	2.52E-01																						
	8.23E-01	3.49E-01	4.68E-01	3.45E-01																							
	4.55E-02	-1.04E-01	-2.08E-02	-4.17E-02																							
	-5.01E-02	1.19047620e-02]																									
state=	[	1.40E+01	4.00E+00	3.75E-01	3.56E-01																						
	8.44E-01	3.91E-01	5.18E-01	3.33E-01																							
	-4.55E-02	1.04E-01	2.08E-02	4.17E-02																							
	5.01E-02	-1.19047620e-02]																									
state=	[14.	5	0.27840909	0.30674847	0.74479167	0.35416667																					
	0.39618138	0.30357143	-0.09659091	-0.04907976	-0.09895833	-0.03645833																					
	-0.12171838	-0.0297619	]																								
state=	[	1.40E+01	6.00E+00	2.78E-01	3.19E-01																						
	6.61E-01	3.13E-01	3.44E-01	2.38E-01																							
	0.00E+00	1.23E-02	-8.33E-02	-4.17E-02																							
	-5.25E-02	-6.54761910e-02]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[13.	6	0.26136364	0.25766871	0.75	0.35416667																					
	0.37231504	0.2797619	-0.01704545	-0.06134969	0.08854167	0.04166667																					
	0.02863962	0.04166667]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[14.	7	0.27272727	0.38650307	0.70833333	0.390625																					
	0.424821	0.29166667	0.01704545	0.12269939	0.03645833	0.07291667																					
	0.10501193	0.0952381	]																								
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
state=	[	1.40E+01	7.00E+00	2.73E-01	3.87E-01																						
	7.08E-01	3.91E-01	4.25E-01	2.92E-01																							
	-5.68E-03	6.75E-02	4.69E-02	7.81E-02																							
	8.11E-02	5.35714290e-02]																									
state=	[13.	7	0.25568182	0.26380368	0.671875	0.31770833																					
	0.31980907	0.19642857	-0.01704545	-0.12269939	-0.03645833	-0.07291667																					
	-0.10501193	-0.0952381	]																								
state=	[	1.30E+01	6.00E+00	2.61E-01	2.58E-01																						
	7.50E-01	3.54E-01	3.72E-01	2.80E-01																							
	5.68E-03	-6.13E-03	7.81E-02	3.65E-02																							
	5.25E-02	8.33333340e-02]																									
state=	[14.	6	0.27840909	0.31901841	0.66145833	0.3125																					
	0.34367542	0.23809524	0.01704545	0.06134969	-0.08854167	-0.04166667																					
	-0.02863962	-0.04166667]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	164us/step	-	loss:	1.06E-08																				
e=	58																										
state=	[	1.10E+01	6.00E+00	4.66E-01	2.76E-01																						
	8.18E-01	3.39E-01	4.89E-01	2.80E-01																							
	5.68E-02	-4.91E-02	-2.60E-02	-1.04E-02																							
	-1.19E-02	-1.96428571e-01]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.14E-08																				
e=	59																										
state=	[7.	6	0.375	0.54601227	0.86458333	0.421875																					
	0.61575179	0.70238095	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	124us/step	-	loss:	1.27E-08																				
e=	60																										
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	5	0.78409091	0.6993865	0.64583333	0.796875																				
	0.91885441	0.91071429	0.02272727	-0.03680982	0.10416667	0.0625																					
	0.07159905	-0.06547619]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	-0.02272727	0.03680982	-0.10416667	-0.0625																					
	-0.07159905	0.06547619]																									
state=	[	1	3	0.90340909	0.87730061	0.52083333	0.6875																				
	0.93078759	0.95833333	0.14204545	0.14110429	-0.02083333	-0.046875																					
	0.08353222	-0.01785714]																									
state=	[	0	3	0.90909091	0.87116564	0.50520833	0.66145833																				
	0.91169451	0.92857143	0.00568182	-0.00613497	-0.015625	-0.02604167																					
	-0.01909308	-0.0297619	]																								
episode:	60,	score:	0,	time	24																						
Epoch	1月1日																										
128/128	[==============================]	-	0s	117us/step	-	loss:	1.17E-08																				
e=	61																										
state=	[10.	5	0.42613636	0.45398773	0.90104167	0.390625																					
	0.60381862	0.58333333	-0.01704545	-0.1411043	-0.046875	-0.03125																					
	-0.09785203	-0.10119048]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.32E-08																				
e=	62																										
state=	[14.	6	0.31818182	0.37423313	0.72916667	0.35416667																					
	0.43198091	0.26190476	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.10E-08																				
e=	63																										
state=	[	3	4	0.6875	0.69325153	0.52083333	0.57291667																				
	0.71599045	0.875	0.05681818	-0.04294479	-0.109375	0.109375																					
	0.0071599	0.0297619	]																								
state=	[	4	4	0.63068182	0.73619632	0.63020833	0.46354167																				
	0.70883055	0.8452381	-0.05681818	0.04294479	0.109375	-0.109375																					
	-0.0071599	-0.0297619	]																								
state=	[	5	4	0.53409091	0.69325153	0.609375	0.30729167																				
	0.57040573	0.73214286	-0.09659091	-0.04294479	-0.02083333	-0.15625																					
	-0.13842482	-0.11309524]																									
state=	[	6	4	0.39204545	0.68098159	0.72395833	0.31770833																				
	0.56324582	0.82142857	-0.14204545	-0.01226994	0.11458333	0.01041667																					
	-0.0071599	0.08928571]																									
state=	[	6	5	0.3125	0.56441718	0.703125	0.31770833																				
	0.47494033	0.71428571	-0.07954545	-0.11656442	-0.02083333	0																					
	-0.08830549	-0.10714286]																									
state=	[	7.00E+00	5.00E+00	3.24E-01	5.83E-01																						
	7.71E-01	3.13E-01	5.16E-01	7.08E-01																							
	1.14E-02	1.84E-02	6.77E-02	-5.21E-03																							
	4.06E-02	-5.95238100e-03]																									
state=	[8.00000000e+00	5.00E+00	3.24E-01	5.89E-01																							
	8.70E-01	3.44E-01	5.78E-01	7.14E-01																							
	0.00E+00	6.13E-03	9.90E-02	3.13E-02																							
	6.21E-02	5.95238100e-03]																									
state=	[	9	5	0.42613636	0.57055215	0.9375	0.41666667																				
	0.6778043	0.67261905	0.10227273	-0.01840491	0.06770833	0.07291667																					
	0.10023866	-0.04166667]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	9.18E-09																				
e=	64																										
state=	[1.10000000e+01	0.00E+00	3.81E-01	5.95E-01																							
	8.23E-01	2.86E-01	5.56E-01	5.77E-01																							
	5.68E-03	1.41E-01	6.25E-02	8.33E-02																							
	1.24E-01	1.25000000e-01]																									
state=	[12.	0	0.47727273	0.54601227	0.90625	0.359375																					
	0.64916468	0.55952381	0.09659091	-0.04907976	0.08333333	0.07291667																					
	0.09307876	-0.01785714]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.13E-08																				
e=	65																										
state=	[14.	6	0.30681818	0.38650307	0.77604167	0.390625																					
	0.47016706	0.32738095	0.10795455	0.07361963	0.13541667	0.05208333																					
	0.15990453	0.04761905]																									
state=	[14.	5	0.32386364	0.33742331	0.71875	0.30729167																					
	0.39379475	0.23809524	0.01704545	-0.04907975	-0.05729167	-0.08333333																					
	-0.07637232	-0.08928571]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.12E-08																				
e=	66																										
state=	[	1.00E+00	6.00E+00	6.76E-01	5.52E-01																						
	6.88E-01	8.28E-01	8.50E-01	8.75E-01																							
	3.41E-02	-3.07E-02	-5.21E-02	2.60E-02																							
	-9.55E-03	5.95238100e-03]																									
state=	[	2.00E+00	6.00E+00	6.42E-01	5.83E-01																						
	7.40E-01	8.02E-01	8.59E-01	8.69E-01																							
	-3.41E-02	3.07E-02	5.21E-02	-2.60E-02																							
	9.55E-03	-5.95238100e-03]																									
state=	[	2	7	0.49431818	0.44785276	0.83333333	0.92708333																				
	0.84486874	0.92857143	-0.14772727	-0.13496932	0.09375	0.125																					
	-0.01431981	0.05952381]																									
state=	[	1.00E+00	7.00E+00	5.45E-01	4.23E-01																						
	7.92E-01	9.53E-01	8.50E-01	9.29E-01																							
	5.11E-02	-2.45E-02	-4.17E-02	2.60E-02																							
	4.77E-03	0.00000000e+00]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	8.36E-09																				
e=	67																										
state=	[9.	4	0.41477273	0.62576687	0.921875	0.41666667																					
	0.68735084	0.7202381	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	8.34E-09																				
e=	68																										
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[1.10000000e+01	6.00E+00	4.66E-01	2.88E-01																							
	8.85E-01	3.85E-01	5.47E-01	3.69E-01																							
	1.02E-01	4.91E-02	5.73E-02	5.21E-03																							
	9.07E-02	5.35714290e-02]																									
state=	[	1.20E+01	6.00E+00	3.64E-01	2.39E-01																						
	8.28E-01	3.80E-01	4.56E-01	3.15E-01																							
	-1.02E-01	-4.91E-02	-5.73E-02	-5.21E-03																							
	-9.07E-02	-5.35714290e-02]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.125	0.05521472	0.03125	-0.03125																					
	0.07398568	0	]																								
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
state=	[13.	5	0.30681818	0.2208589	0.734375	0.29166667																					
	0.34128878	0.25	-0.18181818	-0.07361963	-0.125	-0.05729167																					
	-0.18854415	-0.06547619]																									
state=	[12.	5	0.48863636	0.29447853	0.859375	0.34895833																					
	0.52983294	0.31547619	0.18181818	0.07361963	0.125	0.05729167																					
	0.18854415	0.06547619]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.55E-08																				
e=	69																										
state=	[	1.30E+01	3.00E+00	4.43E-01	2.33E-01																						
	8.39E-01	2.86E-01	4.49E-01	3.39E-01																							
	-5.68E-03	-3.68E-02	-1.04E-02	-1.04E-02																							
	-2.63E-02	5.95238090e-02]																									
state=	[12.	3	0.52272727	0.38650307	0.88541667	0.34375																					
	0.58949881	0.4047619	0.07954545	0.15337423	0.046875	0.05729167																					
	0.14081146	0.06547619]																									
state=	[11.	3	0.41477273	0.41104294	0.83333333	0.31770833																					
	0.51789976	0.5	-0.10795455	0.02453988	-0.05208333	-0.02604167																					
	-0.07159905	0.0952381	]																								
state=	[12.	3	0.52272727	0.38650307	0.88541667	0.34375																					
	0.58949881	0.4047619	0.10795455	-0.02453988	0.05208333	0.02604167																					
	0.07159905	-0.0952381	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.32E-08																				
e=	70																										
state=	[	2	0	0.89204545	0.93251534	0.453125	0.40104167																				
	0.78520286	0.86904762	-0.01704545	0.01840491	0.00520833	-0.00520833																					
	0	0.00595238]																									
state=	[	3	0	0.90909091	0.98159509	0.45833333	0.390625																				
	0.80906921	0.80357143	0.01704545	0.04907975	0.00520833	-0.01041667																					
	0.02386635	-0.06547619]																									
episode:	70,	score:	0,	time	1																						
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.47E-08																				
e=	71																										
state=	[	1	1	0.93181818	0.93251534	0.46875	0.484375																				
	0.84725537	0.91071429	0.09659091	0.09815951	0.046875	-0.05208333																					
	0.07637231	-0.01190476]																									
state=	[	1	2	0.83522727	0.83435583	0.421875	0.53645833																				
	0.77088305	0.92261905	-0.09659091	-0.09815951	-0.046875	0.05208333																					
	-0.07637231	0.01190476]																									
state=	[	1	3	0.875	0.83435583	0.46875	0.609375																				
	0.8424821	0.89880952	0.03977273	0	0.046875	0.07291667																					
	0.07159905	-0.02380952]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.43E-08																				
e=	72																										
state=	[12.	4	0.48863636	0.29447853	0.8125	0.328125																					
	0.49880668	0.3452381	0	0	0	0																					
	0	0	]																								
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.48E-08																				
e=	73																										
state=	[7.00000000e+00	4.00E+00	3.69E-01	6.87E-01																							
	8.49E-01	3.75E-01	6.40E-01	8.10E-01																							
	5.68E-03	5.52E-02	3.13E-02	5.21E-02																							
	6.21E-02	1.13095239e-01]																									
state=	[	6.00E+00	4.00E+00	5.06E-01	7.85E-01																						
	8.70E-01	4.11E-01	7.61E-01	8.04E-01																							
	1.36E-01	9.82E-02	2.08E-02	3.65E-02																							
	1.22E-01	-5.95238100e-03]																									
state=	[	6	5	0.40909091	0.67484663	0.88541667	0.48958333																				
	0.72076372	0.86904762	-0.09659091	-0.11042945	0.015625	0.078125																					
	-0.04057279	0.06547619]																									
state=	[	6	6	0.36931818	0.55214724	0.84895833	0.47916667																				
	0.63484487	0.73214286	-0.03977273	-0.12269939	-0.03645833	-0.01041667																					
	-0.08591885	-0.13690476]																									
state=	[	6	7	0.31818182	0.43558282	0.875	0.53645833																				
	0.60620525	0.73214286	-0.05113636	-0.11656442	0.02604167	0.05729167																					
	-0.02863962	0	]																								
state=	[5.	7	0.38636364	0.51533742	0.953125	0.70833333																					
	0.78042959	0.79761905	0.06818182	0.0797546	0.078125	0.171875																					
	0.17422434	0.06547619]																									
state=	[	4	7	0.32386364	0.44171779	0.88541667	0.75520833																				
	0.71599045	0.85119048	-0.0625	-0.07361963	-0.06770833	0.046875																					
	-0.06443914	0.05357143]																									
state=	[	3	7	0.4375	0.42944785	0.80729167	0.765625																				
	0.72792363	0.77380952	0.11363636	-0.01226994	-0.078125	0.01041667																					
	0.01193318	-0.07738095]																									
state=	[	2	7	0.40340909	0.36196319	0.76041667	0.80729167																				
	0.6849642	0.83333333	-0.03409091	-0.06748466	-0.046875	0.04166667																					
	-0.04295943	0.05952381]																									
state=	[	1.00E+00	7.00E+00	5.68E-01	3.99E-01																						
	7.34E-01	8.80E-01	7.90E-01	8.27E-01																							
	1.65E-01	3.68E-02	-2.60E-02	7.29E-02																							
	1.05E-01	-5.95238100e-03]																									
state=	[	0	7	0.49431818	0.33742331	0.69791667	0.88020833																				
	0.71837709	0.875	-0.07386364	-0.06134969	-0.03645833	0																					
	-0.07159905	0.04761905]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.37E-08																				
e=	74																										
state=	[	0	6	0.59659091	0.48466258	0.66145833	0.84895833																				
	0.7875895	0.92261905	-0.14772727	-0.17791411	0.03125	0.015625																					
	-0.1097852	-0.05357143]																									
state=	[	0	7	0.55113636	0.39877301	0.765625	0.94270833																				
	0.82577566	0.89285714	-0.04545455	-0.08588957	0.10416667	0.09375																					
	0.03818616	-0.02976191]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.62E-08																				
e=	75																										
state=	[4.	1	0.69318182	0.79141104	0.19791667	0.22916667																					
	0.45107399	0.77380952	0	0	0	0																					
	0	0	]																								
state=	[	4	2	0.67045455	0.77300614	0.33333333	0.23958333																				
	0.50119332	0.82738095	-0.02272727	-0.01840491	0.13541667	0.01041667																					
	0.05011933	0.05357143]																									
state=	[	4	3	0.71590909	0.7791411	0.46875	0.30208333																				
	0.61336515	0.76190476	0.04545455	0.00613497	0.13541667	0.0625																					
	0.11217184	-0.06547619]																									
state=	[	3	3	0.80681818	0.81595092	0.45833333	0.46354167																				
	0.73508353	0.85714286	0.09090909	0.03680982	-0.01041667	0.16145833																					
	0.12171838	0.0952381	]																								
state=	[	3	4	0.61363636	0.65644172	0.515625	0.50520833																				
	0.6372315	0.85714286	-0.19318182	-0.1595092	0.05729167	0.04166667																					
	-0.09785203	0	]																								
state=	[2.	4	0.76704545	0.76687117	0.60416667	0.72916667																					
	0.88782816	0.98214286	0.15340909	0.11042945	0.08854167	0.22395833																					
	0.25059666	0.125	]																								
state=	[	1	4	0.76136364	0.71779141	0.52083333	0.72916667																				
	0.82816229	0.9702381	-0.00568182	-0.04907976	-0.08333333	0																					
	-0.05966587	-0.01190476]																									
state=	[	1	5	0.6875	0.60122699	0.5625	0.75																				
	0.78042959	0.91071429	-0.07386364	-0.11656442	0.04166667	0.02083333																					
	-0.0477327	-0.05952381]																									
state=	[0.	5	0.74431818	0.66257669	0.63020833	0.83333333																					
	0.8973747	0.97619048	0.05681818	0.06134969	0.06770833	0.08333333																					
	0.11694511	0.06547619]																									
state=	[	0	6	0.59659091	0.48466258	0.66145833	0.84895833																				
	0.7875895	0.92261905	-0.14772727	-0.17791411	0.03125	0.015625																					
	-0.1097852	-0.05357143]																									
state=	[	0	7	0.55113636	0.39877301	0.765625	0.94270833																				
	0.82577566	0.89285714	-0.04545455	-0.08588957	0.10416667	0.09375																					
	0.03818616	-0.02976191]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	117us/step	-	loss:	1.58E-08																				
e=	76																										
state=	[9.00000000e+00	2.00E+00	4.09E-01	7.24E-01																							
	8.85E-01	4.22E-01	7.09E-01	7.44E-01																							
	0.00E+00	9.82E-02	5.21E-03	2.08E-02																							
	5.01E-02	7.73809520e-02]																									
state=	[	9	3	0.39204545	0.63803681	0.82291667	0.33333333																				
	0.59904535	0.64880952	-0.01704545	-0.08588957	-0.0625	-0.08854167																					
	-0.1097852	-0.0952381	]																								
state=	[9.	4	0.44886364	0.66257669	0.9375	0.41145833																					
	0.72076372	0.69047619	0.05681818	0.02453988	0.11458333	0.078125																					
	0.12171838	0.04166667]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.56E-08																				
e=	77																										
state=	[	0	6	0.56818182	0.38650307	0.55729167	0.796875																				
	0.66587112	0.83928571	-0.1875	-0.2208589	0	-0.01041667																					
	-0.16945107	-0.05952381]																									
state=	[	0	7	0.46022727	0.26380368	0.63020833	0.85416667																				
	0.63245823	0.81547619	-0.10795455	-0.12269939	0.07291667	0.05729167																					
	-0.03341289	-0.02380952]																									
state=	[	0	6	0.56818182	0.38650307	0.55729167	0.796875																				
	0.66587112	0.83928571	0.10795455	0.12269939	-0.07291667	-0.05729167																					
	0.03341289	0.02380952]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.15E-08																				
e=	78																										
state=	[	3	0	0.8125	0.91411043	0.41666667	0.375																				
	0.71599045	0.83333333	-0.14772727	-0.06134969	-0.046875	-0.015625																					
	-0.11455847	0.01190476]																									
state=	[3.	1	0.90340909	0.97546012	0.47395833	0.390625																					
	0.81145585	0.86904762	0.09090909	0.06134969	0.05729167	0.015625																					
	0.09546539	0.03571429]																									
state=	[	4	1	0.76704545	0.89570552	0.45833333	0.34895833																				
	0.69689738	0.83928571	-0.13636364	-0.0797546	-0.015625	-0.04166667																					
	-0.11455847	-0.02976191]																									
state=	[	5	1	0.72727273	0.93251534	0.60416667	0.43229167																				
	0.79952267	0.89880952	-0.03977273	0.03680982	0.14583333	0.08333333																					
	0.1026253	0.05952381]																									
state=	[	4	1	0.76704545	0.89570552	0.45833333	0.34895833																				
	0.69689738	0.83928571	0.03977273	-0.03680982	-0.14583333	-0.08333333																					
	-0.1026253	-0.05952381]																									
state=	[	4	2	0.75568182	0.87730061	0.55208333	0.34895833																				
	0.72792363	0.85714286	-0.01136364	-0.01840491	0.09375	0																					
	0.03102625	0.01785714]																									
state=	[4.	3	0.75568182	0.89570552	0.71875	0.49479167																					
	0.87828162	0.96428571	0	0.01840491	0.16666667	0.14583333																					
	0.150358	0.10714286]																									
state=	[	3	3	0.74431818	0.8404908	0.58333333	0.52083333																				
	0.80190931	0.95238095	-0.01136364	-0.05521472	-0.13541667	0.02604167																					
	-0.07637231	-0.01190476]																									
state=	[	2	3	0.88068182	0.88343558	0.53125	0.59895833																				
	0.88782816	0.91071429	0.13636364	0.04294478	-0.05208333	0.078125																					
	0.08591885	-0.04166667]																									
state=	[	2	4	0.74431818	0.76687117	0.61458333	0.71354167																				
	0.87589499	0.98214286	-0.13636364	-0.11656442	0.08333333	0.11458333																					
	-0.01193317	0.07142857]																									
state=	[	1	4	0.76136364	0.73619632	0.54166667	0.734375																				
	0.84725537	0.97619048	0.01704545	-0.03067485	-0.07291667	0.02083333																					
	-0.02863962	-0.00595238]																									
state=	[	2	4	0.74431818	0.76687117	0.61458333	0.71354167																				
	0.87589499	0.98214286	-0.01704545	0.03067485	0.07291667	-0.02083333																					
	0.02863962	0.00595238]																									
state=	[	3	4	0.78977273	0.84662577	0.71875	0.65104167																				
	0.9451074	0.92857143	0.04545455	0.0797546	0.10416667	-0.0625																					
	0.06921241	-0.05357143]																									
state=	[	4	4	0.66477273	0.77300614	0.71875	0.51041667																				
	0.79952267	0.86904762	-0.125	-0.07361963	0	-0.140625																					
	-0.14558473	-0.05952381]																									
state=	[	5	4	0.63068182	0.83435583	0.85416667	0.52604167																				
	0.87828162	0.92261905	-0.03409091	0.06134969	0.13541667	0.015625																					
	0.07875895	0.05357143]																									
state=	[	4	4	0.66477273	0.77300614	0.71875	0.51041667																				
	0.79952267	0.86904762	0.03409091	-0.06134969	-0.13541667	-0.015625																					
	-0.07875895	-0.05357143]																									
state=	[	4.00E+00	5.00E+00	5.85E-01	6.99E-01																						
	7.76E-01	5.94E-01	8.02E-01	8.63E-01																							
	-7.95E-02	-7.36E-02	5.73E-02	8.33E-02																							
	2.39E-03	-5.95238100e-03]																									
state=	[	3	5	0.61931818	0.68711656	0.734375	0.69791667																				
	0.84009546	0.93452381	0.03409091	-0.01226994	-0.04166667	0.10416667																					
	0.03818616	0.07142857]																									
state=	[	4	5	0.58522727	0.6993865	0.77604167	0.59375																				
	0.80190931	0.86309524	-0.03409091	0.01226994	0.04166667	-0.10416667																					
	-0.03818616	-0.07142857]																									
state=	[	5	5	0.47159091	0.66871166	0.82291667	0.53645833																				
	0.73747017	0.85714286	-0.11363636	-0.03067485	0.046875	-0.05729167																					
	-0.06443914	-0.00595238]																									
state=	[	6.00E+00	5.00E+00	4.43E-01	7.18E-01																						
	9.27E-01	5.31E-01	7.90E-01	8.75E-01																							
	-2.84E-02	4.91E-02	1.04E-01	-5.21E-03																							
	5.25E-02	1.78571430e-02]																									
state=	[	7	5	0.40909091	0.68711656	0.94270833	0.45833333																				
	0.73747017	0.80357143	-0.03409091	-0.03067485	0.015625	-0.07291667																					
	-0.05250597	-0.07142857]																									
state=	[	8	5	0.4375	0.65644172	0.90625	0.390625																				
	0.68973747	0.67857143	0.02840909	-0.03067485	-0.03645833	-0.06770833																					
	-0.0477327	-0.125	]																								
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.0625	-0.17791411	-0.04166667	-0.01041667																					
	-0.11933174	-0.02380952]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[	8	6	0.375	0.47852761	0.86458333	0.38020833																				
	0.57040573	0.6547619	-0.04545455	0.02453988	-0.0625	-0.04166667																					
	-0.05727924	0.01190476]																									
state=	[	9	6	0.42045455	0.45398773	0.92708333	0.421875																				
	0.62768496	0.64285714	0.04545455	-0.02453988	0.0625	0.04166667																					
	0.05727924	-0.01190476]																									
state=	[9.	5	0.46590909	0.60122699	0.94791667	0.421875																					
	0.71360382	0.6547619	0.04545455	0.14723926	0.02083333	0																					
	0.08591886	0.01190476]																									
state=	[	1.00E+01	5.00E+00	4.60E-01	3.93E-01																						
	8.28E-01	3.33E-01	5.35E-01	4.29E-01																							
	-5.68E-03	-2.09E-01	-1.20E-01	-8.85E-02																							
	-1.79E-01	-2.26190476e-01]																									
state=	[	1.10E+01	5.00E+00	4.26E-01	3.13E-01																						
	8.39E-01	3.59E-01	5.06E-01	4.29E-01																							
	-3.41E-02	-7.98E-02	1.04E-02	2.60E-02																							
	-2.86E-02	0.00000000e+00]																									
state=	[10.	5	0.46022727	0.39263804	0.828125	0.33333333																					
	0.53460621	0.42857143	0.03409091	0.0797546	-0.01041667	-0.02604167																					
	0.02863962	0	]																								
state=	[10.	6	0.49431818	0.36196319	0.921875	0.421875																					
	0.62052506	0.44047619	0.03409091	-0.03067485	0.09375	0.08854167																					
	0.08591885	0.01190476]																									
state=	[11.	6	0.51136364	0.32515337	0.89583333	0.40625																					
	0.59427208	0.36904762	0.01704545	-0.03680982	-0.02604167	-0.015625																					
	-0.02625298	-0.07142857]																									
state=	[	1.10E+01	7.00E+00	4.83E-01	2.76E-01																						
	8.75E-01	4.17E-01	5.58E-01	3.10E-01																							
	-2.84E-02	-4.91E-02	-2.08E-02	1.04E-02																							
	-3.58E-02	-5.95238090e-02]																									
state=	[10.	7	0.51136364	0.28834356	0.890625	0.41666667																					
	0.5823389	0.3452381	0.02840909	0.01226994	0.015625	0																					
	0.02386635	0.03571429]																									
state=	[11.	7	0.48295455	0.27607362	0.875	0.41666667																					
	0.55847255	0.30952381	-0.02840909	-0.01226994	-0.015625	0																					
	-0.02386635	-0.03571429]																									
state=	[12.	7	0.375	0.29447853	0.80729167	0.39583333																					
	0.4797136	0.23809524	-0.10795455	0.01840491	-0.06770833	-0.02083333																					
	-0.07875895	-0.07142857]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-1.19E-01	6.13E-03	-6.25E-02	1.04E-02																							
	-7.16E-02	6.54761910e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
state=	[	1.40E+01	7.00E+00	2.90E-01	3.99E-01																						
	7.29E-01	4.11E-01	4.56E-01	3.21E-01																							
	3.41E-02	9.82E-02	-1.56E-02	5.21E-03																							
	4.77E-02	1.78571420e-02]																									
state=	[	1.30E+01	7.00E+00	2.56E-01	3.01E-01																						
	7.45E-01	4.06E-01	4.08E-01	3.04E-01																							
	-3.41E-02	-9.82E-02	1.56E-02	-5.21E-03																							
	-4.77E-02	-1.78571420e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	1.16E-08																				
e=	79																										
state=	[13.	3	0.52272727	0.29447853	0.81770833	0.34375																					
	0.52267303	0.33333333	-0.03977273	-0.06748466	-0.07291667	-0.046875																					
	-0.09785203	-0.05952381]																									
state=	[	1.30E+01	4.00E+00	5.11E-01	3.37E-01																						
	8.85E-01	4.06E-01	5.94E-01	3.63E-01																							
	-1.14E-02	4.29E-02	6.77E-02	6.25E-02																							
	7.16E-02	2.97619050e-02]																									
state=	[13.	5	0.33522727	0.27607362	0.80208333	0.375																					
	0.44391408	0.32738095	-0.17613636	-0.06134969	-0.08333333	-0.03125																					
	-0.15035799	-0.03571429]																									
state=	[	1.30E+01	6.00E+00	3.24E-01	3.25E-01																						
	8.13E-01	4.17E-01	4.82E-01	3.21E-01																							
	-1.14E-02	4.91E-02	1.04E-02	4.17E-02																							
	3.82E-02	-5.95238100e-03]																									
state=	[13.	7	0.24431818	0.27607362	0.703125	0.375																					
	0.36038186	0.26190476	-0.07954545	-0.04907975	-0.109375	-0.04166667																					
	-0.12171838	-0.05952381]																									
state=	[	1.20E+01	7.00E+00	3.52E-01	2.76E-01																						
	7.71E-01	3.70E-01	4.34E-01	2.08E-01																							
	1.08E-01	0.00E+00	6.77E-02	-5.21E-03																							
	7.40E-02	-5.35714290e-02]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	1.49E-08																				
e=	80																										
state=	[9.	0	0.42613636	0.7791411	0.81770833	0.41666667																					
	0.70405728	0.73809524	0	0	0	0																					
	0	0	]																								
episode:	80,	score:	0,	time	0																						
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	8.75E-09																				
e=	81																										
state=	[5.	0	0.76704545	0.96932515	0.53645833	0.453125																					
	0.80906921	0.85119048	0.01136364	0.06134969	0.109375	0.06770833																					
	0.1097852	0.02380952]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	8.25E-09																				
e=	82																										
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
state=	[11.	1	0.42045455	0.55828221	0.85416667	0.35416667																					
	0.60381862	0.5952381	-0.09090909	0.03067485	-0.07291667	-0.03645833																					
	-0.07637232	0.04761905]																									
state=	[12.	1	0.51136364	0.52760736	0.92708333	0.390625																					
	0.68019093	0.54761905	0.09090909	-0.03067485	0.07291667	0.03645833																					
	0.07637232	-0.04761905]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	109us/step	-	loss:	9.34E-09																				
e=	83																										
state=	[	6.00E+00	3.00E+00	5.11E-01	7.73E-01																						
	7.60E-01	3.65E-01	6.87E-01	8.63E-01																							
	-1.02E-01	-9.82E-02	2.08E-02	-3.65E-02																							
	-8.83E-02	-5.95238100e-03]																									
state=	[	7	3	0.39204545	0.70552147	0.69791667	0.265625																				
	0.53699284	0.74404762	-0.11931818	-0.06748466	-0.0625	-0.09895833																					
	-0.150358	-0.11904762]																									
state=	[	8.00E+00	3.00E+00	3.98E-01	6.99E-01																						
	7.71E-01	2.92E-01	5.82E-01	6.73E-01																							
	5.68E-03	-6.13E-03	7.29E-02	2.60E-02																							
	4.53E-02	-7.14285710e-02]																									
state=	[8.	2	0.40909091	0.77300614	0.8125	0.375																					
	0.67303103	0.77380952	0.01136364	0.07361963	0.04166667	0.08333333																					
	0.09069212	0.10119048]																									
state=	[	9	2	0.42613636	0.74846626	0.86458333	0.375																				
	0.69451074	0.70238095	0.01704545	-0.02453988	0.05208333	0																					
	0.02147971	-0.07142857]																									
Epoch	1月1日																										
128/128	[==============================]	-	0s	101us/step	-	loss:	8.72E-09																				
e=	84																										
state=	[6.	4	0.53409091	0.78527607	0.86458333	0.43229167																					
	0.78042959	0.85119048	0.01704545	0.03067485	0.140625	0.109375																					
	0.13365155	0.04166667]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
state=	[	6.00E+00	4.00E+00	5.34E-01	7.85E-01																						
	8.65E-01	4.32E-01	7.80E-01	8.51E-01																							
	-5.68E-03	6.13E-02	1.15E-01	0.00E+00																							
	7.40E-02	-2.38095240e-02]																									
state=	[	5	4	0.53977273	0.72392638	0.75	0.43229167																				
	0.70644391	0.875	0.00568182	-0.06134969	-0.11458333	0																					
	-0.07398568	0.02380952]																									
E																											
