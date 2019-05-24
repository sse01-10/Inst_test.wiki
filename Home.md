
#!/usr/bin/env python

# -*- coding: utf-8 -*-





from envi import bias

import random

import numpy as np

import tensorflow as tf

from collections import deque

from skimage.color import rgb2gray

from skimage.transform import resize

from keras.models import Model

from keras.layers import Conv2D, Flatten, Dense, Input, Lambda, concatenate

from keras import backend as K

import time



class Actor:

    def __init__(self,

                 args,

                 queues,

                 number,

                 sess,

                 param_copy_interval=400,

                 send_size=50,                  # Send () transition to shared queue in a time.

                 #action_interval=4,
                 action_interval=1,

                 #no_op_steps=30,                # Maximum number of "do nothing" actions to be performed by the agent at the start of an episode
                 no_op_steps=0,


                 epsilon=0.4,

                 alpha=7,

                 anealing=False,

                 no_anealing_steps=20000,

                 anealing_steps=1000000,

                 initial_epsilon=1.0,

                 final_epsilon=0.1):



        self.queue = queues[0]

        self.param_queue = queues[1]

        self.env_name = args.env_name

        self.num_episodes = args.num_episodes

        self.num_actors = args.num_actors

        self.frame_width = args.frame_width

        self.frame_height = args.frame_height

        self.state_length = args.state_length

        self.n_step = args.n_step

        self.gamma = args.gamma

        self.gamma_n = self.gamma**self.n_step



        self.param_copy_interval = param_copy_interval

        self.send_size = send_size

        self.action_interval = action_interval

        self.no_op_steps = no_op_steps



        self.epsilon = epsilon

        self.alpha = alpha



        self.anealing = anealing

        self.no_anealing_steps = no_anealing_steps

        self.anealing_steps = anealing_steps




        # 環境の作成
        self.env = envi.make(args.env_name)





        self.num = number

        self.num_actions = 5 #self.env.action_space.n



        self.t = 0

        self.repeated_action = 0



        self.total_reward = 0

        self.total_q_max = 0

        self.total_loss = 0

        self.duration = 0

        self.episode = 0



        if not self.anealing:

            self.epsilon = self.epsilon **(1+(self.num/(self.num_actors-1))*self.alpha) if self.num_actors != 1 else self.epsilon

        else:

            self.epsilon = initial_epsilon

            self.epsilon_step = (initial_epsilon - final_epsilon)/ anealing_steps







        self.local_memory = deque(maxlen=self.send_size*2)

        self.buffer = []

        self.R = 0



        # with tf.device("/cpu:0"):

        self.s, self.q_values, q_network = self.build_network()



        self.q_network_weights = self.bubble_sort_parameters(q_network.trainable_weights)



        self.st, self.target_q_values, target_network = self.build_network()

        self.target_network_weights = self.bubble_sort_parameters(target_network.trainable_weights)



        self.a, self.y, self.q, self.error = self.td_error_op()



        learner_params = self.param_queue.get()

        shapes = self.get_params_shape(learner_params)



        self.ph_list = [tf.placeholder(tf.float32, shape=shapes[i]) for i in range(len(shapes))]

        self.target_ph_list = [tf.placeholder(tf.float32, shape=shapes[i]) for i in range(len(shapes))]

        self.obtain_q_parameters = [self.q_network_weights[i].assign(self.ph_list[i]) for i in range(len(self.q_network_weights))]

        self.obtain_target_parameters = [self.target_network_weights[i].assign(self.target_ph_list[i]) for i in range(len(self.target_network_weights))]



        self.sess = sess



        self.sess.run(tf.global_variables_initializer())



        self.sess.run([self.obtain_q_parameters,self.obtain_target_parameters],

                      feed_dict=self.create_feed_dict(learner_params))



    def create_feed_dict(self, learner_params):

        feed_dict = {}

        for i in range(len(learner_params[0])):

            feed_dict[self.ph_list[i]] = learner_params[0][i]

            feed_dict[self.target_ph_list[i]] = learner_params[1][i]

        return feed_dict





    def get_params_shape(self, learner_params):

        shapes = []

        for p in learner_params[0]:

            shapes.append(p.shape)

        return shapes



    def bubble_sort_parameters(self, arr):

        change = True

        while change:

            change = False

            for i in range(len(arr) - 1):

                if arr[i].name > arr[i + 1].name:

                    arr[i], arr[i + 1] = arr[i + 1], arr[i]

                    change = True

        return arr





    def td_error_op(self):

        a = tf.placeholder(tf.int64, [None])

        y = tf.placeholder(tf.float32, [None])

        q = tf.placeholder(tf.float32, [None,None])

        #w = tf.placeholder(tf.float32, [None])



        # Convert action to one hot vector. shape=(BATCH_SIZE, num_actions)

        a_one_hot = tf.one_hot(a, self.num_actions, 1.0, 0.0)

        # shape = (BATCH_SIZE,)

        q_value = tf.reduce_sum(tf.multiply(q, a_one_hot), reduction_indices=1)



        # Clip the error, the loss is quadratic when the error is in (-1, 1), and linear outside of that region

        error = tf.abs(y - q_value)



        return a, y, q, error





    def build_network(self):

        #l_input = Input(shape=(4,84,84))
        l_input = Input(shape=(14,7))
        fltn = Dense(512, activation='relu', name="dense_v1_"+str(self.num))(l_input)

        v = Dense(512, activation='relu', name="dense_v1_"+str(self.num))(fltn)

        v = Dense(1, name="dense_v2_"+str(self.num))(v)

        adv = Dense(512, activation='relu', name="dense_adv1_"+str(self.num))(fltn)

        adv = Dense(self.num_actions, name="dense_adv2_"+str(self.num))(adv)

        #conv2d = Conv2D(32,8,strides=(4,4),activation='relu', data_format="channels_first")(l_input)

        #conv2d = Conv2D(64,4,strides=(2,2),activation='relu', data_format="channels_first")(conv2d)

        #conv2d = Conv2D(64,3,strides=(1,1),activation='relu', data_format="channels_first")(conv2d)

        #fltn = Flatten()(conv2d)

        #v = Dense(512, activation='relu', name="dense_v1_"+str(self.num))(fltn)

        #v = Dense(1, name="dense_v2_"+str(self.num))(v)

        #adv = Dense(512, activation='relu', name="dense_adv1_"+str(self.num))(fltn)

        #adv = Dense(self.num_actions, name="dense_adv2_"+str(self.num))(adv)

        y = concatenate([v,adv])

        l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions,))(y)

        model = Model(input=l_input,output=l_output)



        s = tf.placeholder(tf.float32, [None, self.state_length, self.frame_width, self.frame_height])

        q_values = model(s)



        return s, q_values, model



    def get_initial_state(self, observation, last_observation):

        processed_observation = np.maximum(observation, last_observation)

        processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        state = [processed_observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)





    def preprocess(self, observation, last_observation):

        processed_observation = np.maximum(observation, last_observation)

        processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        return np.reshape(processed_observation, (1, self.frame_width, self.frame_height))







    def get_action_and_q(self, state):

        action = self.repeated_action

        q = self.q_values.eval(feed_dict={self.s: [np.float32(state / 255.0)]}, session=self.sess)

        if self.t % self.action_interval == 0:

            if self.epsilon >= random.random():

                action = random.randrange(self.num_actions)

            else:

                action = np.argmax(q[0])

            self.repeated_action = action



        return action, q[0]



    def get_action_at_test(self, state):

        action = self.repeated_action



        if self.t % self.action_interval == 0:

            if random.random() <= 0.05:

                action = random.randrange(self.num_actions)

            else:

                action = np.argmax(self.q_values.eval(feed_dict={self.s: [np.float32(state / 255.0)]}))

            self.repeated_action = action



        self.t += 1



        return action



    def get_sample(self, n):

        s, a, _, _, _, q = self.buffer[0]

        _, _, _, s_, done, q_ = self.buffer[n-1]

        return s, a, self.R, s_, done, q, q_





    def run(self):# , server):

        for _ in range(self.num_episodes):

            terminal = False

            observation = self.env.reset()

            for _ in range(random.randint(1, self.no_op_steps)):

                last_observation = observation

                observation, _, _, _ = self.env.step(0)  # Do nothing

            state = self.get_initial_state(observation, last_observation)

            start = time.time()



            while not terminal:

                last_observation = observation

                action, q = self.get_action_and_q(state)



                observation, reward_ori, terminal, _ = self.env.step(action)

                reward = np.sign(reward_ori)
                
                # 必須ではないため一旦削除
                # self.env.render(mode='rgb_array')

                processed_observation = self.preprocess(observation, last_observation)

                next_state = np.append(state[1:, :, :], processed_observation, axis=0)



                self.buffer.append((state, action, reward, next_state, terminal, q))

                self.R = round((self.R + reward * self.gamma_n) / self.gamma,3)



                # n-step transition

                if terminal:      # terminal state

                    while len(self.buffer) > 0:

                        n = len(self.buffer)

                        s, a, r, s_, done, q, q_ =  self.get_sample(n)

                        self.local_memory.append((s, a, r, s_, done, q, q_))

                        self.R = round((self.R - self.buffer[0][2]) / self.gamma,3)

                        self.buffer.pop(0)

                    self.R = 0



                if len(self.buffer) >= self.n_step:

                    s, a, r, s_, done, q, q_ = self.get_sample(self.n_step)

                    self.local_memory.append((s, a, r, s_, done, q, q_))

                    self.R = self.R - self.buffer[0][2]

                    self.buffer.pop(0)



                # Add experience and priority to remote memory

                if len(self.local_memory) > self.send_size:

                    state_batch = []

                    action_batch = []

                    reward_batch = []

                    next_state_batch = []

                    terminal_batch = []

                    q_batch = []

                    qn_batch = []



                    for _ in range(self.send_size):

                        data = self.local_memory.popleft()

                        state_batch.append(data[0])

                        action_batch.append(data[1])

                        reward_batch.append(data[2])

                        #shape = (BATCH_SIZE, 4, 32, 32)

                        next_state_batch.append(data[3])

                        terminal_batch.append(data[4])

                        q_batch.append(data[5])

                        qn_batch.append(data[6])



                    #remote_memory.extend(send)

                    terminal_batch = np.array(terminal_batch) + 0

                    # shape = (BATCH_SIZE, num_actions)

                    target_q_values_batch = self.target_q_values.eval(feed_dict={self.st: np.float32(np.array(next_state_batch) / 255.0)}, session=self.sess)

                    # DDQN

                    actions = np.argmax(qn_batch, axis=1)

                    target_q_values_batch = np.array([target_q_values_batch[i][action] for i, action in enumerate(actions)])

                    # shape = (BATCH_SIZE,)

                    y_batch = reward_batch + (1 - terminal_batch) * self.gamma_n * target_q_values_batch



                    error_batch = self.error.eval(feed_dict={

                        self.s: np.float32(np.array(state_batch) / 255.0),

                        self.a: action_batch,

                        self.q: q_batch,

                        self.y: y_batch

                    }, session=self.sess)



                    send = [(state_batch[i],action_batch[i],reward_batch[i],next_state_batch[i],terminal_batch[i]) for i in range(self.send_size)]

                    self.queue.put((send,error_batch))



                state = next_state



                self.t += 1



                if self.t % self.param_copy_interval == 0:

                    while self.param_queue.empty():

                        print('Actor {} is wainting for learner params coming'.format(self.num))

                        time.sleep(4)

                    learner_params = self.param_queue.get()

                    self.sess.run([self.obtain_q_parameters,self.obtain_target_parameters],

                                  feed_dict=self.create_feed_dict(learner_params))



                if self.anealing and self.anealing_steps + self.no_anealing_steps > self.t >= self.no_anealing_steps:

                    self.epsilon -= self.epsilon_step



                self.total_reward += reward_ori

                self.total_q_max += np.max(self.q_values.eval(feed_dict={self.s: [np.float32(state / 255.0)]}, session=self.sess))

                self.duration += 1



            elapsed = time.time() - start



            text = 'EPISODE: {0:6d} / ACTOR: {1:3d} / TOTAL_STEPS: {2:8d} / STEPS: {3:5d} / EPSILON: {4:.5f} / TOTAL_REWARD: {5:3.0f} / MAX_Q_AVG: {6:2.4f} / STEPS_PER_SECOND: {7:.1f}'.format(

                self.episode + 1, self.num, self.t, self.duration, self.epsilon,

                self.total_reward, self.total_q_max / float(self.duration),

                self.duration/elapsed)



            print(text)





            with open(self.env_name+'_output.txt','a') as f:

                f.write(text+"\n")



            self.total_reward = 0

            self.total_q_max = 0

            self.total_loss = 0

            self.duration = 0

            self.episode += 1





        print("Actor", self.num, "is Over.")

        time.sleep(0.5)

