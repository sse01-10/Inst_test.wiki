#!/usr/bin/env python
# -*- coding: utf-8 -*-
from __future__ import print_function

from Simulator.envi_v4 import bias
from Simulator.loadData import load
from Utils_DQN import Actor, Memory, QNetwork
import os
import numpy as np
#import argparse


def convertNgAction(action, x, y):
    '''
    # for envi_v3
       X
       0 1 2 3 4 5 6 7 8 9 10 11 12 13 14
    Y 0  
      1
      2
      3
      4
      5
      6
      7

    '''
    if x == 0 and action == 1:
        return 0, True
    elif x == 14 and action == 0:
        return 1, True
    elif y == 0 and action == 3:
        return 2, True
    elif y == 7 and action == 2:
        return 3, True

    return action, False

MAX_EPISODES = 200
MAX_STEPS = 200
MEMORY_SIZE = 500
STATE_SIZE = 12

ACTION_SIZE = 5
HIDDEN_SIZE = 10
LEARNING_RATE = 0.01
BATCH_SIZE = 32
NICE_BATCH_SIZE = 32

GAMMA = 0.9

DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__))
MODEL_FILE_NAME = DIRECTORY_NAME + '/model.h5'
LOG_FILE_NAME = DIRECTORY_NAME + '/log.txt'

isLearned = False
isDebugExe = False
pointX = 0
pointY = 0
oldPointX = 0
oldPointY = 0
loss = 0.00
isOverThreashold = False

print('Start Argparse')
#parser = argparse.ArgumentParser()
#parser.add_argument('--isOverThreashold', type=bool, default=False, help='false:not goal position / true:goal position')
#info = parser.parse_args()
#info.isOverThreashold = False

print('Complete Argparse')

mainQN = QNetwork(
    state_size = STATE_SIZE, 
    action_size = ACTION_SIZE, 
    hidden_size = HIDDEN_SIZE, 
    learning_rate = LEARNING_RATE)

targetQN = QNetwork(
    state_size = STATE_SIZE, 
    action_size = ACTION_SIZE, 
    hidden_size = HIDDEN_SIZE,
    learning_rate = LEARNING_RATE)

memory = Memory(max_size=MEMORY_SIZE)
niceMemory = Memory(max_size=MEMORY_SIZE)
actor = Actor()

ld = load(5)
tData, vData = ld.getAllData()
bi = bias()
env = bi.make(tData, vData, 'sim')

print('Start Main')

for episode in range(MAX_EPISODES): 
    if(isLearned):
        #stop
        break

    targetQN = mainQN   

    tempState = env.reset(isChangeMap=False)
    state = np.reshape(tempState[2:], [1, STATE_SIZE])
    pointX = tempState[0]
    pointY = tempState[1]
    episode_reward = 0
    info.isOverThreashold = False

    for t in range(MAX_STEPS + 1):
        if isDebugExe == False:
            action = actor.get_action2(state, t, ACTION_SIZE,mainQN, pointX, pointY, info.isOverThreashold)
        else:
            action = actor.get_action(state, mainQN)

        tempState, reward, done, info = env.step(action)
        next_state = np.reshape(tempState[2:], [1, STATE_SIZE])
        oldPointX = pointX
        oldPointY = pointY
        pointX = tempState[0]
        pointY = tempState[1]

        # reward setting
        if done:
            next_state = np.zeros(state.shape)
        else:
            reward = 0

        if reward == 1:
            niceMemory.add((state, action, reward, next_state))
        else:
            memory.add((state, action, reward, next_state))

        state = next_state

        if done:
            if(memory.len() > BATCH_SIZE and niceMemory.len() > NICE_BATCH_SIZE):
                history = mainQN.replay2(memory, niceMemory, BATCH_SIZE, NICE_BATCH_SIZE, GAMMA,STATE_SIZE, ACTION_SIZE, targetQN)
                loss = history.history['loss'][19]
                targetQN = mainQN
            break
    
    with open(LOG_FILE_NAME, 'a') as f:
        if done:
            print('End Episode %d : %d Steps: loss %f reward: %d' % (episode, t, loss, reward))
            text = 'Episode:'+ str(episode) +':Steps:' + str(t) + ':loss:'+ str(loss) +':reward:' + str(reward) + '\n'
            f.write(text)
        else:
            print('Could not End Episode %d : %d Steps' % (episode, t))
            text = 'Episode '+ str(episode) +':Steps:' + str(t) + ':loss:\n'
            f.write(text)

