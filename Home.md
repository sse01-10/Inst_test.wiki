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


import os
import sys
import random
import time
import numpy as np

START_EXE = 'EXE START'
R_UPDATED = 'UPDATED'
W_REQUEST_UPDATE = 'REQUEST UPDATE'
W_UPDATE_COMPLETE = 'UPDATE_COMPLETE'

W_TEST_PROCESS = 'TEST PROCESS'
R_TEST_COMPLETE = 'TEST COMPLETE'
W_REQUEST_FIELD = 'REQUEST FIELD'
R_RECIEVE_FIELD = 'RECEIVE FIELD'

R_TRAIN_COMPLETE = 'TRAIN COMPLETE'
W_TRAIN_START = 'TRAIN START'
W_PROGRAM_TERM = 'FINISH'
R_OK = 'OK'

npx = np.loadtxt('Resources\inputfile.csv',delimiter=",")

print(npx)
print(npx.shape)

npx_reshape = npx.reshape(-1,15*8*12)

print(npx_reshape)
print(npx_reshape.shape)

SCALE_STEP = 0.05
SCALE_RANGE_MIN = 0.0
SCALE_RANGE_MAX = 1.0
SCALE_DIM = 2


def Scalling_old(target):
    scalData = []
    i = 0.0
    index = 0

    for i in target:

        print("current=")
        print(i)

        for currentStep in range(0,10): #range(SCALE_RANGE_MIN,SCALE_RANGE_MAX-SCALE_STEP,SCALE_STEP):
      
            if round(currentStep * 0.1,5) <= i and i <= round(currentStep * 0.1 + SCALE_STEP,5):
                #10単位でデータ変更            
                scalData.append(round(currentStep*0.1,5))
                break
                
                #end main for
        print("scale=")
        print(scalData[index])
        index += 1

    print(scalData)
    return scalData

def Scalling_fix(target,num):
    scalData = []
    i = 0.0
    index = 0

    for i in target:

        print("current=")
        print(i)
        scalData.append(round(i,num))

        print("scale=")
        print(scalData[index])
        index += 1

    print(scalData)
    return scalData

def Scalling_frex(target,step,num):
    scalData = []
    i = 0.0
    currentStep = 0.00
    index = 0

    #場合によってはflattenする

    for i in target:
        currentStep = 0.00
        print("current=")
        print(i)

        while True:
            if i <= round(currentStep,num+2):
                scalData.append(round(currentStep, num))
                break

            currentStep += step
        
        print("scale=")
        print(scalData[index])
        index += 1
        
    return scalData


def get_input():
    inputStr = input()
    mList = inputStr.split(',')
    return mList

episodes = 500

times = 50

print(START_EXE,flush=True)

#未処理
#shuffle
#peak select
#→arrayの場合 =  np.amax(要素) or np.amax(要素,axis=0)
#→ndarrayの場合 = np.max(要素)

while True:

    inputList = get_input()

    if inputList[0] == W_REQUEST_UPDATE:
        data = R_UPDATED
        data += ','
        data += str(random.randint(0,7))
        data += ','
        data += str(random.randint(0,14))
        data += ','
        data += "n"

        print(data,flush=True)

    if inputList[0] == W_TRAIN_START:
        print(R_TRAIN_COMPLETE,flush=True)


    if inputList[0] == W_REQUEST_FIELD:
        npx_selected = npx_reshape[random.randint(0,9)]
        npx_nm = Scalling_frex(npx_selected,SCALE_STEP,SCALE_DIM)
        retData = R_RECIEVE_FIELD
        retData += ','

        for i in npx_nm:
            retData += str(i)
            retData += ','

        print(retData,flush=True)

    if inputList[0] == W_TEST_PROCESS:
        print(R_TEST_COMPLETE,flush=True)

    if inputList[0] == W_PROGRAM_TERM:
        print(R_OK,flush=True)
        break



from PIL import Image
import os
import sys
import random
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