# act EOF



#!/usr/bin/env python

# -*- coding: utf-8 -*-


from PIL import Image
import os
import sys
import random
import numpy as np
import matplotlib.pyplot as plt

class bias(object):
    # 毎回ファイルを読み込むと時間がかかるから工夫する


    #def __init__(self):
    def make(self, env_name=""):
        self.width = 15
        self.height = 8
        self.channel = 6
        self.additionalChannel = 6
        self.index_teacher = 5
        self.input_dim = self.channel + self.additionalChannel + 2
        self.field_all = []
        self.field = []
        self.test_fields = []
        self.display_list = []
        self.reward = 0
        self.done = False

        self.currentState = []
        self.threshold = 0.95
        self.currentMax = 0
        self.currentTarget = []
        self.oldState = []
        self.is_overRange = False
        
        self.reward_out_range = -1
        self.reward_continue = 0
        self.reward_complete = 1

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
        self.field_all = np.reshape(npx,[-1,self.width,self.height,self.channel])
        testl1 = self.field_all[0]
        testl2 = self.field_all[1]

        self.test_fields = np.reshape(npx_test,[-1,self.width,self.height,self.channel])

        self.reset()

        return self


    def reset(self,isTest=False):
        if isTest == True:
            self.field = self.test_fields[random.randint(0,len(self.test_fields[0]) - 1)]
        else:
            self.field = self.field_all[random.randint(0,len(self.field_all[0]) - 1)]
        # x,y,ch0~4
        
        x = random.randint(0,self.width - 1)
        y = random.randint(0,self.height - 1)
        # ch0~4
        self.currentTarget = []
        self.currentState = []
        self.currentState.append(x)
        self.currentState.append(y)
        
        for i in self.field[x,y]:
            self.currentState.extend(i)
        #self.display_list = self.field

        #前回との差分を追加(centerも入れる。)
        for j in range(self.additionalChannel):
            self.currentState.append(0) #数字の0で埋める
        self.oldState = self.currentState
        self.is_overRanged = False

        #thresholdの設定
        display()

        #obsを返す
        return self.currentState


    def resetold(self,isTest=False):
        if isTest == True:
            self.test_fields = self.field_all[random.randint(0,len(self.field_all[0]) - 1)]
        else:
            self.field = self.field_all[random.randint(0,len(self.field_all[0]) - 1)]
        # x,y,ch0~4
        
        x = random.randint(0,self.width - 1)
        y = random.randint(0,self.height - 1)
        # ch0~4
        self.currentTarget = []
        self.currentState = []
        self.currentState.append(x)
        self.currentState.append(y)
        
        for i in self.field[x,y]:
            self.currentState.append(i)
        self.display_list = self.field

        #前回との差分を追加 0~5 の6個 (centerも入れる。)
        for j in range(self.additionalChannel):
            self.currentState.append(0)
        self.oldState = self.currentState

        #staticの初期化
        self.is_overRanged = False
        self.done = False
        self.reward = 0
        self.threshold = 0
        self.currentMax = 0

        #thresholdの設定
        display()

        #obsを返す
        return self.currentState

    # stateは勝手に内部で更新されるという前提
    # actは1hot表記
    def step(self, act):
        tmpState = self.currentState
        
        if self.is_overRange == True:
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done
        
        # range 判定必須
        if act[0] == 1:
            tmpState[0] += 1
        elif act[1] == 1:
            tmpState[0] -= 1
        elif act[2] == 1:
            tmpState[1] += 1
        elif act[3] == 1:
            tmpState[1] -= 1
        elif act[4] == 1:
            tmpState[0] += 0
            tmpState[1] += 0

        # update後の値 0 < x < width , 0 < y < height
        if tmpState[0] < self.width-1 and tmpStete[0] >= 0 and tmpState[0] and tmpState[1] < self.height-1 and tmpState[1] >= 0:
            self.is_overRange = False
        else:
            self.is_overRange = True
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done

        #ここで内部ステータスを更新する
        nextState = np.zeros(14)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]
        next_state[2:8] = self.field[int(tmpState[0]),int(tmpState[1])][0:6]
        #nextState[2] = self.field[int(tmpState[0]),int(tmpState[1])][0]
        #nextState[3] = self.field[int(tmpState[0]),int(tmpState[1])][1]
        #nextState[4] = self.field[int(tmpState[0]),int(tmpState[1])][2]
        #nextState[5] = self.field[int(tmpState[0]),int(tmpState[1])][3]
        #nextState[6] = self.field[int(tmpState[0]),int(tmpState[1])][4]
        #nextState[7] = self.field[int(tmpState[0]),int(tmpState[1])][5]

        # 差分
        nextState[8] = nextState[2] - state[2]
        nextState[9] = nextState[3] - state[3]
        nextState[10] = nextState[4] - state[4]
        nextState[11] = nextState[5] - state[5]
        nextState[12] = nextState[6] - state[6]
        nextState[13] = nextState[7] - state[7]

        self.oldState = self.currentState
        self.currentState = nextState

        # 本来positionは知りえないが、とりあえず渡しておく。
        # reward terminal(1:done,0:conti)も返す
        # out of rangeを判定する必要がある。

        self.reward, self.done = self.get_reward()
        # self.done = self.is_completed()

        # stateにはTも含まれているため必要な部分だけを返す

        #例えば (0~12まで) self.currentState[:13], self.reward, self.done
        return self.currentState, self.reward, self.done



    def render(self):
        return


    def display(self, point=None):
        disp = []
        tmpMax = 0.0
        self.currentMax = 0.0
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                x_list.append(self.field[x,y,self.index_teacher])
            #disp.append(x_list)
            tmpMax = max(x_list)
            if tmpMax > self.currentMax:
                self.currentMax = tmpMax

        #self.display_list = disp
        self.threshold = self.currentMax * 0.95

        #set targetList
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                a = self.field[x,y,self.channel - 1]
                if self.field[x,y,self.channel - 1] > self.threshold:
                    x_list.append([x,y])
            self.currentTarget.extend(x_list)
    

       # disp[self.currentState[1]][self.currentState[0]] = 0.0



    def is_completed(self):
        #xとyを足すから+2
        if self.currentState[self.index_teacher + 2] > self.threshold:
            is_completed = True
        else:
            is_completed = False

        return is_completed


    def get_reward(self):
        reward = self.reward_continue
        is_completed = False

        #xとyを足すから+2
        if self.currentState[self.index_teacher + 2] > self.threshold:
            reward = self.reward_complete
            is_completed = True

        return reward, is_completed
    


    def get_state(self):
        return self.currentState

    def get_enable_acts(self, state):
        
        next_action_states = []
        next_action_num = []

        #ここでは、x:[0] , y:[1]として処理→ほんとにそうなっているのか？
        if state[0] + 1 < self.width and state[0] + 1 >= 0  and state[1] < self.height and state[1] >= 0:
            next_action_state = []
            next_action_state.extend((state[0] + 1,state[1]))
            next_action_state.extend(self.field[int(state[0]+1),int(state[1])])
            next_action_states.append(next_action_state)
            next_action_num.append(0)

        if state[0] - 1 >= 0 and state[0] - 1 < self.width and state[1] < self.height and state[1] >= 0:
            next_action_state = []
            next_action_state.extend((state[0] - 1,state[1]))
            next_action_state.extend(self.field[int(state[0]-1),int(state[1])])
            next_action_states.append(next_action_state)
            next_action_num.append(1)

        if state[1] + 1 < self.height and state[1] + 1 >= 0 and state[0] < self.width and state[0] >= 0:
            next_action_state = []
            next_action_state.extend((state[0] ,state[1]+1))
            next_action_state.extend(self.field[int(state[0]),int(state[1]+1)])
            next_action_states.append(next_action_state)
            next_action_num.append(2)

        if state[1] - 1 >= 0 and state[1] - 1 < self.height and state[0] < self.width and state[0] >= 0:
            next_action_state = []
            next_action_state.extend((state[0] ,state[1]-1))
            next_action_state.extend(self.field[int(state[0]),int(state[1]-1)])
            next_action_states.append(next_action_state)
            next_action_num.append(3)

        #stopは無条件で追加
        stop_action_state = []
        stop_action_state.extend((state[0] ,state[1]))
        stop_action_state.extend(self.field[int(state[0]),int(state[1])])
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
        next_action_state[2] = self.field[int(next_state[0]),int(next_state[1])][0]
        next_action_state[3] = self.field[int(next_state[0]),int(next_state[1])][1]
        next_action_state[4] = self.field[int(next_state[0]),int(next_state[1])][2]
        next_action_state[5] = self.field[int(next_state[0]),int(next_state[1])][3]
        next_action_state[6] = self.field[int(next_state[0]),int(next_state[1])][4]
        next_action_state[7] = self.field[int(next_state[0]),int(next_state[1])][5]

        #next_action_state.extend(self.field[int(next_state[0]),int(next_state[1])])
        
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


