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

side_num = 2
im = Image.open(画像ファイル名)
bias = bias(im, side_num)
bias.show()

class bias():
    def __init__(self, image, side_num):
        self.width, self.height = image.size
        self.side_num = side_num

        self.piece_w = self.width / side_num
        self.piece_h = self.height / side_num
        self.step = 10
        self.SIZE_X = 15
        self.SIZE_Y = 8

        self.pos_states = []
        self.piece_images = []
        self.piece_numbers = []
        self.start_piece_numbers = []

        last_index = side_num ** 2 - 1
        self.blank_number = last_index

        # 初期化部にてstate配列にデータを設定する
        # csvにて読み込んだ全角度の試行を1データとする
        # 0212時点では 150試行程度
        # 1リセットごとにいずれかの試行の環境が読み取られる
        # 配列の形式 (self.SIZE_Y, self.SIZE_X, self.INPUT_CHANNEL)

        for piece_index in range(last_index):
            w_pos = (piece_index % side_num) * self.piece_w
            h_pos = int(piece_index / side_num) * self.piece_h

            piece_image = image.crop((int(w_pos), int(h_pos), int(w_pos + self.piece_w), int(h_pos + self.piece_h)))

            self.piece_images.append(piece_image)
            self.piece_numbers.append(piece_index)

        blank_image = Image.new('RGB', (int(self.piece_w), int(self.piece_h)))
        self.piece_images.append(blank_image)
        self.piece_numbers.append(self.blank_number)

        random_list = list(range(1000))

        # #メモ：ここでバラバラにしておく。
        # #メモ：それを揃えるのが目的なので。
        while(self.is_completed()):

          random.shuffle(random_list)

          for i in random_list:
              i %= 4
              if i == 0:
                  self.action('right')
              elif i == 1:
                  self.action('left')
              elif i == 2:
                  self.action('up')            
              elif i == 3:
                  self.action('down')
          for _ in range(side_num):
              self.action('right')
              self.action('down')


        self.start_piece_numbers = self.piece_numbers[:]

    def reset(self):
        self.piece_numbers = self.start_piece_numbers[:]

    def show(self):
        back_image = Image.new('RGB', (int(self.width), int(self.height)))

        for piece_index in range(self.side_num ** 2):
            w_pos = (piece_index % self.side_num) * self.piece_w
            h_pos = int(piece_index / self.side_num) * self.piece_h            

            back_image.paste(self.piece_images[self.piece_numbers[piece_index]], (int(w_pos), int(h_pos)))

        im_list = np.asarray(back_image)

        plt.xticks(color="None")
        plt.yticks(color="None")
        plt.tick_params(length=0)
        plt.imshow(im_list)
        plt.show()

    def right_action_state(self):
        blank_index = self.piece_numbers.index(self.blank_number)

        # 現在の状態をどのような方法で取得するべきか
        # 誰が持つべきか → self
        # self内でstateを生成。
        # 生成したstateはmainで条件判定と行動選択、reward計算で利用
        # 1epi単位で共通の環境を利用するか、1step単位で異なる環境を使うか。
        # if 大体同じ
        #    問題ない
        # if 場合によって異なる
        # 　 いつまでもCompleteしない
        # => reset() epi 間は同じ環境を使い続ける
        # 環境データの持ち方が問題
        # (x,y,v1,v2,v3,v4,v_cen,{vac1,vac2,vac3,vac4,vac_cen})
        state = []
        state = self.pos_state
        # 範囲判定
        if is_overRange(state) != True:
            pos_state.pos_x += self.step

        #if (blank_index % self.side_num) != self.side_num - 1:
        #    state = self.piece_numbers[:]
        #    state[blank_index], state[blank_index + 1] = state[blank_index + 1], state[blank_index]
        return state

    def left_action_state(self):
        blank_index = self.piece_numbers.index(self.blank_number)

        state = []
        if (blank_index % self.side_num) != 0: 
            state = self.piece_numbers[:]
            state[blank_index], state[blank_index - 1] = state[blank_index - 1], state[blank_index]
        return state    

    def up_action_state(self):
        blank_index = self.piece_numbers.index(self.blank_number)

        state = []
        if int(blank_index / self.side_num) != 0:
            state = self.piece_numbers[:]
            state[blank_index], state[blank_index - self.side_num] = state[blank_index - self.side_num], state[blank_index]
        return state  

    def down_action_state(self):
        blank_index = self.piece_numbers.index(self.blank_number)

        state = []
        if int(blank_index / self.side_num) != self.side_num - 1:
            state = self.piece_numbers[:]
            state[blank_index], state[blank_index + self.side_num] = state[blank_index + self.side_num], state[blank_index]
        return state  

    def action(self, direction):
        state = []
        if direction == 'right':
            state = self.right_action_state()
            if state:
                self.piece_numbers = state

        elif direction == 'left':
            state = self.left_action_state()
            if state:
                self.piece_numbers = state

        elif direction == 'up':
            state = self.up_action_state()
            if state:
                self.piece_numbers = state

        elif direction == 'down':
            state = self.down_action_state()
            if state:
                self.piece_numbers = state

        else:
             print("invalid action")

    threshold = 0.5
    def is_completed(self):
        # selfかどうかは検討
        # centerBiasはtranには利用したくはないが、状態しては持っておく必要がある
        if self.centerBias > threshold:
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


    limit_pos_H_x = 140
    limit_pos_L_x = 0
    limit_pos_H_y = 130
    limit_pos_L_y = 60

    def is_overRange(self):
        is_overRange = False

        if self.pos_x > limit_pos_H_x or self.pos_x < limit_pos_L_x:
            is_overRange = True
        elif self.pos_y > limit_pos_H_y or self.pos_y < limit_pos_L_y:
            is_overRange = True

        return is_overRange

    def is_overRange(state_pos):
        is_overRange = False
        
        if state_pos.pos_x > limit_pos_H_x or state_pos.pos_x < limit_pos_L_x:
            is_overRange = True
        elif state_pos.pos_y > limit_pos_H_y or state_pos.pos_y < limit_pos_L_y:
            is_overRange = True

        return is_overRange

    def get_state(self):
        return self.piece_numbers

    def set_state(self, state):
        self.piece_numbers = state

    def get_actionable(self):
        states = []
        state = self.right_action_state()
        if state:
            states.append(state)
        state = self.left_action_state()
        if state:
            states.append(state)
        state = self.up_action_state()
        if state:
            states.append(state)
        state = self.down_action_state()
        if state:
            states.append(state)

        return states    