mainQN.saveModel(MODEL_FILE_NAME)
print('End Main')


#EOF Main


import numpy as np
import tensorflow as tf
from collections import deque
from keras.models import Sequential, model_from_json
from keras.layers import Dense
from keras.optimizers import Adam
from keras import backend as K
from tensorflow.python.keras.models import load_model

class Actor:

    def get_action2(self, state, episode, action_num, targetQN, x, y, isGole, goleThreshold = 0.7):
        if isGole == True:
            if np.random.uniform(0, 1) < goleThreshold:
                action = 4
                return action

        epsilon = 0.001 + 0.9 / (1.0+episode)

        if epsilon <= np.random.uniform(0, 1):
            retTargetQs = targetQN.model.predict(state)[0]
            action = np.argmax(retTargetQs)

        else:
            if x==0 and y == 0:
                action = np.random.choice([0, 2, 4])
            elif x == 0 and y == 7:
                action = np.random.choice([0, 3, 4])
            elif x == 14 and y == 0:
                action = np.random.choice([1, 2, 4])
            elif x == 14 and y == 7:
                action = np.random.choice([1, 3, 4])
            elif x == 0:
                action = np.random.choice([0, 2, 3, 4])
            elif x == 14:
                action = np.random.choice([1, 2, 3, 4])
            elif y == 0:
                action = np.random.choice([0, 1, 2, 4])
            elif y == 7:
                action = np.random.choice([0, 1, 3, 4])
            else:
                action = np.random.randint(action_num)

        return action


    def get_action(self, state, targetQN):
        retTargetQs = targetQN.model.predict(state)[0]
        action = np.argmax(retTargetQs)
        return action


class Memory:
    def __init__(self, max_size=1000):
        self.buffer = deque(maxlen=max_size)

    def add(self, experience):
        self.buffer.append(experience)

    def sample(self, batch_size):
        idx = np.random.choice(np.arange(len(self.buffer)), size=batch_size, replace=False)
        return [self.buffer[ii] for ii in idx]

    def len(self):
        return len(self.buffer)

    def clear(self):
        self.buffer.clear()

    def popleft(self):
        return self.buffer.popleft()