# envi EOF


#!/usr/bin/env python

# -*- coding: utf-8 -*-



import os

import multiprocessing as mp

import tensorflow as tf

import numpy as np

import argparse

import time

from envi import bias

import random

from loadData import load

from act import Actor

from learner import Learner





def actor_work(args, queues, num):

    # with tf.device('/cpu:0'):

    sess = tf.InteractiveSession()

    actor = Actor(args, queues, num, sess, param_copy_interval=2000, send_size=200)

    actor.run()



def leaner_work(args, queues):

    # with tf.device('/gpu:0'):

    sess = tf.InteractiveSession()

    leaner = Learner(args, queues, sess, batch_size=126)

    leaner.run()





#!/usr/bin/env python

# -*- coding: utf-8 -*-



import os

from envi import bias

import random

import numpy as np

import tensorflow as tf

from collections import deque

from keras.models import Model

from keras.layers import Conv2D, Flatten, Dense, Input, Lambda, concatenate

from keras import backend as K

import time

from sumtree import SumTree





class Memory:   # stored as ( s, a, r, s_ ) in SumTree

    e = 0.0

    a = 0.6



    def __init__(self, capacity):

        self.tree = SumTree(capacity)

        self.max_p = 1



    def _getPriority(self, error):

        return (error + self.e) ** self.a



    def length(self):

        return self.tree.write



    def add(self, sample, error):

        p = self._getPriority(error)

        self.tree.add(p, sample)



    def add_p(self, p, sample):

        self.tree.add(p, sample)



    def sample(self, n):

        batch = []

        idx_batch = []

        segment = self.tree.total() / n



        for i in range(n):

            a = segment * i

            b = segment * (i + 1)



            s = random.uniform(a, b)

            (idx, p, data) = self.tree.get(s)

            batch.append(data)

            idx_batch.append(idx)



        return batch, idx_batch



    def update(self, idx, error):

        p = self._getPriority(error)

        if p > self.max_p:

            self.max_p = p

        self.tree.update(idx, p)



    def update_batch(self, idx_batch, error_batch):

        p_batch = self._getPriority(error_batch)

        if np.max(p_batch) > self.max_p:

            self.max_p = np.max(p_batch)

        self.tree.update_batch(idx_batch, p_batch)