class bias(object):
    def __init__(self):
        # 0213現在、サイズは固定にしている(Y,X) = (8,15)
        self.width = 15
        self.height =8
        self.channel = 5
        self.maze_list = []
        self.maze_current = []
        self.display_list = []

        self.currentX = 0
        self.currentY = 0
        self.currentState = []   #ここにはv1,v2,v3,v4,solarが入っているf
        
        self.threshold = 675
        #追加
        self.oldState = []
        self.is_overRange = False
        
        # データ読み込み
        
        npx212 = np.loadtxt('MNIST\\20190212_train.csv',delimiter=",")
        npx213 = np.loadtxt('MNIST\\20190213_train.csv',delimiter=",")
        npx214 = np.loadtxt('MNIST\\20190214_train.csv',delimiter=",")
        npx215 = np.loadtxt('MNIST\\20190215_train.csv',delimiter=",")
        npx218 = np.loadtxt('MNIST\\20190218_train.csv',delimiter=",")

        npx = []
        npx.extend(npx212)
        npx.extend(npx213)
        npx.extend(npx214)
        npx.extend(npx215)
        
        # (183,8,15,5)になるはず
        self.maze_list = np.reshape(npx218,[-1,self.width,self.height,self.channel])

        self.limit_pos_H_x = 15
        self.limit_pos_L_x = 0
        self.limit_pos_H_y = 8
        self.limit_pos_L_y = 0

        self.movable_vec_old = [[1,0],[-1,0],[0,1],[0,-1]] 
        self.movable_vec = [[1,0],[-1,0],[0,1],[0,-1]] 

    def reset(self):
        # x,y,ch0~4
        self.maze_current = self.maze_list[random.randint(0,len(self.maze_list[0])-1)]
        self.currentX = random.randint(0,self.width-1)
        self.currentY = random.randint(0,self.height-1)
        # ch0~4
        self.currentState = []
        self.currentState.append(self.currentX)
        self.currentState.append(self.currentY)
        
        for i in self.maze_current[self.currentX,self.currentY]:
            self.currentState.append(i)
        self.display_list = self.maze_current
        #追加
        #前回との差分を追加(teacherも入れる。)
        for j in range(5):
            self.cucurrentState.append(0)
        self.oldState = self.currentState
        self.is_overRange = False
        #追加終わり

    #displayはいずれ実装する。
    def display(self, point=None):
        # 新しい要素としてコピーする(参照元には影響が無い)
        # field_data = copy.deepcopy(self.bias)
        disp = []
        for y in range (self.height):
            x_list = []
            for x in range(self.width):
                x_list.append(self.maze_current[x,y,4])

            disp.append(x_list)

        #最後はここにコピーして "@@"のみを更新する方式に変える
        self.display_list = disp

        disp[self.currentY][self.currentX] = 0.0

        for line in disp:
            print ("\t" + "%3s " * len(line) % tuple(line))

    def show(self):
         print("x: {}, y: {},".format(self.currentX, self.currentY))

    #追加
    #ここも変更対象
    def is_completed(self):
        if len(self.currentState) > 10:
            print("overrange(is_complete)")
        if self.currentState[6] > self.threshold:
            is_completed = True
        else:
            is_completed = False

        return is_completed
    

    def get_reward(self):
        reward = 0

        if self.is_overRanges():
            reward = -100
        elif self.is_completed():
            reward = 100

        return reward
    #追加おわり

    #追加
    def is_overRanges(self):
        self.is_overRange = False

        if self.currentX > self.limit_pos_H_x or self.currentX < self.limit_pos_L_x:
            self.is_overRange = True
        elif self.currentY > self.limit_pos_H_y or self.currentY < self.limit_pos_L_y:
            self.is_overRange = True

        return is_overRange

    
    def is_overRange(self,state):
        self.is_overRange = False

        if state[0] > self.limit_pos_H_x or state[0] < self.limit_pos_L_x:
            self.is_overRange = True
        elif state[1] > self.limit_pos_H_y or state[1] < self.limit_pos_L_y:
            self.is_overRange = True

        return is_overRange

    #追加おわり

    def get_state(self):
        if len(self.currentState) == 5:
            self.currentState = self.currentX + self.currentY + self.currentState
        return self.currentState

    def set_state(self, state):
        if len(state) > 5:
            self.currentState = state
            self.currentX = state[0]
            self.currentY = state[1]
        else:
            self.currentState = state

    def get_actions(self, state):
        movables = []
        for v in self.movable_vec: 
            x = state[0] + v[0]
            y = state[1] + v[1]
            # 範囲内なら追加
            if (0 <= x < self.width and 
                0 <= y < self.height): 
                #extend?
                movable = []
                movable.extend([x,y])
                movable.extend(self.maze_current[x,y])
                movables.append(movable)
              
        if len(movables) != 0: 
            return movables 
        else: 
            return None 