class QNetwork:
    def saveModel(self,fileName):
        self.model.save(fileName)
    
    def loadModel(self,fileName):
        del self.model
        self.model = load_model(fileName)

    def __init__(self, learning_rate=0.01, state_size=4, action_size=2, hidden_size=10):
        self.model = Sequential()
        self.model.add(Dense(hidden_size, activation='relu', input_dim=state_size))
        self.model.add(Dense(hidden_size, activation='relu'))
        self.model.add(Dense(hidden_size, activation='relu'))
        self.model.add(Dense(action_size, activation='linear'))
        self.optimizer = Adam(lr=learning_rate)
        #self.model.compile(loss=self.huberloss, optimizer= Adam(lr=learning_rate))
        self.model.compile(loss='mean_squared_error', optimizer= Adam(lr=learning_rate))

    def huberloss(self, y_true, y_pred):
        err = y_true - y_pred
        cond = K.abs(err) < 1.0
        L2 = 0.5 * K.square(err)
        L1 = (K.abs(err) - 0.5)
        loss = tf.where(cond, L2, L1)  # Keras does not cover where function in tensorflow :-(
        return K.mean(loss)

    def replay(self, memory, batch_size, gamma, state_size, action_size, targetQN):
        inputs = np.zeros((batch_size, state_size))
        targets = np.zeros((batch_size, action_size))
        mini_batch = memory.sample(batch_size)

        for i, (state_b, action_b, reward_b, next_state_b) in enumerate(mini_batch):
            inputs[i:i + 1] = state_b
            target = reward_b

            if not (next_state_b == np.zeros(state_b.shape)).all(axis=1):
                retmainQs = self.model.predict(next_state_b)[0]
                next_action = np.argmax(retmainQs)
                target = round(reward_b + gamma * targetQN.model.predict(next_state_b)[0][next_action], 3)
                
            targets[i] = self.model.predict(state_b)
            targets[i][action_b] = target
        history = self.model.fit(inputs, targets, epochs=20, verbose=0)
        
        return history


    def replay2(self, memory, nice_memory, batch_size, nice_batch_size, gamma, state_size, action_size, targetQN):
        inputs = np.zeros((batch_size+nice_batch_size, state_size))
        targets = np.zeros((batch_size+nice_batch_size, action_size))
        mini_batch = memory.sample(batch_size)
        nice_mini_batch = nice_memory.sample(nice_batch_size)
        num = 0

        for i, (state_b, action_b, reward_b, next_state_b) in enumerate(mini_batch):
            inputs[i:i + 1] = state_b
            target = reward_b

            if not (next_state_b == np.zeros(state_b.shape)).all(axis=1):
                retmainQs = self.model.predict(next_state_b)[0]
                next_action = np.argmax(retmainQs)
                target = round(reward_b + gamma * targetQN.model.predict(next_state_b)[0][next_action], 3)
                
            targets[i] = self.model.predict(state_b) 
            targets[i][action_b] = target 
            num += 1

        for i, (state_b, action_b, reward_b, next_state_b) in enumerate(nice_mini_batch):
            j = i + num
            inputs[j:j + 1] = state_b
            target = reward_b

            if not (next_state_b == np.zeros(state_b.shape)).all(axis=1):
                retmainQs = self.model.predict(next_state_b)[0]
                next_action = np.argmax(retmainQs) 
                target = round(reward_b + gamma * targetQN.model.predict(next_state_b)[0][next_action], 3)
                
            targets[j] = self.model.predict(state_b) 
            targets[j][action_b] = target

        history = self.model.fit(inputs, targets, epochs=20, verbose=0)
        
        return history


# EOF Utility



#!/usr/bin/env python
# -*- coding: utf-8 -*-

#load data start

import numpy as np
import os

class load:
    def __init__(self,version):
        self.width = 15
        self.height = 8
        self.channel = 6

        npx = []
        npx_test = []

        if version == 5:
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0218_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0219_normal.csv',delimiter=","))         
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0222_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0223_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0225_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0226_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0227_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0228_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0304_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0501_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0503_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0513_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0514_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0515_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0517_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0520_normal.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\norm_0_1023\\0522_normal.csv',delimiter=","))

            npx_test.extend(np.loadtxt('Input\\norm_0_1023\\0220_normal_t.csv',delimiter=","))
            npx_test.extend(np.loadtxt('Input\\norm_0_1023\\0518_normal_t.csv',delimiter=","))
            npx_test.extend(np.loadtxt('Input\\norm_0_1023\\0521_normal_t.csv',delimiter=","))

        elif version == 4:
            npx.extend(np.loadtxt('Input\\v4\\1.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\v4\\2.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\v4\\3.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\v4\\4.csv',delimiter=","))
            npx_test = np.loadtxt('Input\\v4\\5.csv',delimiter=",")
        elif version == 3:
            npx.extend(np.loadtxt('Input\\v3\\1.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\v3\\2.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\v3\\3.csv',delimiter=","))
            npx.extend(np.loadtxt('Input\\v3\\4.csv',delimiter=","))
            npx_test = np.loadtxt('Input\\v3\\5.csv',delimiter=",")
        elif version == 2:
            npx.extend(np.loadtxt('Resources\\Ape-X_v2\\v4\\1.csv',delimiter=","))
            npx.extend(np.loadtxt('Resources\\Ape-X_v2\\v4\\2.csv',delimiter=","))
            npx.extend(np.loadtxt('Resources\\Ape-X_v2\\v4\\1.csv',delimiter=","))
            npx.extend(np.loadtxt('Resources\\Ape-X_v2\\v4\\1.csv',delimiter=","))
            npx_test = np.loadtxt('Resources\\Ape-X_v2\\v4\\t.csv',delimiter=",")

        self.maze_list = np.reshape(npx,[-1,self.width,self.height,self.channel])

        testl1 = self.maze_list[0]
        testl2 = self.maze_list[1]

        self.test_list = np.reshape(npx_test,[-1,self.width,self.height,self.channel])

    def getAllData(self):
        return self.maze_list, self.test_list

    def getData(self, isTest=False):
         if isTest == True:
            return self.test_list
         else:
            return self.maze_list




