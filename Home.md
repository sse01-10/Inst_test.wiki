Welcome to the Inst_test wiki!

main<br>
　InstrumentWorker<br>

sub<br>
　calc<br>
　home<br>
　instrument<br>

Welcome to the Inst_test wiki!

main<br>
　InstrumentWorker<br>

sub<br>
　calc<br>
　home<br>
　instrument<br>


from PIL import Image
import os
import sys
import random
import numpy as np
import matplotlib.pyplot as plt

# coding : utf-8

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
        self.input_dim = self.channel + self.additionalChannel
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
        # データ読み込み
        #当初の想定データ
        #npx212 = np.loadtxt('MNIST\\20190212_train.csv',delimiter=",")
        #npx213 = np.loadtxt('MNIST\\20190213_train.csv',delimiter=",")
        #npx214 = np.loadtxt('MNIST\\20190214_train.csv',delimiter=",")
        #npx215 = np.loadtxt('MNIST\\20190215_train.csv',delimiter=",")
        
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
                                                                            #npx220
                                                                                                                                                #=
                                                                                                                                                                                                                    #np.loadtxt('MNIST\\20190220_train.csv',delimiter=",")

        npx = []
        #npx.extend(npx212)
        #npx.extend(npx213)
        #npx.extend(npx214)
        #npx.extend(npx215)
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

        self.movable_vec = [[1,0],[-1,0],[0,1],[0,-1]] 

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
        self.threshold = self.currentMax * 0.98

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
        if self.currentState[self.index_teacher + 2] > self.threshold:
            is_completed = True
        else:
            is_completed = False

        return is_completed


    def get_reward(self):
        reward = -0.01

        if self.is_overRanged:
            reward = -1000
        elif self.is_completed():
            reward = 1000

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

    def get_actions(self, state):
        movables = []
        for v in self.movable_vec: 
            x = state[0] + v[0]
            y = state[1] + v[1]
            # 範囲内なら追加
            if (0 <= x < self.width and 0 <= y < self.height): 
                #extend?
                movable = []
                movable.extend([x,y])
                movable.extend(self.maze_current[x,y])
                movables.append(movable)
              
        if len(movables) != 0: 
            return movables 
        else: 
            return None 

    def get_enable_actions_old(self, state):
        if self.checkOverRange(state) == True:
            return None
        
        next_action_states = []
        next_action_num = []
        if state[0] + 1 < self.width:
            next_action_state = []
            next_action_state.extend([state[0] + 1,state[1]])
            next_action_state.extend(self.maze_current[state[0] + 1,state[1]])
            next_action_state.extend(0 - state[0])
            next_action_states.append(next_action_state)
            next_action_num.append(0)

        if state[0] - 1 >= 0:
            next_action_state = []
            next_action_state.extend([state[0] - 1,state[1]])
            next_action_state.extend(self.maze_current[state[0] - 1,state[1]])
            next_action_states.append(next_action_state)
            next_action_num.extend(1)

        if state[1] + 1 < self.height:
            next_action_state = []
            next_action_state.extend([state[0],state[1] + 1])
            next_action_state.extend(self.maze_current[state[0],state[1] + 1])
            next_action_states.append(next_action_state)
            next_action_num.extend(2)

        if state[1] - 1 >= 0:
            next_action_state = []
            next_action_state.extend([state[0],state[1] - 1])
            next_action_state.extend(self.maze_current[state[0],state[1] - 1])
            next_action_states.append(next_action_state)
            next_action_num.extend(3)

        return next_action_states,next_action_num


    def get_enable_actions(self, state):
        
        next_action_states = []
        next_action_num = []
        if state[0] + 1 < self.width:
            next_action_state = []
            next_action_state.extend([state[0] + 1,state[1]])
            next_action_state.extend(self.maze_current[state[0] + 1,state[1]])
            next_action_states.append(next_action_state)
            next_action_num.append(0)

        if state[0] - 1 >= 0:
            next_action_state = []
            next_action_state.extend([state[0] - 1,state[1]])
            next_action_state.extend(self.maze_current[state[0] - 1,state[1]])
            next_action_states.append(next_action_state)
            next_action_num.append(1)
            #next_action_num[)

        if state[1] + 1 < self.height:
            next_action_state = []
            next_action_state.extend([state[0],state[1] + 1])
            next_action_state.extend(self.maze_current[state[0],state[1] + 1])
            next_action_states.append(next_action_state)
            next_action_num.append(2)

        if state[1] - 1 >= 0:
            next_action_state = []
            next_action_state.extend([state[0],state[1] - 1])
            next_action_state.extend(self.maze_current[state[0],state[1] - 1])
            next_action_states.append(next_action_state)
            next_action_num.append(3)

        return next_action_states,next_action_num

    def updateStateDiff(self):
        #self.oldState = self.currentState
        tmpState = self.currentState
        for i in range(0,self.additionalChannel,1):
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

        #dummy = self.checkOverRange(next_state)
        return next_state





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

    def __init__(self, learning_rate=0.01, state_size=6, action_size=4, hidden_size=64):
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

    def choice_best_action_number(self, state,movables_number):
        #0~3までの数値が返ってくる。
        best_actions_num = []
        max_action_value = -999

        reshaped_state = self.reshapeAndScaleForTain(state)
        predicted_act_vals = self.model.predict(np.reshape(reshaped_state,(1,6)))
        #もでrの出力がなんか逆、、、、
        predicted_act_vals = np.extend_all(predicted_act_vals)
        # 最大値探索の時にmovablesに入っていない要素は0にしたいから。
        predicted_movables_act = np.zeros(4)

        for number in movables_number:
            #←array([0., 0., 0., 0.])
            #→array([[ 0.        ,  0.        , -0.00715196,  0.        ]],
                    #dtype=float32)
            predicted_movables_act[number] = predicted_act_vals[number]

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
            #print("current=")
            #print(i)

            while True:
                #量子化誤差があるため、指定桁数より大きめでクロップする
                if i <= round(currentStep,num + 2):
                    scaledData.append(round(currentStep, num))
                    break

                currentStep += step
        
            #print("scaled=")
            #print(scaledData[index])
            index += 1
        
        return scaledData

    def reshapeAndScaleForTain(self,state):
        validData = []
        validData.extend(state[8:])

        #スケールする
        validData = self.scalling_frex(validData,0.1,1)

        return validData


    def remember_memory(self, state, action_number, reward, next_state, next_state_movables, is_completed):
        self.memory.append((state, action_number, reward, next_state, next_state_movables, is_completed))


    def replay_experience(self, batch_size):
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

                target = reward + self.alpha * self.model.predict(np.reshape(next_state,(1,6)))[0][next_action_num]

            targets[i] = self.model.predict(np.reshape(state,(1,6)))
            targets[i][action_number] = target

        #outは無効値が0になっている。
        self.model.fit(inputs, targets, epochs=1, verbose=0) #callbacks = [self.early_stopping])
        
        #減衰はもともとここにあった
        #if self.epsilon > self.e_min:
        #    self.epsilon *= self.e_decay


    def unison_shuffled_copies3(a, b, c):
        p = np.random.permutation(len(a))
        return a[p], b[p], c[p]