#追加
    def action(self, state, action_number):

        if action_number == 0:
            state[0] += 1
        elif action_number == 1:
            state[0] -= 1
        elif action_numer == 2:
            state[1] += 1
        elif action_number == 3:
            state[1] -= 1

        return is_overRange(state)


    def updateState(self, state):
        #X,Yを含んでない点に注意
        self.currentState[5] = self.currentState[0] - self.oldState[0]
        self.currentState[6] = self.currentState[1] - self.oldState[1]
        self.currentState[7] = self.currentState[2] - self.oldState[2]
        self.currentState[8] = self.currentState[3] - self.oldState[3]
        self.currentState[9] = self.currentState[4] - self.oldState[4]
    
        return None
#追加おわり

DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'


# coding: shift-JIS

from keras.models import Sequential
from keras.layers import Dense, Activation, Flatten
from keras.optimizers import Adam, RMSprop
from collections import deque
from keras import backend as K

class DQN:
    def __init__(self):
        self.memory = deque(maxlen=100000) 
        self.epsilon = 1.0
        self.e_decay = 0.9999 # epsilon decay rate
        self.e_min = 0.01 # minimum rate of epsilon
        model = Sequential()
        #model.add(Dense(128, input_shape=(2, 8,15,5), activation='relu'))
        #追加
        #現在とt-1の時の値との差分(teacherも含める)
        model.add(Dense(64, input_shape=(10), activation='relu'))
        model.add(Flatten())
        model.add(Dense(64, activation='relu'))
        model.add(Dense(64, activation='relu'))
        model.add(Dense(4, activation='linear'))
        model.compile(loss="mse", optimizer=Adam(lr=0.0001))
        self.model = model
        self.model.summary()


    def choice_action(self, state, actionable):
        if self.epsilon >= random.random():
            return random.choice(actionable)
        else:
            return self.choice_best_action(state, actionable)

    def choice_best_action_old(self, state, actionables):
        best_actions = []
        max_action_value = -999
        for actionable in actionables:
            action_value = self.model.predict(np.array([[state, actionable]]))     

            if action_value > max_action_value:
                best_actions = [actionable,]
                max_action_value = action_value
            elif action_value == max_action_value:
                best_actions.append(actionable)
        return random.choice(best_actions)

    #0~3までの数値が返ってくる。(対応付けが重要)
    def choice_best_action_number(self, state):
        best_actions = []
        max_action_value = -999

        #追加 (余計な処理は省いてる。)
        act_vals = self.model.predict(np.array([state]))
        
        #最大値探索
        index = 0
        for act_val in act_vals:
            if act_val > max_action_value:
                best_actions = [act_vals[index],]
                max_action_value = act_val
            elif act_val == max_action_value:
                best_actions.append(act_vals[index])

            index += 1

        return random.choice(best_actions)

    def removeInvalidStateForTrain(self,state):
        if len(state) == 5:
            tmpState = np.array(state)
            tmpState.pop(-1)
            return tmpState

        validData = []#np.array(state[2:])
        validData.extend(state[2:])
        #'numpy.ndarray' object has no attribute 'pop'
        validData.pop(-1)

        return validData

    def remember_memory(self, state, action, reward, next_state, next_movables, is_completed):
        self.memory.append((state, action, reward, next_state, next_movables, is_completed))

    def replay_experience(self, batch_size):
        batch_size = min(batch_size, len(self.memory))
        minibatch = random.sample(self.memory, batch_size)
        Xarr = []
        Yarr = []
        for i in range(batch_size):
            # state(1,5) , next_state(1,5), reward(1,1), next_actionables(5?,0~4) or (0~4,5?), is_completed(1)
            state, action, reward, next_state, next_movables, is_completed = minibatch[i]

            state = self.removeInvalidStateForTrain(state)

            action = self.removeInvalidStateForTrain(action)

            next_state = self.removeInvalidStateForTrain(next_state)

            input_action = [state, action]
            if is_completed:
                target = reward
            else:
                next_rewards = []

                for ii in next_movables:
                    ii = self.removeInvalidStateForTrain(ii)
                    
                    np_next_s_a = np.array([[next_state,ii]])
                    next_rewards.append(self.model.predict(np_next_s_a))
                # target(X,1)
                target = reward + 0.9 * np.amax(np.array(next_rewards))

            #X(batch_size, 5,5)
            Xarr.append(input_action)

            #Y(batch_size,1,5)
            Yarr.append(target)

        np_Y = np.array([Yarr]).T
        #Error when checking input: expected dense_1_input to have 3 dimensions, but got array with shape (32, 2)
        ab = np.array(Xarr)

        #追加
        #ここは
        self.model.fit([Xarr], np_Y, epochs=1, verbose=1)
        if self.epsilon > 0.01:
            self.epsilon *= 0.9999

    def unison_shuffled_copies3(a, b, c):
        p = np.random.permutation(len(a))
        return a[p], b[p], c[p]