class state_pos():
    pos_x
    pos_y
    v1
    v2
    v3
    v4
    v5




from keras.models import Sequential
from keras.layers import Dense, Activation, Flatten
from keras.optimizers import Adam, RMSprop
from collections import deque
from keras import backend as K

class DQN:
    def __init__(self, state_size):
        self.state_size = state_size 
        self.memory = deque(maxlen=100000) 
        self.epsilon = 1.0
        model = Sequential()
        # 状態はx,yのときのv1~4に加えて、centerBiasとv1~4の変動
        # 利用するのは8状態
        model.add(Dense(128, input_shape=(2, self.state_size), activation='relu'))
        model.add(Flatten())
        model.add(Dense(128, activation='relu'))
        model.add(Dense(128, activation='relu'))
        model.add(Dense(1, activation='linear'))
        model.compile(loss="mse", optimizer=Adam(lr=0.0001))
        self.model = model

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
            state, next_state, reward, next_actionables, is_completed = minibatch[i]
            input_states = [state, next_state]
            if is_completed:
                target = reward
            else:
                next_rewards = []
                for actionable in next_actionables:
                    next_rewards.append(self.model.predict(np.array([[next_state, actionable]])))
                target = reward + 0.9 * np.amax(np.array(next_rewards))
            X.append(input_states)
            Y.append(target)
        n_X = np.array(X)
        n_Y = np.array([Y]).T
        self.model.fit(n_X, n_Y, epochs=1, verbose=0)
        if self.epsilon > 0.01:
            self.epsilon *= 0.9999




#start
dqn = DQN(side_num**2)

episodes = 20000

times = 100

# e = epi
for e in range(20000):
    # 初期状態リスト（バラバラになっている状態）を設定
    bias.reset()
    # ここで環境から状態を1つ取得
    state = bias.get_state()
    # time = step
    for time in range(times):
        # 行動可能を調べてセット
        # ここで可能のみしか抽出されないからrewardでは判定の必要がない？
        movables = bias.get_actionable()
        
        next_state = dqn.choice_action(state, movables)
        is_completed = bias.is_completed()
        bias.set_state(next_state)
        next_actionables = bias.get_actionable()
        dqn.remember_memory(state, next_state, bias.get_reward(), next_actionables, is_completed)
        if is_completed or time == (times - 1):
            if e % 1000 == 0:
                print("episode: {}, time {}".format(e, time))
            break
        state = next_state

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