class Learner:

    def __init__(self,

                 args,

                 queues,

                 sess,

                 #target_update_interval=2500,
                 target_update_interval=1000,

                 # memory_remove_interval=100,
                 memory_remove_interval=50,
                 batch_size=512,

                 lr=0.00025/4,

                 save_interval=10000,
                 #save_interval=50000,

                 print_interval=100,

                 max_queue_no_added=2000

                 ):



        self.env_name = args.env_name

        self.load = args.load

        self.save_network_path = args.network_path

        self.replay_memory_size = args.replay_memory_size

        self.initial_memory_size = args.initial_memory_size

        self.frame_width = args.frame_width

        self.frame_height = args.frame_height

        self.state_length = args.state_length

        # self.n_step = args.n_step

        # self.gamma = args.gamma

        self.gamma_n = args.gamma**args.n_step



        self.queue = queues[0]

        self.param_queue = queues[1]



        self.target_update_interval = target_update_interval

        self.memory_remove_interval = memory_remove_interval

        self.batch_size = batch_size

        self.lr = lr

        self.save_interval = save_interval

        self.print_interval = print_interval

        self.max_queue_no_added = max_queue_no_added

        self.no_added_count = 0



        self.remote_memory = Memory(self.replay_memory_size)




        #get action num and create env 
        #return [0,1,2,3] ? , not env
        self.num_actions = 5 #envi.make(args.env_name).action_space.n



        self.t = 0

        self.total_time = 0



        self.queue_not_changed_count = 0



        # Parameters used for summary

        self.total_reward = 0

        self.total_q_max = 0

        self.total_loss = 0

        self.duration = 0

        self.episode = 0



        self.start = 0



        # with tf.device('/gpu:0'):

        with tf.variable_scope("learner_parameters", reuse=True):

            self.s, self.q_values, q_network = self.build_network()

        self.q_network_weights = self.bubble_sort_parameters(q_network.trainable_weights)



        # Create target network

        with tf.variable_scope("learner_target_parameters", reuse=True):

            self.st, self.target_q_values, target_network = self.build_network()

        self.target_network_weights = self.bubble_sort_parameters(target_network.trainable_weights)



        # Define target network update operation

        self.update_target_network = [self.target_network_weights[i].assign(self.q_network_weights[i]) for i in range(len(self.target_network_weights))]





        # Define loss and gradient update operation

        self.a, self.y, self.error_abs, self.loss, self.grad_update, self.gv, self.cl = self.build_training_op(self.q_network_weights)





        self.sess = sess

        self.sess.run(tf.global_variables_initializer())



        with tf.device("/cpu:0"):

            self.saver = tf.train.Saver(self.q_network_weights)



        # Load network

        if self.load:

            self.load_network()



        params = self.sess.run((self.q_network_weights, self.target_network_weights))

        while not self.param_queue.full():

            self.param_queue.put(params)





        # Initialize target network

        self.sess.run(self.update_target_network)





    def bubble_sort_parameters(self, arr):

        change = True

        while change:

            change = False

            for i in range(len(arr) - 1):

                if arr[i].name > arr[i + 1].name:

                    arr[i], arr[i + 1] = arr[i + 1], arr[i]

                    change = True

        return arr





    def build_network(self):

                #l_input = Input(shape=(4,84,84))
        l_input = Input(shape=(14,7))
        fltn = Dense(512, activation='relu', name="in"+str(self.num))(l_input)

        v = Dense(512, activation='relu', name="dense_v1"+str(self.num))(fltn)

        v = Dense(1, name="dense_v2"+str(self.num))(v)

        adv = Dense(512, activation='relu', name="dense_adv1"+str(self.num))(fltn)

        adv = Dense(self.num_actions, name="dense_adv2"+str(self.num))(adv)


        #l_input = Input(shape=(4,84,84))

        #conv2d = Conv2D(32,8,strides=(4,4),activation='relu', data_format="channels_first")(l_input)

        #conv2d = Conv2D(64,4,strides=(2,2),activation='relu', data_format="channels_first")(conv2d)

        #conv2d = Conv2D(64,3,strides=(1,1),activation='relu', data_format="channels_first")(conv2d)

        #fltn = Flatten()(conv2d)

        #v = Dense(512, activation='relu', name="dense_v1")(fltn)

        #v = Dense(1, name="dense_v2")(v)

        #adv = Dense(512, activation='relu', name="dense_adv1")(fltn)

        #adv = Dense(self.num_actions, name="dense_adv2")(adv)

        y = concatenate([v,adv])

        l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions,))(y)

        model = Model(input=l_input,output=l_output)



        s = tf.placeholder(tf.float32, [None, self.state_length, self.frame_width, self.frame_height])

        q_values = model(s)



        return s, q_values, model



    def huber_loss(self, x, delta=1.0):

        return tf.where(

            tf.abs(x) < delta,

            tf.square(x) * 0.5,

            delta * (tf.abs(x) - 0.5 * delta)

        )





    def build_training_op(self, q_network_weights):

        a = tf.placeholder(tf.int64, [None])

        y = tf.placeholder(tf.float32, [None])

        #w = tf.placeholder(tf.float32, [None])



        # Convert action to one hot vector. shape=(BATCH_SIZE, num_actions)

        a_one_hot = tf.one_hot(a, self.num_actions, 1.0, 0.0)

        # shape = (BATCH_SIZE,)

        q_value = tf.reduce_sum(tf.multiply(self.q_values, a_one_hot), reduction_indices=1)



        # Clip the error, the loss is quadratic when the error is in (-1, 1), and linear outside of that region

        td_error = tf.stop_gradient(y) - q_value

        errors = self.huber_loss(td_error)

        loss = tf.reduce_mean(errors)



        optimizer = tf.train.RMSPropOptimizer(self.lr, decay=0.95, epsilon=1.5e-7, centered=True)

        grads_and_vars = optimizer.compute_gradients(loss, var_list=q_network_weights)

        capped_gvs = [(grad if grad is None else tf.clip_by_norm(grad, clip_norm=40), var) for grad, var in grads_and_vars]

        grad_update = optimizer.apply_gradients(capped_gvs)



        return a, y, tf.abs(td_error), loss, grad_update ,grads_and_vars, capped_gvs



    def load_network(self):

        checkpoint = tf.train.get_checkpoint_state(self.save_network_path)

        if checkpoint and checkpoint.model_checkpoint_path:

            self.saver.restore(self.sess, checkpoint.model_checkpoint_path)

            print('Successfully loaded: ' + checkpoint.model_checkpoint_path)

        else:

            print('Training new network...')







    def run(self):#, server):



        if self.remote_memory.length() < self.initial_memory_size:

            print("Learner is Waiting... Replay memory have {} transitions".format(self.remote_memory.length()))



            while not self.queue.empty():

                t_error = self.queue.get()

                for i in range(len(t_error[0])):

                    self.remote_memory.add(t_error[0][i], t_error[1][i])



            if not self.param_queue.full():

                params = self.sess.run((self.q_network_weights, self.target_network_weights))

                while not self.param_queue.full():

                    self.param_queue.put(params)



            time.sleep(4)

            return self.run()



        print("Learner Starts!")

        while self.no_added_count < self.max_queue_no_added:

            start = time.time()



            state_batch = []

            action_batch = []

            reward_batch = []

            next_state_batch = []

            terminal_batch = []

            w_batch = []





            if self.queue.empty():

                self.no_added_count += 1

            else:

                self.no_added_count = 0

                while not self.queue.empty():

                    t_error = self.queue.get()

                    for i in range(len(t_error[0])):

                        self.remote_memory.add(t_error[0][i], t_error[1][i])



            if not self.param_queue.full():

                params = self.sess.run((self.q_network_weights, self.target_network_weights))

                while not self.param_queue.full():

                    self.param_queue.put(params)





            minibatch, idx_batch = self.remote_memory.sample(self.batch_size)



            for data in minibatch:

                state_batch.append(data[0])

                action_batch.append(data[1])

                reward_batch.append(data[2])

                #shape = (BATCH_SIZE, 4, 32, 32)

                next_state_batch.append(data[3])

                terminal_batch.append(data[4])



                self.total_q_max += np.max(self.q_values.eval(feed_dict={self.s: [np.float32(data[0] / 255.0)]},session=self.sess))



            # Convert True to 1, False to 0

            terminal_batch = np.array(terminal_batch) + 0

            # shape = (BATCH_SIZE, num_actions)

            target_q_values_batch = self.target_q_values.eval(feed_dict={self.st: np.float32(np.array(next_state_batch) / 255.0)}, session=self.sess)

            # DDQN

            actions = np.argmax(self.q_values.eval(feed_dict={self.s: np.float32(np.array(next_state_batch) / 255.0)}, session=self.sess), axis=1)

            target_q_values_batch = np.array([target_q_values_batch[i][action] for i, action in enumerate(actions)])

            # shape = (BATCH_SIZE,)

            y_batch = reward_batch + (1 - terminal_batch) * self.gamma_n * target_q_values_batch





            error_batch = self.error_abs.eval(feed_dict={

                self.s: np.float32(np.array(state_batch) / 255.0),

                self.a: action_batch,

                self.y: y_batch

            }, session=self.sess)





            loss, _ = self.sess.run([self.loss, self.grad_update], feed_dict={

                self.s: np.float32(np.array(state_batch) / 255.0),

                self.a: action_batch,

                self.y: y_batch

                #self.w: w_batch

            })





            self.total_loss += loss

            self.total_time += time.time() - start



            # Memory update

            [self.remote_memory.update(idx_batch[i],error_batch[i]) for i in range(len(idx_batch))]



            self.t += 1



            if self.t % self.print_interval == 0:

                text_l = 'AVERAGE LOSS: {0:.5F} / AVG_MAX_Q: {1:2.4F} / LEARN PER SECOND: {2:.1F} / NUM LEARN: {3:5d}'.format(

                    self.total_loss/self.print_interval, self.total_q_max/(self.print_interval*self.batch_size), self.print_interval/self.total_time, self.t)

                print(text_l)

                with open(self.env_name+'_output.txt','a') as f:

                    f.write(text_l+"\n")

                #print("Average Loss: ", self.total_loss/PRINT_LOSS_INTERVAL, " / Learn Per Second: ", PRINT_LOSS_INTERVAL/self.total_time, " / AVG_MAX_Q", self.total_q_max/(PRINT_LOSS_INTERVAL*BATCH_SIZE))

                self.total_loss = 0

                self.total_time = 0

                self.total_q_max = 0



            # Remove excess memory

            # if self.t % self.memory_remove_interval == 0 and self.remote_memory.length() > self.replay_memory_size:

            #     self.remote_memory.remove()



            # Update target network

            if self.t % self.target_update_interval == 0:

                self.sess.run(self.update_target_network)



            # Save network

            if self.t % self.save_interval == 0:

                save_path = self.saver.save(self.sess, self.save_network_path + '/' + self.env_name, global_step=(self.t))

                print('Successfully saved: ' + save_path)





        print("The Learning is Over.")

        time.sleep(0.5)