import glob
import os
from datetime import datetime
import pandas as pd

class csv_concatter():
    def __init__(self, capacity):
        SOURCE_DIR = "C:\\Development\\"

        log_files = glob.glob(SOURCE_DIR + "\\*.csv")

        progress = 0

        csv_list = []

        for log_file in log_files:
            if progress % 10 == 0:
                print(str(progress) + "/" + str(len(log_files)))
            progress += 1
            
            df = pd.read_csv(log_file, engine='python')
            csv_list.append(df)

        df = pd.concat(csv_list)

        df.to_csv(SOURCE_DIR + "\\concate.csv", index = False, encoding='utf-8')

import random
import shutil

class file_splt():
    def __init__(self):
        SOURCE_DIR = "C:\\Development\\source\\"
        TRAIN_DIR = "C:\\Development\\dest\\train\\"
        TRAIN_VAL_DIR = "C:\\Development\\dest\\train_val\\"
        TEST_DIR = "C:\\Development\\dest\\test\\"

        os.makedirs(TRAIN_DIR, exist_ok = True)
        os.makedirs(TRAIN_VAL_DIR, exist_ok = True)
        os.makedirs(TEST_DIR, exist_ok = True)

        image_files = glob.glob(SOURCE_DIR + "*.csv")
        random.shuffle(image_files)

        progress = 0

        train_len = int(len(image_files) * 0.8)
        for i in range(train_len):
            shutil.move(image_files[i], TRAIN_DIR)
    
            progress += 1
            if (progress % 100 == 0):
                print(str(progress) + "/" + str(len(image_files)))

        val_len = int((len(image_files) - train_len) / 2)
        for i in range(train_len, train_len + val_len):
            shutil.move(image_files[i], TRAIN_VAL_DIR)

            progress += 1
            if (progress % 100 == 0):
                print(str(progress) + "/" + str(len(image_files)))

        for i in range(train_len + val_len, len(image_files)):
            shutil.move(image_files[i], TEST_DIR)

            progress += 1
            if (progress % 100 == 0):
                print(str(progress) + "/" + str(len(image_files)))

        print("end")

# loadData EOF


#!/usr/bin/env python
# -*- coding: utf-8 -*-

#env start
import os
import sys
import random
import numpy as np

