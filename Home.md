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
        # self.side_num = side_num
        self.s_list = []
        self.maze_list = []
        self.e_list = []
        self.maze_current = []

        self.currentX = 0
        self.currentY = 0
        self.currentState = []   #ここにはv1,v2,v3,v4,solarが入っている
        #self.piece_w = self.width / side_num
        #self.piece_h = self.height / side_num
        self.step = 1

        # データ読み込み
        npx = np.loadtxt('MNIST\\20190212_train.csv',delimiter=",")
        print(npx)
        print(npx.shape)
        # (183,15,8,5)になる。
        self.maze_list = np.reshape(npx,[-1,self.width,self.height,self.channel])

        print(self.maze_list)
        print(self.maze_list.shape)       

        self.pos_states = []
        self.piece_images = []
        self.piece_numbers = []
        self.start_piece_numbers = []

        self.limit_pos_H_x = 15
        self.limit_pos_L_x = 0
        self.limit_pos_H_y = 8
        self.limit_pos_L_y = 0
        self.maze = maze 
        #fieldのinit内の変数を格納
        # generatorの戻り値↓
        # return self.maze_list, start_point, goal_point
        self.start_point = start_point 
        self.goal_point = goal_point 
        self.movable_vec = [[1,0],[-1,0],[0,1],[0,-1]] 
        self.field_data = []
        self.field_datas = []
        #last_index = side_num ** 2 - 1
        #self.blank_number = last_index

        # 初期化部にてstate配列にデータを設定する
        # csvにて読み込んだ全角度の試行を1データとする
        # 0212時点では 150試行程度
        # 1リセットごとにいずれかの試行の環境が読み取られる
        # 配列の形式 (self.SIZE_Y, self.SIZE_X, self.INPUT_CHANNEL)

    def reset(self):
        # ここで、事前にゴールがどこかを設定しておく?
        print(self.maze_list)
        print(len(self.maze_list[0]))
        # x,y,ch0~4
        self.maze_current = self.maze_list[random.randint(0,len(self.maze_list[0])-1)]
        print(maze_current)
        print(maze_current.shape)
        self.currentX = random.randint(0,self.width-1)
        self.currentY = random.randint(0,self.height-1)
        # ch0~4
        self.currentState = self.maze_current[self.currentY,self.currentX]

        # self.piece_numbers = self.start_piece_numbers[:]

    #displayはいずれ実装する。
    def display(self, point=None):
        # 新しい要素としてコピーする(参照元には影響が無い)
        # field_data = copy.deepcopy(self.bias)
        for line in maze_current:
                print ("\t" + "%3s " * len(line) % tuple(line))

    def right_action_state(self):

        #実際には候補を探しているだけでは？

        state = [] #self.currentState #ここに5ch分のデータが入ってる
        # 範囲判定(temp変数上でずらした後に判定した方がいいかも、、）
        self.currentX += 1
        if self.is_overRange() == True:
            self.currentX -= 1
        else:
            state = self.maze_current[self.currentX+1,self.currentY]
            return state #ここに5ch分のデータが入ってる

    def left_action_state(self):
        state = [] #self.currentState #ここに5ch分のデータが入ってる
        # 範囲判定(temp変数上でずらした後に判定した方がいいかも、、）
        self.currentX -= 1
        if is_overRange() == True:
            self.currentX += 1
        else:
            state = self.maze_current[self.currentX-1,self.currentY]
            return state #ここに5ch分のデータが入ってる

    def up_action_state(self):
        state = [] #self.currentState #ここに5ch分のデータが入ってる
        # 範囲判定(temp変数上でずらした後に判定した方がいいかも、、）
        #         (X側とY側で分けて適切な方を読んで判断したほうがいいかも。。。）
        self.currentY += 1
        if is_overRange() == True:
            self.currentY -= 1
        else:
            #案1
            state = self.maze_current[self.currentY+1,self.currentX]
            #案2
            state = [self.currentX, self.currentY +1 ,self.maze_current[self.currentY+1,self.currentX]]
            return state #ここに5ch分のデータが入ってる 

    def down_action_state(self):
        state = [] #self.currentState #ここに5ch分のデータが入ってる
        # 範囲判定(temp変数上でずらした後に判定した方がいいかも、、）
        #         (X側とY側で分けて適切な方を読んで判断したほうがいいかも。。。）
        self.currentY -= 1
        if is_overRange() == True:
            self.currentY +=1           
        else:
            sate = self.maze_current[self.currentX,self.currentY-1]
            return state #ここに5ch分のデータが入ってる 

    def action(self, direction):
        print("called action")
        state = []
        if direction == 'right':
            state = self.right_action_state()
            if state:
                self.currentState = state

        elif direction == 'left':
            state = self.left_action_state()
            if state:
                self.currentState = state

        elif direction == 'up':
            state = self.up_action_state()
            if state:
                self.currentState = state

        elif direction == 'down':
            state = self.down_action_state()
            if state:
                self.currentState = state

        else:
             print("invalid action")

    threshold = 0.63
    def is_completed(self):
        # selfかどうかは検討
        # centerBiasはtranには利用したくはないが、状態しては持っておく必要がある
        if self.currentState[4] > threshold:
            is_completed = True
        else:
            is_completed = False

        return is_completed


    def get_reward(self):

        reward = 0

        if self.is_completed():
            reward = 100
        elif self.is_overRange():
            reward = -1

        return reward

    def is_overRange(self):
        is_overRange = False

        if self.currentX > self.limit_pos_H_x or self.currentX < self.limit_pos_L_x:
            is_overRange = True
        elif self.currentY > self.limit_pos_H_y or self.currentY < self.limit_pos_L_y:
            is_overRange = True

        return is_overRange


    def get_state(self):
        return self.currentState

    def set_state(self, state):
        #これだと、環境の中のどの状態なのかわからない
        self.currentState = state

    def get_actionable(self):
        states = []

        state = self.right_action_state()
        # or is not None
        if state != None:
            states.append(state)

        state = self.left_action_state()        
        if state != None:
            states.append(state)

        state = self.up_action_state()
        if state != None:
            states.append(state)

        state = self.down_action_state()
        if state != None:
            states.append(state)

        return states

    #(stateは点p[0] = Y, p[1] = Xである前提)
    def get_actions(self, state):
          for v in self.movable_vec: 
              y = state[0] + v[0] 
              x = state[1] + v[1] 
              # 範囲内なら追加
              if (0 <= x < len(self.width) and 
                     0 <= y < len(self.height)): 
                     movables.append([y,x,self.maze_current[y,x]])  
              
          if len(movables) != 0: 
              return movables 
          else: 
              return None 