# learner EOF


#!/usr/bin/env python

# -*- coding: utf-8 -*-
class load:
    def __init__(self,version):
        #全体に対して正規化してる(1024じゃなくて、取得した値の最大値)

        if version == 4:
            npx1 = np.loadtxt('v4\\1.csv',delimiter=",")
            npx2 = np.loadtxt('v4\\2.csv',delimiter=",")
            npx3 = np.loadtxt('v4\\3.csv',delimiter=",")
            npx4 = np.loadtxt('v4\\4.csv',delimiter=",")
            npx_test = np.loadtxt('v4\\5.csv',delimiter=",")
        elif version == 3:
            npx1 = np.loadtxt('v3\\1.csv',delimiter=",")
            npx2 = np.loadtxt('v3\\2.csv',delimiter=",")
            npx3 = np.loadtxt('v3\\3.csv',delimiter=",")
            npx4 = np.loadtxt('v3\\4.csv',delimiter=",")
            npx_test = np.loadtxt('v3\\5.csv',delimiter=",")

        npx = []
        npx.extend(npx1)
        npx.extend(npx2)
        npx.extend(npx3)
        npx.extend(npx4)
        self.maze_list = np.reshape(npx,[-1,self.width,self.height,self.channel])

        testl1 = self.maze_list[0]
        testl2 = self.maze_list[1]

        self.test_list = np.reshape(npx_test,[-1,self.width,self.height,self.channel])

    def getData(isTest=False):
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



