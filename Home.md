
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

        #全体に対して正規化してる(1024じゃなくて、取得した値の最大値)
        npx1 = np.loadtxt('v4\\1.csv',delimiter=",")
        npx2 = np.loadtxt('v4\\2.csv',delimiter=",")
        npx3 = np.loadtxt('v4\\3.csv',delimiter=",")
        npx4 = np.loadtxt('v4\\4.csv',delimiter=",")
        npx_test = np.loadtxt('v4\\5.csv',delimiter=",")

        npx = []
        npx.extend(npx1)
        npx.extend(npx2)
        npx.extend(npx3)
        npx.extend(npx4)
        self.maze_list = np.reshape(npx,[-1,self.width,self.height,self.channel])
        testl1 = self.maze_list[0]
        testl2 = self.maze_list[1]

        self.test_list = np.reshape(npx_test,[-1,self.width,self.height,self.channel])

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
        self.threshold = self.currentMax * 0.95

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
        reward = -0.001
        if self.currentState[self.index_teacher + 1] > self.threshold:
            reward = 1       

        if self.is_overRanged:
            reward = -1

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

        #ここでは、x:[0] , y:[1]として処理→ほんとにそうなっているのか？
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
        stop_action_state = []
        stop_action_state.extend((state[0] ,state[1]))
        stop_action_state.extend(self.maze_current[int(state[0]),int(state[1])])
        next_action_states.append(stop_action_state)
        next_action_num.append(4)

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

    def get_threshold(self):
        return self.threshold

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

    def __init__(self, learning_rate=0.01, state_size=12, action_size=5, hidden_size=64, memorylength = 200000):
        self.memory = deque(maxlen=memorylength) 
        self.epsilon = 1.0
        self.e_decay = 0.9990#0.9999 # epsilon decay rate
        self.e_min = 0.001 # minimum rate of epsilon
        self.alpha = 0.9
        self.stateSize = state_size
        self.actionSize = action_size

        model = Sequential()
        model.add(Dense(hidden_size, input_dim=self.stateSize, activation='tanh'))
        #model.add(Flatten())
        model.add(Dense(hidden_size, activation='tanh'))
        model.add(Dense(hidden_size, activation='tanh'))
        model.add(Dense(self.actionSize, activation='linear'))
        self.optimizer = Adam(lr=learning_rate)
        # model.compile(loss='mse', optimizer=self.optimizer)
        model.compile(loss="categorical_crossentropy", optimizer=self.optimizer)
        #model.compile(loss="mse", optimizer=RMSprop(lr=0.001),
        #metrics=[metrics.categorical_crossentropy, metrics.mae,
        #metrics.categorical_accuracy])
        self.model = model
        #self.early_stopping = EarlyStopping(monitor = 'val_loss', patience =
        #3, verbose = 1)
        self.model.summary()

    def choice_action(self, episode, state, movables_number):
        #self.epsilon = self.e_min + self.e_decay / (1.0 + episode)
        randval = self.e_min + self.e_decay / (1.0 + episode)
        if randval >= np.random.uniform(0, 1):    
            return random.choice(movables_number)

        else:
            return self.choice_best_action_number(state,movables_number)

    def choice_random_action(self,movables_number):
        return random.choice(movables_number)

    def choice_best_action_number(self, state,movables_number):
        #0~3までの数値が返ってくる。
        best_actions_num = []
        max_action_value = -99999.9

        reshaped_state = self.reshapeAndScaleForTain(state)
        predicted_act_vals = self.model.predict(np.reshape(reshaped_state,(1,self.stateSize)))
        #もでrの出力がなんか逆、、、、
        predicted_act_vals = self.loopListToSinglendArray(predicted_act_vals,1)
        
        # 最大値探索の時にmovablesに入っていない要素は範囲を超えてしまっている。
        # 選ばせないようにしたいから。
        predicted_movables_act = []
        for i in range(self.actionSize):
            predicted_movables_act.append(max_action_value)

        for number in movables_number:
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
        validData = self.scalling_frex(validData,0.05,2)

        #validData.extend(state[8:])
        return validData


    def remember_memory(self, state, action_number, reward, next_state, next_state_movables, is_completed):
        self.memory.append((state, action_number, reward, next_state, next_state_movables, is_completed))


    def replay_experience(self, batch_size):
        #足りない場合は実施しない
        if len(self.memory) < batch_size:
            return

        batch_size = min(batch_size, len(self.memory))
        inputs = np.zeros((batch_size,self.stateSize))
        targets = np.zeros((batch_size, self.actionSize))
        minibatch = random.sample(self.memory, batch_size)
    
        for ii in range(batch_size):
            state, action_number, reward, next_state, next_state_movables, is_completed = minibatch[ii]
            state = self.reshapeAndScaleForTain(state)
            inputs[ii:ii + 1] = state
            target = reward
            max_action_value = -9999.9
            
            if is_completed:
                target = reward
            else:
                next_rewards = []
                best_actions = []
                next_state = self.reshapeAndScaleForTain(next_state)
                retmainQs = self.model.predict(np.reshape(next_state,(1,self.stateSize)))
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
                target = reward + self.alpha * self.model.predict(np.reshape(next_state,(1,self.stateSize)))[0][next_action_num]

            targets[ii:ii+1] = self.model.predict(np.reshape(state,(1,self.stateSize)))
            #選択した行動のみ更新するため上書き
            targets[ii][action_number] = target

        #targetsは無効値が0になっている。→怪しい
        self.model.fit(inputs, targets, epochs=1, verbose=0) #callbacks = [self.early_stopping])
        
        #減衰はもともとここにあった
        if self.epsilon > self.e_min:
            self.epsilon *= self.e_decay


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

    def get_predictValue(self,state):
        digitize_state = self.reshapeAndScaleForTain(state)
        retmainQs = self.model.predict(np.reshape(digitize_state,(1,self.stateSize)))
        return retmainQs