class bias(object):
    def make(self, tData, vData, env_name="", targetRate = 0.995):
        self.env_name = env_name
        self.targetRate = targetRate
        self.width = 15
        self.height = 8
        self.channel = 6
        self.additionalChannel = 6
        self.index_teacher = 5
        self.field_all = []
        self.field = []
        self.test_fields = []
        self.renderData = []
        self.reward = 0
        self.done = False
        self.action_space = 5
        self.selectedAction = 0

        self.currentState = []
        self.threshold = 0.995
        self.currentMax = 0
        self.currentTarget = []
        self.oldState = []
        self.is_overRange = False
        
        self.reward_not_target = -1
        self.reward_out_range = -1
        self.reward_continue = 0
        self.reward_complete = 1
        self.history = []

        self.field_all = np.array(tData) #np.reshape(npx,[-1,self.width,self.height,self.channel])
        self.test_fields = np.array(vData) #np.reshape(npx_test,[-1,self.width,self.height,self.channel])

        self.reset()

        return self

    def reset(self,isChangeMap=True, isTest=False):
        self.is_overRange = False
        self.done = False
        self.history = []

        if isChangeMap:
            self.currentTarget = []

            if isTest == True:
                self.field = np.array(self.test_fields[random.randint(0,len(self.test_fields) - 1)])
            else:
                index = random.randint(0,len(self.field_all) - 1)
                self.field = np.array(self.field_all[index])

        x = random.randint(0,self.width - 1)
        y = random.randint(0,self.height - 1)

        # ch0~4
        self.currentState = []
        self.currentState.append(x)
        self.currentState.append(y)
        
        for i in self.field[x,y]:
            self.currentState.append(i)

        for j in range(self.additionalChannel):
            self.currentState.append(0)
        self.oldState = np.array(self.currentState)

        if isChangeMap:
            self.set_threashold()

        return self.currentState


    def set_threashold(self, point=None):
        #np.set_printoptions(threshold=np.inf)

        disp = []
        tmpMax = 0.0
        self.currentMax = 0.0
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                x_list.append(self.field[x,y,self.index_teacher])
            tmpMax = max(x_list)
            if tmpMax > self.currentMax:
                self.currentMax = tmpMax

        self.threshold = self.currentMax * self.targetRate

        #set targetList
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                a = self.field[x,y,self.channel - 1]
                if self.field[x,y,self.channel - 1] > self.threshold:
                    x_list.append([x,y])
            self.currentTarget.extend(x_list)



    def render(self,episode, step, filePath='', number=0):
        np.set_printoptions(threshold=np.inf,suppress=True)

        self.renderData = np.array([
                       ['__','__','__','__','__','__','__','__','__','__','__','__','__','__','__','__','__'],
                       ['__','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','__'],
                       ['__','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','__'],
                       ['__','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','__'],
                       ['__','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','__'],
                       ['__','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','__'],
                       ['__','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','__'],
                       ['__','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','__'],
                       ['__','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','   ','__'],
                       ['__','__','__','__','__','__','__','__','__','__','__','__','__','__','__','__','__']])

        copy_currentTarget = []

        for copy_currentTarget in self.currentTarget:
            self.renderData[int(copy_currentTarget[1])+1,int(copy_currentTarget[0])+1] = 'x'

        copy_history = []
        for copy_history in self.history:
            self.renderData[int(copy_history[0]+1),int(copy_history[1])+1] = copy_history[2]

        if self.renderData[int(self.currentState[1]+1),int(self.currentState[0])+1] == 'x':
            self.renderData[int(self.currentState[1]+1),int(self.currentState[0])+1] = 'k'
        else:
            if self.selectedAction != 4:
                self.renderData[int(self.currentState[1]+1),int(self.currentState[0])+1] = 'o'

        with open(filePath,'a') as f:
            f.write('actNumber:' + str(number) + ',episode:' + str(episode) + ',step:' + str(step) + '\n')
            f.write(str(self.renderData) + '\n')

        np.set_printoptions(threshold=1000,suppress=True)

        return self.get_renderData()


    def get_renderData(self):
        return self.format_array()


    def format_array(self):
        n = len(self.renderData) - 1
        ret = "FIELD_DATA_,"
        for i, x in enumerate(self.renderData):
            if i != 0:
                ret += ' '
            ret += ', '.join(['{}'.format(xx) for xx in x])
            if i != n:
                ret += '\n'
        return ret



    def get_reward(self, actNum):
        reward = self.reward_continue
        isOverThreashold = False
        is_completed = False

        if self.currentState[self.index_teacher + 2] > self.threshold:
            isOverThreashold = True

        if actNum == 4:
            is_completed = True

            if isOverThreashold:
                reward = self.reward_complete                
            else:
                 reward = self.reward_not_target   
                 
        return reward, is_completed, isOverThreashold



    def step(self, act):
        tmpState = np.array(self.currentState)
        self.selectedAction = act
        isOverThreashold = False
        #parser = argparse.ArgumentParser()
        #parser.add_argument('--isOverThreashold', type=bool, default=False, help='false:not goal position / true:goal position')
        #args = parser.parse_args()

        if self.is_overRange == True:

            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, False

        if act == 0:
            tmp = [tmpState[1],tmpState[0],"r"]
            self.history.append(tmp)    
            tmpState[0] += 1

        elif act == 1:
            tmp = [tmpState[1],tmpState[0],"l"]
            self.history.append(tmp)
            tmpState[0] -= 1
        elif act == 2:
            tmp = [tmpState[1],tmpState[0],"d"]
            self.history.append(tmp)
            tmpState[1] += 1
        elif act == 3:
            tmp = [tmpState[1],tmpState[0],"u"]
            self.history.append(tmp)
            tmpState[1] -= 1
        elif act == 4:
            tmp = [tmpState[1],tmpState[0],"s"]
            self.history.append(tmp)
            tmpState[0] += 0
            tmpState[1] += 0

        if tmpState[0] <= (self.width-1) and tmpState[0] >= 0 and tmpState[1] <= (self.height-1) and tmpState[1] >= 0:
            self.is_overRange = False
        else:
            self.is_overRange = True
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, False

        nextState = np.zeros(14)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]
        nextState[2:8] = np.array(self.field[int(tmpState[0]),int(tmpState[1])][0:6])

        nextState[8] = nextState[2] - tmpState[2]
        nextState[9] = nextState[3] - tmpState[3]
        nextState[10] = nextState[4] - tmpState[4]
        nextState[11] = nextState[5] - tmpState[5]
        nextState[12] = nextState[6] - tmpState[6]
        nextState[13] = nextState[7] - tmpState[7]

        self.oldState = np.array(self.currentState)
        self.currentState = np.array(nextState)

        self.reward, self.done, isOverThreashold = self.get_reward(act)

        return self.currentState, self.reward, self.done, isOverThreashold


    def SetDebugDeg(self, x,y):
        isOverThreashold = False

        #parser = argparse.ArgumentParser()
        #parser.add_argument('--isOverThreashold', type=bool, default=False, help='false:not goal position / true:goal position')
        #args = parser.parse_args()
        
        debugState = np.array(self.currentState)

        nextState = np.zeros(14)
        nextState[0] = x
        nextState[1] = y
        nextState[2:8] = np.array(self.field[int(x),int(y)][0:6])

        nextState[8] = nextState[2] - debugState[2]
        nextState[9] = nextState[3] - debugState[3]
        nextState[10] = nextState[4] - debugState[4]
        nextState[11] = nextState[5] - debugState[5]
        nextState[12] = nextState[6] - debugState[6]
        nextState[13] = nextState[7] - debugState[7] 

        self.currentState = np.array(nextState)

        isOverThreashold = False
        self.reward, self.done, isOverThreashold  = self.get_reward()

        return self.currentState, self.reward, self.done, isOverThreashold