#start
dqn = DQN()

episodes = 500

times = 50

env = bias()

# e = epi
for e in range(episodes):
    # 初期状態リスト（バラバラになっている状態）を設定
    env.reset()
    # ここで環境から状態を1つ取得(つまり初期状態)
    state = env.get_state()
    #env.display()
    
    score = 0
    # time = step
    for time in range(times):
        # 行動可能を調べてセット
        # ここで可能のみしか抽出されないからrewardでは判定の必要がない？
        # movables = [[6, 9, array([0.55, 0.57, 0...52, 0.6 ])], [7, 10, array([0.56, 0.54, 0...52, 0.57])], [7, 8, array([0.56, 0.55, 0...52, 0.58])]]
        movables = env.get_actions(state)
        action = dqn.choice_action(state, movables)
        #next_state = dqn.choice_action(state, movables)
        is_completed = env.is_completed()
        reward = env.get_reward()
        score = score + reward
        #next_state、つまりactionがおかしいときがある。
        next_state = action
        env.set_state(next_state)
        next_movables = env.get_actions(next_state)
        dqn.remember_memory(state, action, reward, next_state, next_movables, is_completed)
        if is_completed or time == (times - 1):
            #print("")
            if e % 10 == 0:
                print("episode: {}, score: {}, time {}".format(e, score, time))
            break
        state = next_state
        #env.show()

    dqn.replay_experience(32)


print("train complete!")

    #検証
def test_sequence():
    movables = env.get_actions(stateT)
    stateT = env.get_state()
    next_stateT = dqn.choice_best_action(stateT, movables)
    env.set_state(next_stateT)
    env.display()


for _ in range(5):
    print("")
    print("")
    env.reset()
    #env.display()
    stateT = env.get_state()
    steps = 0
    scoreT = 0
    env.display()
    for _ in range(100):
        updateState(stateT)
        #ここで離散値に変換]
        

        #movables = env.get_actions(stateT)
        stateT = env.get_state()
        action_number = dqn.choice_best_action_number(stateT)
        env.action(action_number)
        reward = env.get_reward()
        scoreT = scoreT + reward
        env.set_state(action)
        stateT = action
        print("current X: {0} \t Y: {1}\n".format(stateT[0], stateT[1]))
        #print("current step: {0} \t score: {1}\n".format(steps, scoreT))
        #env.display()
        #test_sequence()
        if env.is_completed():
            print("goal!")
            break
