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

class bias(object):
    def __init__(self):
        self.width = 15
        self.height =8
        self.channel = 6
        self.additionalChannel = 6
        self.index_teacher = 5
        self.input_dim = self.channel + self.additionalChannel
        self.maze_list = []
        self.maze_current = []
        self.test_list = []
        self.display_list = []

        self.currentX = 0
        self.currentY = 0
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
        #npx220 = np.loadtxt('MNIST\\20190220_train.csv',delimiter=",")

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

    def reset(self,isTest = False):
        if isTest == True:
            self.test_list = self.maze_list[random.randint(0,len(self.maze_list[0])-1)]
        else:
            self.maze_current = self.maze_list[random.randint(0,len(self.maze_list[0])-1)]
        # x,y,ch0~4
        
        self.currentX = random.randint(0,self.width-1)
        self.currentY = random.randint(0,self.height-1)
        # ch0~4
        self.currentTarget = []
        self.currentState = []
        self.currentState.append(self.currentX)
        self.currentState.append(self.currentY)
        
        for i in self.maze_current[self.currentX,self.currentY]:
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
        for y in range (self.height):
            x_list = []
            for x in range(self.width):
                x_list.append(self.maze_current[x,y,self.index_teacher])

            disp.append(x_list)
            tmpMax = max(x_list)
            if tmpMax > self.currentMax:
                self.currentMax = tmpMax

        self.display_list = disp
        self.threshold = self.currentMax * 0.98;

        #set targetList
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                a = self.maze_current[x,y,self.channel-1]
                if self.maze_current[x,y,self.channel-1] > self.threshold:
                    x_list.append([x,y])
            self.currentTarget.extend(x_list)
    

        disp[self.currentY][self.currentX] = 0.0

        #for line in disp:
        #    print ("\t" + "%3s " * len(line) % tuple(line))

    def show(self):
         print("x: {}, y: {},".format(self.currentX, self.currentY))


    def is_completed(self):
        if self.currentState[self.index_teacher+2] > self.threshold:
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

    def is_overRanges(self):
        is_overRange = False

        if self.currentX > self.limit_pos_H_x or self.currentX < self.limit_pos_L_x:
            is_overRange = True
        elif self.currentY > self.limit_pos_H_y or self.currentY < self.limit_pos_L_y:
            is_overRange = True

        return is_overRange

    
    def checkOverRange(self,state):
        self.is_overRanged = False

        if state[0] >= self.limit_pos_H_x or state[0] < self.limit_pos_L_x:
            self.is_overRanged = True
        elif state[1] >= self.limit_pos_H_y or state[1] < self.limit_pos_L_y:
            self.is_overRanged = True

        return self.is_overRanged

    def get_state(self):
        if len(self.currentState) == self.channel:
            self.currentState = self.currentX + self.currentY + self.currentState
        return self.currentState

    def set_state(self, state):
        if len(state) > self.channel:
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

    def get_enable_actions(self, next_state):
        if self.checkOverRange(next_state) == True:
            return None
        
        next_action_states = []
        if next_state[0] + 1 < self.width:
            next_action_state = []
            next_action_state.extend([next_state[0]+1,next_state[1]])
            next_action_state.extend(self.maze_current[next_state[0]+1,next_state[1]])
            next_action_state.extend(0 - next_state[0])
            next_action_states.append(next_action_state)

        if next_state[0] -1 >= 0:
            next_action_state = []
            next_action_state.extend([next_state[0]-1,next_state[1]])
            next_action_state.extend(self.maze_current[next_state[0]-1,next_state[1]])
            next_action_states.append(next_action_state)


        if next_state[1] + 1 < self.height:
            next_action_state = []
            next_action_state.extend([next_state[0],next_state[1]+1])
            next_action_state.extend(self.maze_current[next_state[0],next_state[1]+1])
            next_action_states.append(next_action_state)

        if next_state[1] -1 >= 0:
            next_action_state = []
            next_action_state.extend([next_state[0],next_state[1]-1])
            next_action_state.extend(self.maze_current[next_state[0],next_state[1]-1])
            next_action_states.append(next_action_state)

        return next_action_states


    def updateState(self, state):
        self.currentState[7] = self.currentState[0] - self.oldState[0]
        self.currentState[8] = self.currentState[1] - self.oldState[1]
        self.currentState[9] = self.currentState[2] - self.oldState[2]
        self.currentState[10] = self.currentState[3] - self.oldState[3]
        self.currentState[11] = self.currentState[4] - self.oldState[4]
        self.currentState[12] = self.currentState[5] - self.oldState[5]

        self.oldState = self.currentState        

        return self.currentState

    #for debug
    def get_target(self):
        return self.currentTarget

    def action(self, state, action_number):

        if action_number == 0:
            state[0] += 1
        elif action_number == 1:
            state[0] -= 1
        elif action_number == 2:
            state[1] += 1
        elif action_number == 3:
            state[1] -= 1

        dummy = self.checkOverRange(state)
        return state





DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'


# coding: shift-JIS

from keras.models import Sequential
from keras.layers import Dense, Activation, Flatten
from keras.optimizers import Adam, RMSprop
from collections import deque
from keras import backend as K
from keras.callbacks import EarlyStopping
from keras import metrics