#memo


#アジャイル開発？
#専任ではないため具体的な期日は決められない。
#開発手順、実運用を考えた時、実際に作成しようとしているシステムが
#どれに当てはまるのか


#0.ステークホルダー要求から設計
#1.システム構成図
#  ベースとなるアーキテクチャ
#2.各デバイスの役割、関連図
#3.DB設計
#4.


#inputは全部同じにしてresetがかかっても同じ入力が選択されるように加工する
#設定時間かかる
#方針
#1.sano model読み込みのエラーが解消しない場合
#  1.1.
#■ラズパイで実行
#①asを使用しない
# from keras import backend
# load(ファイル名, custom_objects={"K":backend,})

#■PCで実行(PCではcustom_objectsが無くても動く認識ですが、合ってますか？)
#②asを使用する
# from keras import backend as K
# load(ファイル名, custom_objects={"K":K,})


#□ストーリーの例
#やりたいこと
#　→利用シーンで考える：どういったときに、どこで使うものか、何を対象として？
#実現する上での障害はあるか？　(なぜカメラではいけなかったか。)
#　→監視されている感、プライバシーの問題
#代替品としてこれまで何を試したのか、それぞれの課題は？
#　→〇〇〇、△△△、...
#辿り着いた代替品
#　→赤外線アレイセンサ（オールハンズの発表のアレ）
#課題は？
#　→①視野角・分解能
#　　②認識方法
#どのように解決するか　←今ココ
#　→①センサを増やす、モータを使う
#　　②AI　
#実際に利用する
#　→フィードバックを得る。
#改善～