train_episodes = 500
test_episodes = 100
steps = 100
stateSize = 6
actionSize = 5
memoryLength = 10000

dqn = DQN(state_size=stateSize,action_size=actionSize,memorylength=memoryLength)
env = bias()

print("train start")

path_w = 'train_p14.txt'

with open(path_w, mode='w') as f:
    s = "episodes={},steps={},stateSize={},actionSize={},memoryLength={}\n".format(train_episodes,steps,stateSize,actionSize,memoryLength)
    f.write(s)
    if True:
        for e in range(train_episodes):
            env.reset()
            state = env.get_state()
            #print("e=",e)
            #閾値決めもここでやってる
            env.display()

            #初回は差分がないからランダムに動かす
            movables_state, movables_num = env.get_enable_actions(state)
            action_number = dqn.choice_random_action(movables_num)        
            state = env.action(state,action_number)

            score = 0
            for time in range(steps):
                movables_state, movables_num = env.get_enable_actions(state)
                action_number = dqn.choice_action(e,state, movables_num)

                next_state = env.action(state, action_number)

                if action_number == 4:
                    is_completed = True
                else:
                    is_completed = False

                #is_completed = env.is_completed()
                reward = env.get_reward()
                score = score + reward
                next_state_movables, nexnext_movables_num = env.get_enable_actions(next_state)
                dqn.remember_memory(state, action_number, reward, next_state, next_state_movables, is_completed)
                if is_completed or time == (steps - 1):
                    str = "train episode: {}, score: {}, time {}\n".format(e, score, time)
                    f.write(str)
                    print("episode: {}, score: {}, time {}".format(e, score, time))
                    break
                state = next_state

            dqn.replay_experience(32)


print("train complete!")

print("test start")

path_t = 'test_p14.txt'

with open(path_t, mode='w') as f:
    #def test(self,env,dqn):
    if True:
        time = 0
        for ii in range(test_episodes):
            #testモードで実施
            env.reset(True)
            state = env.get_state()

            #閾値決めもここでやってる
            env.display()

            #初回は差分がないから行動可能からランダムに動かす
            movables_state, movables_num = env.get_enable_actions(state)
            action_number = dqn.choice_random_action(movables_num)        
            state = env.action(state,action_number)

            score = 0
            
            for time in range(steps):
                if ii < 10:
                    predictValue = dqn.get_predictValue(state)
                    str = "testEpochs={}\n, threashold={}\n, currentState={}\n, predictValue={}\n".format(ii,env.get_threshold(),state,predictValue)
                    f.write(str)

                movables_state, movables_num = env.get_enable_actions(state)
                action_number = dqn.choice_best_action_number(state, movables_num)

                next_state = env.action(state, action_number)

                if action_number == 4:
                    is_completed = True
                else:
                    is_completed = False

                #is_completed = env.is_completed()
                reward = env.get_reward()
                score = score + reward

                if is_completed or time == (steps - 1):
                    #print("")

                    if e % 10 == 0:
                        print("episode: {}, score: {}, time {}".format(ii, score, time))
                    break
                state = next_state
            str = "test episode: {}, score: {}, time {}\n".format(ii, score, time)
            f.write(str)

#self.test(env,dqn)

print("test complete!")


'''        
        #平均化前+正規化
        #npx218 = np.loadtxt('v3\\20190218_t.csv',delimiter=",") #緑
        #npx219 = np.loadtxt('v3\\20190219_t.csv',delimiter=",") #緑
        #npx220 = np.loadtxt('v3\\20190220_t.csv',delimiter=",") #90度
        #npx222 = np.loadtxt('v3\\20190222_t.csv',delimiter=",") #緑
        #npx223 = np.loadtxt('v3\\20190223_t.csv',delimiter=",") #緑
        #npx226 = np.loadtxt('v3\\20190226_t.csv',delimiter=",") #オレンジ
        #npx227 = np.loadtxt('v3\\20190227_t.csv',delimiter=",") #オレンジ
        #npx228 = np.loadtxt('v3\\20190228_t.csv',delimiter=",") #オレンジ
        
        #npx225_test = np.loadtxt('v3\\20190225_t.csv',delimiter=",") #緑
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
'''