#

#   This is cited from

#       https://github.com/jaromiru/AI-blog/blob/master/SumTree.py

#



import numpy as np



class SumTree:

    write = 0



    def __init__(self, capacity):

        self.capacity = capacity

        self.tree = np.zeros( 2*capacity - 1 )

        self.data = np.zeros( capacity, dtype=object )



    def _propagate(self, idx, change):

        parent = (idx - 1) // 2



        self.tree[parent] += change



        if parent != 0:

            self._propagate(parent, change)





    def _retrieve(self, idx, s):

        left = 2 * idx + 1

        right = left + 1



        if left >= len(self.tree):

            return idx



        if s <= self.tree[left]:

            return self._retrieve(left, s)

        else:

            return self._retrieve(right, s-self.tree[left])



    def total(self):

        return self.tree[0]



    def add(self, p, data):

        idx = self.write + self.capacity - 1



        self.data[self.write] = data

        self.update(idx, p)



        self.write += 1

        if self.write >= self.capacity:

            self.write = 0



    def update(self, idx, p):

        change = p - self.tree[idx]



        self.tree[idx] = p

        self._propagate(idx, change)





    def get(self, s):

        idx = self._retrieve(0, s)

        dataIdx = idx - self.capacity + 1



        return (idx, self.tree[idx], self.data[dataIdx])