#チェック項目
# 最初のレイヤーのinput_shapeの中身
# state , states(stateの集合)の中身
# piece_numbersがstateと同じ形式であるかどうか
# action()は呼ばれているか
# displatの使われ方





# coding: shift-JIS

from keras.models import Sequential
from keras.layers import Dense, Activation, Flatten
from keras.optimizers import Adam, RMSprop
from collections import deque
from keras import backend as K
from envSolar import *

class DQN:
    def __init__(self):
        self.memory = deque(maxlen=100000) 
        self.epsilon = 1.0
        self.e_decay = 0.9999 # epsilon decay rate
        self.e_min = 0.01 # minimum rate of epsilon
        model = Sequential()
        # 状態はx,yのときのv1~4に加えて、centerBiasとv1~4の変動
        # 利用するのは8状態 (sizeY,sizeX,channelNum) = (8,15,5)
        # 元が図全体を入れているのであれば、下記{※2は謎。x,yの意味？}
        model.add(Dense(128, input_shape=(2, 8,15,5), activation='relu'))
        # 元が各stateのみを入れているのであれば、下記{※2は謎}
        model.add(Dense(128, input_shape=(2,5), activation='relu'))
        model.add(Flatten())
        model.add(Dense(128, activation='relu'))
        model.add(Dense(128, activation='relu'))
        model.add(Dense(1, activation='linear'))
        model.compile(loss="mse", optimizer=Adam(lr=0.0001))
        self.model = model
        self.model.summary()
#In [104]
    # model for neural network(MAZE)
    def build_model(self):
        model = Sequential()
        model.add(Dense(128, input_shape=(2,2), activation='tanh'))
        model.add(Flatten())
        model.add(Dense(128, activation='tanh'))
        model.add(Dense(128, activation='tanh'))
        model.add(Dense(1, activation='linear'))
        model.compile(loss="mse", optimizer=RMSprop(lr=self.learning_rate))
        return model

    def choice_action(self, state, actionable):
        if self.epsilon >= random.random():
            return random.choice(actionable)
        else:
            return self.choice_best_action(state, actionable)

    def choice_best_action(self, state, actionables):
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

    def remember_memory(self, state, next_state, reward, next_actionables, is_completed):
        self.memory.append((state, next_state, reward, next_actionables, is_completed))

    def replay_experience(self, batch_size):
        batch_size = min(batch_size, len(self.memory))
        minibatch = random.sample(self.memory, batch_size)
        X = []
        Y = []
        for i in range(batch_size):
            # state(1,5) , next_state(1,5), reward(1,1), next_actionables(5?,0~4) or (0~4,5?), is_completed(1)
            state, next_state, reward, next_actionables, is_completed = minibatch[i]
            # input_states(5,5)
            input_states = [state, next_state]
            if is_completed:
                target = reward
            else:
                next_rewards = []
                #actionable(1,5) in next_actionabled(0~4,5)
                for actionable in next_actionables:
                    #next_rewards(X,1)
                    next_rewards.append(self.model.predict(np.array([[next_state, actionable]])))
                # target(X,1)
                target = reward + 0.9 * np.amax(np.array(next_rewards))

            #X(batch_size, 5,5)
            X.append(input_states)

            #Y(batch_size,1,5)
            Y.append(target)
        # n_x(s(t), s(t+1))の組合わせ
        n_X = np.array(X)
        # n_y(s(t), s(t+1))の組合わせ
        n_Y = np.array([Y]).T
        self.model.fit(n_X, n_Y, epochs=1, verbose=0)
        if self.epsilon > 0.01:
            self.epsilon *= 0.9999




#start
dqn = DQN(5)

episodes = 20000

times = 100

env = bias()

# e = epi
for e in range(20000):
    # 初期状態リスト（バラバラになっている状態）を設定
    bias.reset(env)
    # ここで環境から状態を1つ取得(つまり初期状態)
    state = bias.get_state(env)
    # time = step
    for time in range(times):
        # 行動可能を調べてセット
        # ここで可能のみしか抽出されないからrewardでは判定の必要がない？
        movables = bias.get_actionable(state)
        
        next_state = dqn.choice_action(at, state, movables)
        is_completed = bias.is_completed(env)
        bias.set_state(env, next_state)
        next_actionables = bias.get_actionable(env)
        dqn.remember_memory(state, next_state, bias.get_reward(), next_actionables, is_completed)
        if is_completed or time == (times - 1):
            if e % 1000 == 0:
                print("episode: {}, time {}".format(e, time))
            break
        state = next_state
        print("time=" + time)

    dqn.replay_experience(32)




    #検証
bias.reset()
bias.show()
def test_sequence():
  movables = bias.get_actionable()
  state = bias.get_state()
  next_state = dqn.choice_best_action(state, movables)
  bias.set_state(next_state)
  bias.show()

for _ in range(100):
  test_sequence()
  if bias.is_completed():
    break