class DQN:
    def __init__(self):
        self.memory = deque(maxlen=100000) 
        self.epsilon = 1.0
        self.e_decay = 0.9999#0.9999 # epsilon decay rate
        self.e_min = 0.01 # minimum rate of epsilon
    
        model = Sequential()
        model.add(Dense(64, input_shape=(12,1), activation='relu'))
        model.add(Flatten())
        model.add(Dense(64, activation='relu'))
        model.add(Dense(64, activation='relu'))
        model.add(Dense(4, activation='linear'))
        model.compile(loss="mse", optimizer=RMSprop(lr=0.001), metrics=[metrics.categorical_crossentropy, metrics.mae, metrics.categorical_accuracy])
        self.model = model
        self.early_stopping = EarlyStopping(monitor = 'val_loss', patience = 3, verbose = 1)
        self.model.summary()
#In [104] not use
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

    def choice_action(self, state):
        if self.epsilon >= random.random():
            
            return random.randint(0,3)
        else:
            return self.choice_best_action_number(state)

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


    def choice_best_action_old2(self, state, actionables):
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
        #教師データと位置x,y情報を外す
        if len(state) == 6:
            tmpState = np.array(state)
            #tmpState.pop(-1)
            return tmpState

        validData = []
        validData.extend(state[2:])
        #validData.pop(-1)

        validData = Scalling_frex(validData,0.1,1)

        return validData

    def remember_memory(self, state, action_number, reward, next_state, next_action_states, is_completed):
        #old
        #self.memory.append((state, action, reward, next_state, next_movables, is_completed))
        self.memory.append((state, action_number, reward, next_state, next_action_states, is_completed))

    def replay_experience(self, batch_size):
        batch_size = min(batch_size, len(self.memory))
        minibatch = random.sample(self.memory, batch_size)
        Xarr = []
        Yarr = []
        for i in range(batch_size):
            # state(1,5) , next_state(1,5), reward(1,1), next_actionables(5?,0~4) or (0~4,5?), is_completed(1)
            #old
            #state, action, reward, next_state, next_movables, is_completed = minibatch[i]
            state, action_number, reward, next_state, next_action_states, is_completed = minibatch[i]

            state = self.removeInvalidStateForTrain(state)

            next_state = self.removeInvalidStateForTrain(next_state)

            #input_action = [state, action_number]
            if is_completed:
                target = reward
            else: #終わるまでやらせる。
                next_rewards = []
                if next_action_states == None:
                    continue

                for ii in next_action_states:
                    ii = self.removeInvalidStateForTrain(ii)
                    
                        #np_next_s_a = np.array([[next_state,ii]])
                    #Error when checking input: expected dense_1_input to have 3 dimensions, but got array with shape (6, 1)
                    next_rewards.append(self.model.predict(ii))
                    # target(X,1)
                    #q_value = Q_s_a + self.alpha * ( r_s_a +  self.gamma * mQ_s_a - Q_s_a)
                target = reward + 0.9 * np.amax(np.array(next_rewards))

            Xarr.append(state)
            Yarr.append(target)

        np_X = np.array(Xarr)
        np_Y = np.array([Yarr]).T

        self.model.fit(np_X, np_Y, epochs=1, verbose=1, callbacks = [self.early_stopping])
        if self.epsilon > self.e_min:
            self.epsilon *= self.e_decay

    def unison_shuffled_copies3(a, b, c):
        p = np.random.permutation(len(a))
        return a[p], b[p], c[p]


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

#start
dqn = DQN()

episodes = 200

times = 500

env = bias()

for e in range(episodes):
    env.reset()
    state = env.get_state()
    env.display()

    score = 0
    for time in range(times):
        #state = env.updateState(state)
        state = env.get_state()
        action_number = dqn.choice_action(state)
        next_state = env.action(state, action_number)
        
        #movables = env.get_actions(state)
        #action = dqn.choice_action(state, movables)
        is_completed = env.is_completed()
        reward = env.get_reward()
        score = score + reward
        #next_state = action
        env.set_state(next_state)
        next_action_states = env.get_enable_actions(next_state)
        dqn.remember_memory(state, action_number, reward, next_state, next_action_states, is_completed)
        if is_completed or time == (times - 1):
            #print("")
            if e % 100 == 0:
                print("episode: {}, score: {}, time {}".format(e, score, time))
            break
        state = next_state

    dqn.replay_experience(32)


print("train complete!")

    #検証
def test_sequence():
    movables = env.get_actions(stateT)
    stateT = env.get_state()
    next_stateT = dqn.choice_best_action_number(stateT)
    env.set_state(next_stateT)
    env.display()


for _ in range(100):
    print("")
    env.reset(True)
    env.display()
    stateT = env.get_state()
    steps = 0
    scoreT = 0
    env.display()
    times = 0

    for times in range(100):
        #stateT = env.updateState(stateT)
        stateT = env.get_state()
        scaledState = Scalling_frex(state,0.05,2)
        action_number = dqn.choice_best_action_number(stateT)
        next_state = env.action(stateT, action_number)
        
        #movables = env.get_actions(state)
        #action = dqn.choice_action(state, movables)
        is_completed = env.is_completed()
        reward = env.get_reward()
        scoreT = scoreT + reward
        #next_state = action
        env.set_state(next_state)


        #print("current X: {0} \t Y: {1}".format(stateT[0], stateT[1]))
        #print("current step: {0} \t score: {1}\n".format(steps, scoreT))
        #env.display()
        #test_sequence()
        if env.is_completed():
            #print("current X: {0} \t Y: {1}\t time: {2}".format(stateT[0], stateT[1],times))
            break

    print("current X: {0} \t Y: {1}\t time: {2}".format(stateT[0], stateT[1],times))