# sumtree EOF



#!/usr/bin/env python

# -*- coding: utf-8 -*-



from envi import bias

import random

import numpy as np

import tensorflow as tf

from collections import deque

from skimage.color import rgb2gray

from skimage.transform import resize

from keras.models import Model

from keras.layers import Conv2D, Flatten, Dense, Input, Lambda, concatenate

from keras import backend as K

import time



class Agent:

    def __init__(self,

                 args,

                 sess,

                 #action_interval=4,
                 action_interval = 0,

                 no_op_steps=30,                # Maximum number of "do nothing" actions to be performed by the agent at the start of an episode

                 test_epsilon=0.05):



        self.env_name = args.env_name

        self.load = args.load

        self.save_network_path = args.network_path

        self.num_episodes = args.num_episodes

        self.num_actors = args.num_actors

        self.frame_width = args.frame_width

        self.frame_height = args.frame_height

        self.state_length = args.state_length

        self.n_step = args.n_step

        self.gamma = args.gamma

        self.gamma_n = self.gamma**self.n_step



        self.test_epsilon = test_epsilon



        self.action_interval = action_interval

        self.no_op_steps = no_op_steps



        self.num = 0

        # 環境の作成
        self.env = envi.make(args.env_name)

        self.num_actions = 5 #self.env.action_space.n

        self.t = 0

        self.repeated_action = 0



        with tf.variable_scope("learner_parameters", reuse=True):

            self.s, self.q_values, q_network = self.build_network()



        self.q_network_weights = self.bubble_sort_parameters(q_network.trainable_weights)



        self.sess = sess



        self.sess.run(tf.global_variables_initializer())



        with tf.device("/cpu:0"):

            self.saver = tf.train.Saver(self.q_network_weights)



        # Load network

        if self.load:

            self.load_network()



    def load_network(self):

        checkpoint = tf.train.get_checkpoint_state(self.save_network_path)

        if checkpoint and checkpoint.model_checkpoint_path:

            self.saver.restore(self.sess, checkpoint.model_checkpoint_path)

            print('Successfully loaded: ' + checkpoint.model_checkpoint_path)

        else:

            print('Training new network...')



    def bubble_sort_parameters(self, arr):

        change = True

        while change:

            change = False

            for i in range(len(arr) - 1):

                if arr[i].name > arr[i + 1].name:

                    arr[i], arr[i + 1] = arr[i + 1], arr[i]

                    change = True

        return arr


    def build_network(self):
        l_input = Input(shape=(14,7))
        fltn = Dense(512, activation='relu', name="in"+str(self.num))(l_input)

        v = Dense(512, activation='relu', name="dense_v1"+str(self.num))(fltn)

        v = Dense(1, name="dense_v2"+str(self.num))(v)

        adv = Dense(512, activation='relu', name="dense_adv1"+str(self.num))(fltn)

        adv = Dense(self.num_actions, name="dense_adv2"+str(self.num))(adv)

        #l_input = Input(shape=(4,84,84))

        #conv2d = Conv2D(32,8,strides=(4,4),activation='relu', data_format="channels_first")(l_input)

        #conv2d = Conv2D(64,4,strides=(2,2),activation='relu', data_format="channels_first")(conv2d)

        #conv2d = Conv2D(64,3,strides=(1,1),activation='relu', data_format="channels_first")(conv2d)

        #fltn = Flatten()(conv2d)

        #v = Dense(512, activation='relu', name="dense_v1")(fltn)

        #v = Dense(1, name="dense_v2")(v)

        #adv = Dense(512, activation='relu', name="dense_adv1")(fltn)

        #adv = Dense(self.num_actions, name="dense_adv2")(adv)

        y = concatenate([v,adv])

        l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions,))(y)

        model = Model(input=l_input,output=l_output)



        s = tf.placeholder(tf.float32, [None, self.state_length, self.frame_width, self.frame_height])

        q_values = model(s)



        return s, q_values, model



    def get_initial_state(self, observation, last_observation):

        processed_observation = np.maximum(observation, last_observation)

        processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        state = [processed_observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)





    def preprocess(self, observation, last_observation):

        processed_observation = np.maximum(observation, last_observation)

        processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        return np.reshape(processed_observation, (1, self.frame_width, self.frame_height))





    def get_action_at_test(self, state):

        action = self.repeated_action



        if self.t % self.action_interval == 0:

            if random.random() <= self.test_epsilon:

                action = random.randrange(self.num_actions)

            else:

                action = np.argmax(self.q_values.eval(feed_dict={self.s: [np.float32(state / 255.0)]}))

            self.repeated_action = action



        self.t += 1



        return action