#□役割分担
#1.入力用のフォーマット定義
#  →AI研 が IoT研に報告
#  　センサで取れるデータ(形式や、値の上限など)はIoT研 が AI研に提供
#2.ラズパイ + YOLO動作環境構築
#  →AI研
#3.2.で 動作確認
#  →ここでYOLO人物検知がうまくできないようであればAIを利用した学習データ(センサ値+教師信号)は人手でやることになりそう
#4.学習データ溜め
#  →IoT研
#5.学習用ネットワーク作成～学習～試行錯誤
#  →AI研
#6.実機識別用プログラム作成
#  →AI研
#7.実機で動かす。 ←ひまわりはここで躓いている、PCで保存したモデルをラズパイで読み込めない
#  →IoT研

#□AI開発側の視点
#これからデータ取りをするためどういったデータを取得すれば
#やりたいことが実現できるかを考える
#　→赤外線アレイセンサの値を学習させて人物を検知する
#課題は？
#　→データ集め、教師データ作り
#案1
#一般的な手法
#人がいるときといない時で教師信号を開発者が変えて地道に集める
#案2
#既存AIを流用する。(後述)
#ネットワーク構造は？
#　→CNN

#既存AIの流用
#仮定：YOLOの精度が高いならば、教師信号を自動で作れるのでは？(人の認知・判断の機械化：藤野さん資料から）
#やろうとしていること
#　→赤外線アレイセンサの画角と合うようにUSBカメラの画角を調整
#　　ある程度合わせたら、画像のクロップをエッジ側(IoT研？)で処理してAI入力
#　　YOLO出力結果を教師信号として、エッジ側でセンサ値とマージ(タイムスタンプが主キー）し、データを溜める。
#　　エッジデバイスはラズパイを想定。理由は下記
#!!副産物として、YOLOをラズパイで使えるようになれば、梅澤さん案件にも進展があるかもしれない。
#  進展はなくとも他の提案等する際にPCでデモするよりウケが良さそう。

#相談事項
#1.ピクセル単位で教師信号を付加するか、画像全体で見たときに人がいるかどうかで教師信号を付加するか
#　→やりたいこと、を実現するためにはどちらが必要かをIoT研究会と相談
#　　単に人がいるかどうかを検知したいだけなのか、あるいは何人いるのか、まで知りたいのか。
#2.センサ１つを学習させてほかのセンサにも利用するか、2つや３つ横並びさせて合体させたものを学習させるか
#3.


#□IoT開発側の視点
#１つのセンサをそのまま置いただけでは画角が足りない。
#　→案１：モータでセンサを動かす。
#　　　　　ひまわりの経験から、モーターがヘタり再現性が低い事が課題となりそう。
#　→案２：センサを増やして並列化。
#　　　　　コストとサイズの問題
#カメラモジュールからのimageデータをエッジでAI入力の形式に加工
#案2では、センサを3台横並びと同じ画角で。


#センサーサイド、サーバーサイドで作業を分けられるようにしたい
#実運用上の課題をクリアしていくことで実案件寄りの開発ができるのでは？

#センサー(ハードウェア)サイド
# 物理的なサイズの制約は？
# 視野角だけでなく、距離は問題ない？
# センサ値からヒートマップを作るときの閾値と分解能ってどうやって決めてる？
# センサ毎に個体値があっても共通のものを使いまわせる??


