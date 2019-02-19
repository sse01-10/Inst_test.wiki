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


# coding: shift-JIS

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
        self.currentState = []   #ここにはv1,v2,v3,v4,solarが入っている
        self.threshold = 675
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
            reward = -1
        elif self.is_completed():
            reward = 100

        return reward

    def is_overRanges(self):
        is_overRange = False

        if self.currentX > self.limit_pos_H_x or self.currentX < self.limit_pos_L_x:
            is_overRange = True
        elif self.currentY > self.limit_pos_H_y or self.currentY < self.limit_pos_L_y:
            is_overRange = True

        return is_overRange

    
    def is_overRange(self,state):
        is_overRange = False

        if state[0] > self.limit_pos_H_x or state[0] < self.limit_pos_L_x:
            is_overRange = True
        elif state[1] > self.limit_pos_H_y or state[1] < self.limit_pos_L_y:
            is_overRange = True

        return is_overRange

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
        model.add(Dense(64, input_shape=(2,4), activation='relu'))
        model.add(Flatten())
        model.add(Dense(64, activation='relu'))
        model.add(Dense(64, activation='relu'))
        model.add(Dense(1, activation='linear'))
        model.compile(loss="mse", optimizer=Adam(lr=0.0001))
        self.model = model
        self.model.summary()
#In [104]
    # model for neural network(import MAZE)
    def build_model(self):
        model = Sequential()
        model.add(Dense(128, input_shape=(2,4), activation='tanh'))
        model.add(Flatten())
        model.add(Dense(128, activation='tanh'))
        model.add(Dense(128, activation='tanh'))
        model.add(Dense(1, activation='linear'))
        model.compile(loss="mse", optimizer=RMSprop(lr=self.learning_rate))

        early_stopping = EarlyStopping(monitor = 'val_loss', patience = 3, verbose = 1)
        model_checpoint = ModelCheckpoint(
                            filepath = MODEL_FILE_NAME,
                            monitor = 'val_loss',
                            verbose = 0,
                            save_best_only = True,
                            save_weights_only = False,
                            mode = 'auto')

        return model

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


    def choice_best_action(self, state, actionables):
        best_actions = []
        max_action_value = -999
        state_tmp = self.removeInvalidStateForTrain(state)
        for actionable in actionables:
            action_tmp = self.removeInvalidStateForTrain(actionable)
            action_value = self.model.predict(np.array([[state_tmp, action_tmp]]))
            if action_value > max_action_value:
                best_actions = [actionable,]
                max_action_value = action_value
            elif action_value == max_action_value:
                best_actions.append(actionable)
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
        movables = env.get_actions(stateT)
        stateT = env.get_state()
        action = dqn.choice_best_action(stateT, movables)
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