# test_agt EOF




#!/usr/bin/env python

# -*- coding: utf-8 -*-



import os

import multiprocessing as mp

import tensorflow as tf

import numpy as np

import argparse

import time

from envi import bias

import random

from loadData import load


from act import Actor

from learner import Learner





def actor_work(args, queues, num):

    # with tf.device('/cpu:0'):

    sess = tf.InteractiveSession()

    actor = Actor(args, queues, num, sess, param_copy_interval=2000, send_size=200)

    actor.run()



def leaner_work(args, queues):

    # with tf.device('/gpu:0'):

    sess = tf.InteractiveSession()

    leaner = Learner(args, queues, sess, batch_size=126)

    leaner.run()





# Train Mode

if __name__ == '__main__':

    data = loadData.load()

    parser = argparse.ArgumentParser()

    parser.add_argument('--num_actors', type=int, default=4, help='number of Actors')

    parser.add_argument('--env_name', type=str, default='Alien-v0', help='Environment of Atari2600 games')

    parser.add_argument('--train', type=int, default=1, help='train mode or test mode')

    parser.add_argument('--test_gui', type=int, default=0, help='decide whether you use GUI or not in test mode')

    parser.add_argument('--load', type=int, default=0, help='loading saved network')

    parser.add_argument('--network_path', type=str, default=0, help='used in loading and saving (default: \'saved_networks/<env_name>\')')

    parser.add_argument('--replay_memory_size', type=int, default=2000000, help='replay memory size')

    #parser.add_argument('--initial_memory_size', type=int, default=20000, help='Learner waits until replay memory stores this number of transition')
    parser.add_argument('--initial_memory_size', type=int, default=5000, help='Learner waits until replay memory stores this number of transition')
    #parser.add_argument('--num_episodes', type=int, default=10000, help='number of episodes each agent plays')
    parser.add_argument('--num_episodes', type=int, default=500, help='number of episodes each agent plays')

    #parser.add_argument('--frame_width', type=int, default=84, help='width of input frames')
    parser.add_argument('--frame_width', type=int, default=14, help='width of input frames')

    #parser.add_argument('--frame_height', type=int, default=84, help='height of input frames')
    parser.add_argument('--frame_height', type=int, default=7, help='height of input frames')

    #parser.add_argument('--state_length', type=int, default=4, help='number of input frames')
    parser.add_argument('--state_length', type=int, default=1, help='number of input frames')

    #parser.add_argument('--n_step', type=int, default=3, help='n step bootstrap target')
    parser.add_argument('--n_step', type=int, default=1, help='n step bootstrap target')

    parser.add_argument('--gamma', type=float, default=0.99, help='discount factor')



    args = parser.parse_args()



    if args.network_path == 0:

        args.network_path = 'saved_networks/' + args.env_name

    if not args.load:

        assert not os.path.exists('saved_networks/'+args.env_name), 'Saved network already exists.'

    if not os.path.exists(args.network_path):

        os.makedirs(args.network_path)

    
    if args.train:

        assert not os.path.exists(args.env_name+'_output.txt'), 'Output file already exists. Change file name.'



    if args.train:

        transition_queue = mp.Queue(100)



        param_queue = mp.Queue(args.num_actors)

        ps = [mp.Process(target=leaner_work, args=(args, (transition_queue, param_queue)))]



        for i in range(args.num_actors):

            ps.append(mp.Process(target=actor_work, args=(args, (transition_queue, param_queue), i)))



        for p in ps:

            p.start()

            time.sleep(0.5)



        for p in ps:

            p.join()



    # Test Mode

    else:

        from test_agt import Agent
        # データのロード

        # 環境の作成 & resetも行われる
        env = envi.make(args.env_name)

        # 指定のディレクトリにビデオを保存する環境のラップクラス
        # force=True：以前のモニタファイルを自動的にクリア
        # env = envi.wrappers.Monitor(env, args.network_path, force=True)

        sess = tf.InteractiveSession()

        agent = Agent(args, sess)

        t = 0

        total_reward = 0

        for episode in range(10):

            terminal = False

            # 実装する 
            observation = env.reset()

            for _ in range(random.randint(1, agent.no_op_steps)):

                last_observation = observation

                observation, _, _, _ = env.step(0)  # Do nothing

            state = agent.get_initial_state(observation, last_observation)

            while not terminal:

                last_observation = observation

                action = agent.get_action_at_test(state)

                observation, reward, terminal, _ = env.step(action)

                # 必須ではないので一旦削除
                #if args.test_gui:                    
                    # env.render()

                processed_observation = agent.preprocess(observation, last_observation)

                state =np.append(state[1:, :, :], processed_observation, axis=0)

                total_reward += reward

                t += 1



            text = 'EPISODE: {0:6d} / STEPS: {1:5d} / EPSILON: {2:.5f} / TOTAL_REWARD: {3:3.0f}'.format(

                episode + 1, t, agent.test_epsilon, total_reward)

            print(text)

            total_reward = 0

            t = 0

# main EOF