#サーバーサイド
#MQTT(Pub/Sub)は基本的には、送りっぱなし
#            　　　もらうだけの構造
#最新のデータであることをどのように知るか？
#　→日付情報(タイムスタンプ)？
#視野拡大のためにセンサーが複数になるとどのセンサ値がどのセンサからの値なのかを識別する必要がある。
#　→機器IDの導入
#受信データの欠損を検知できるか？(checksum) / 途中で止まってしまったら？
#　→仕様にwillメッセージというものがある
#セキュリティの問題をどう対処するか？
#データ溜めるのにDBを使うとしたら、主キーは？TimeStamp??（DBあまりよくわかってない）
#いっそのこと、MQTTブローカーを開発するところから始める？？
#https://gist.github.com/voluntas/14a3421585bb08379314



#メモ
#センサーノードの通信方法は？ネットワークトポロジー(メッシュ、スター等）https://qiita.com/masapiko/items/20bdcec59e9c2da3af36
#　→電源供給は電池によるものか、コンセントからか（安定的か）
#センサーノードが複数になると（視野拡大のため）どのセンサ値がどのセンサからの値なのかを識別する必要がある。
#　→機器IDの導入
#シンクノード、センサノード、中継ノード
#MQTT http://devcenter.magellanic-clouds.com/learning/mqtt-spec.html
#接続
#39?チャネルそれぞれアドバタイジングしていく

#IoT研の次年度活動
#  ビジネスにする。

#手順を踏んで考える、スマートエスイーを参考にすると・・・
#IoTイノベーション手法 https://www.jstage.jst.go.jp/article/oukan/2018/0/2018_B-3-4/_pdf/-char/ja
#1.ブレスト～親和図作成　←この辺まではやっているはず
#　アイデアの発散～収束

#2.ビジネスモデルキャンバス/リーンキャンバス
#　顧客はだれか、どんな価値を提供し、収益構造や販促チャネル等を1つの表にまとめる

#3.SCAIグラフ
#　実現したい機能(価値提案)をセンサなどのデバイスと関連付けるのに利用
#  以下4つの層がある。
#　1.(I)～をしたい：〇〇機能
#  2.(A)知識処理：取得したセンサ値を利用して何をする？
#       可視化なのか、識別なのか、予測なのか、最適化なのか
#  3.(C)どんな値をセンシングすれば実現できる？(温度とかそういうもの）
#  4.(S)どのセンサを使えば3.の値を取得できる？

#4.オープン/クローズ戦略
#　ビジネスモデルキャンバスの提供する技術～外部調達・チャネルを補強するためのもの
#　提供するサービスのコア技術(外部に対して非公開にするもの)と、
#　外部リソースを利用するものを図式化
#  コアリソース、知識リソース、製造リソース(物理デバイスとか)、展開リソースの4つに分類される。
#  例えば、YOLOは外部の知識リソースの利用。
#  ラズパイやカメラを利用するなら製造？リソース
#  コア技術はそれを利用して作成したカメラレスの人物検知技術
#  展開リソースは佐々木さんを通じて既存顧客に対して(新規領域拡大のため)

#5.事業化シナリオの作成
#  あまり覚えてない

#6.projectFMEA
#　サービス実現において起こりうるリスクの発想と対応策を検討する事ができる
#  あまり覚えてない

#GDTA （要件定義～要求分析のフェーズで利用）
#  複雑な要求に対して形式的な方法で解決する
#  目標を段階的に分ける、対応する1階層下の目標が全て達成できていれば、その階層の目標は達成できる。という考え方
#  overall goal（メインのゴール)
#  major goal　（メインのゴールを細分化）
#  sub goal　（さらに細分化）
#  Decision：達成の過程で行っている判断
#  SA request：判断に必要な情報


#作るものが大体定まったら・・・
#ユーザーストーリーマッピング
#　実際に利用する流れをイメージしながら機能を列挙
#  機能の抜け漏れを防ぐ
#  アジャイル開発で段階的なリリースをする場合などに、各リリースでどの機能を提供するかをここで割り当てる。



from keras import backend as K
load(fileName, custom_objects={"K":K,})