def trainA(self,env,dqn):
    for e in range(episodes):
        env.reset()
        state = env.get_state()

        #閾値決めもここでやってる
        env.display()

        score = 0
        for time in range(times):
            state = env.updateStateDiff()

            movables_state, movables_num = env.get_enable_actions(state)
            action_number = dqn.choice_action_num(e,state, movables_num)
            #next_stateのみ更新
            next_state = env.action(state, action_number)

            #sweep range チェックしてない

            is_completed = env.is_completed()
            reward = env.get_reward()
            score = score + reward
            #next_state = action
            #env.set_state(next_state)
            next_state_movables, nexnext_movables_num = env.get_enable_actions(next_state)
            dqn.remember_memory(state, action_number, reward, next_state, next_state_movables, is_completed)
            if is_completed or time == (times - 1):
                #print("")
                if e % 100 == 0:
                    print("episode: {}, score: {}, time {}".format(e, score, time))
                break
            state = next_state

        dqn.replay_experience(32)


def test(self,env,dqn):
    for ii in range(50):
        env.reset()
        state = env.get_state()
        env.display()

        score = 0
        for time in range(times):
            state = env.updateStateDiff()

            movables_state, movables_num = env.get_enable_actions(state)
            action_number = dqn.choice_best_action_num(state, movables_num)
            #next_stateのみ更新
            next_state = env.action(state, action_number)

            #sweep range チェックしてない

            is_completed = env.is_completed()
            reward = env.get_reward()
            score = score + reward

            if is_completed or time == (times - 1):
                #print("")
                if ii % 100 == 0:
                    print("episode: {}, score: {}, time {}".format(e, score, time))
                break
            state = next_state
episodes = 200
times = 500

dqn = DQN()
env = bias()
print("train start")

#trainA(env,dqn)
if True:
    for e in range(episodes):
        env.reset()
        state = env.get_state()

        #閾値決めもここでやってる
        env.display()

        score = 0
        for time in range(times):
            state = env.updateStateDiff()

            movables_state, movables_num = env.get_enable_actions(state)
            action_number = dqn.choice_action(e,state, movables_num)
            #next_stateのみ更新
            next_state = env.action(state, action_number)

            #sweep range チェックしてない

            is_completed = env.is_completed()
            reward = env.get_reward()
            score = score + reward
            #next_state = action
            #env.set_state(next_state)
            next_state_movables, nexnext_movables_num = env.get_enable_actions(next_state)
            dqn.remember_memory(state, action_number, reward, next_state, next_state_movables, is_completed)
            if is_completed or time == (times - 1):
                #print("")
                if e % 100 == 0:
                    print("episode: {}, score: {}, time {}".format(e, score, time))
                break
            state = next_state

        dqn.replay_experience(32)

print("train complete!")
print("test start")

test(env,dqn)

print("test complete!")
