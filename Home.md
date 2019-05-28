#!/usr/bin/env python
# -*- coding: utf-8 -*-

#env start
V2sGLq9Y
from PIL import Image
import os
import sys
import random
import numpy as np
import jisc.public@matplotlib.pyplot as plt

class bias(object):
    def make(self, tData, vData, env_name=""):
        self.env_name = env_name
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
        self.action_space = 5

        self.currentState = []
        self.threshold = 0.95
        self.currentMax = 0
        self.currentTarget = []
        self.oldState = []
        self.is_overRange = False
        
        self.reward_out_range = -1
        self.reward_continue = 0
        self.reward_complete = 1
        self.history = []

        self.field_all = np.array(tData) #np.reshape(npx,[-1,self.width,self.height,self.channel])
        testl1 = self.field_all[0]
        testl2 = self.field_all[1]

        self.test_fields = np.array(vData) #np.reshape(npx_test,[-1,self.width,self.height,self.channel])

        self.reset()

        return self

    def reset(self,isTest=False):
        self.is_overRange = False
        self.done = False
        self.history = []

        if isTest == True:
            self.field = np.array(self.test_fields[random.randint(0,len(self.test_fields) - 1)])
        else:
            index = random.randint(0,len(self.field_all) - 1)
            #print('selectedIndex:' + str(index))
            self.field = np.array(self.field_all[index])

        x = random.randint(0,self.width - 1)
        y = random.randint(0,self.height - 1)
        # ch0~4
        self.currentTarget = []
        self.currentState = []
        self.currentState.append(x)
        self.currentState.append(y)
        
        for i in self.field[x,y]:
            self.currentState.append(i)

        #前回との差分を追加(centerも入れる。)
        for j in range(self.additionalChannel):
            self.currentState.append(0)
        self.oldState = np.array(self.currentState)

        #thresholdの設定
        self.display()

        return self.currentState


    def display(self, point=None):
        #全行表示する場合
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

        self.threshold = self.currentMax * 0.95

        #set targetList
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                a = self.field[x,y,self.channel - 1]
                if self.field[x,y,self.channel - 1] > self.threshold:
                    x_list.append([x,y])
            self.currentTarget.extend(x_list)



    def render(self,episode, step, filePath = '', number = 0):
        np.set_printoptions(threshold=np.inf,suppress=True)
        fit1 =  np.zeros((15,8))
        fi2 = np.array([['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#'],
                       ['#','#','#','#','#','#','#','#']])

        lista = []
        for lista in self.currentTarget:
            fi2[int(lista[0]),int(lista[1])] = 'o'

        listb = []
        for listb in self.history:
            fi2[int(listb[0]),int(listb[1])] = listb[2]

        fi2[int(self.currentState[0]),int(self.currentState[1])] = 'x'

        with open(filePath,'a') as f:
            f.write('actNumber:' + str(number) + ',episode:' + str(episode) + ',step:' + str(step) +  '\n')
            f.write(str(fi2) + '\n')
            #f.write('\n')

        #print('------------------------')
        #print(fi2)
        #print('------------------------')

        np.set_printoptions(threshold=1000,suppress=True)



    def get_reward(self):
        reward = self.reward_continue
        is_completed = False

        #xとyを足すから+2
        if self.currentState[self.index_teacher + 2] > self.threshold:
            reward = self.reward_complete
            is_completed = True

        return reward, is_completed



    def step(self, act):
        tmpState = np.array(self.currentState)
        dummy = 0

        if self.is_overRange == True:
            # print('out of range old')
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, dummy
        
        # range 判定必須
        if act == 0:
            tmp = [tmpState[0],tmpState[1],"↓"]
            self.history.append(tmp)
            tmpState[0] += 1

        elif act == 1:
            tmp = [tmpState[0],tmpState[1],"↑"]
            self.history.append(tmp)
            tmpState[0] -= 1
        elif act == 2:
            tmp = [tmpState[0],tmpState[1],"→"]
            self.history.append(tmp)
            tmpState[1] += 1
        elif act == 3:
            tmp = [tmpState[0],tmpState[1],"←"]
            self.history.append(tmp)
            tmpState[1] -= 1
        elif act == 4:
            tmpState[0] += 0
            tmpState[1] += 0

        # update後の値 0 < x < width , 0 < y < height
        if tmpState[0] <= (self.width-1) and tmpState[0] >= 0 and tmpState[1] <= (self.height-1) and tmpState[1] >= 0:
            self.is_overRange = False
        else:
            # print('out of range')
            self.is_overRange = True
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, dummy

        #ここで内部ステータスを更新する
        nextState = np.zeros(14)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]
        nextState[2:8] = self.field[int(tmpState[0]),int(tmpState[1])][0:6]

        # 差分
        nextState[8] = nextState[2] - tmpState[2]
        nextState[9] = nextState[3] - tmpState[3]
        nextState[10] = nextState[4] - tmpState[4]
        nextState[11] = nextState[5] - tmpState[5]
        nextState[12] = nextState[6] - tmpState[6]
        nextState[13] = nextState[7] - tmpState[7]

        self.oldState = np.array(self.currentState)
        self.currentState = np.array(nextState)

        self.reward, self.done = self.get_reward()

        #例えば (0~12まで) self.currentState[:13], self.reward, self.done
        return self.currentState, self.reward, self.done, dummy

    def step_old(self, act):
        tmpState = np.array(self.currentState)
        dummy = 0

        if self.is_overRange == True:
            print('out of range old')
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, dummy
        
        # range 判定必須
        if act[0] == 1:
            tmp = [tmpState[0],tmpState[1],"↓"]
            self.history.append(tmp)
            tmpState[0] += 1

        elif act[1] == 1:
            tmp = [tmpState[0],tmpState[1],"↑"]
            self.history.append(tmp)
            tmpState[0] -= 1
        elif act[2] == 1:
            tmp = [tmpState[0],tmpState[1],"→"]
            self.history.append(tmp)
            tmpState[1] += 1
        elif act[3] == 1:
            tmp = [tmpState[0],tmpState[1],"←"]
            self.history.append(tmp)
            tmpState[1] -= 1
        elif act[4] == 1:
            tmpState[0] += 0
            tmpState[1] += 0

        # update後の値 0 < x < width , 0 < y < height
        if tmpState[0] <= (self.width-1) and tmpState[0] >= 0 and tmpState[1] <= (self.height-1) and tmpState[1] >= 0:
            self.is_overRange = False
        else:
            print('out of range')
            self.is_overRange = True
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, dummy

        #ここで内部ステータスを更新する
        nextState = np.zeros(14)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]
        nextState[2:8] = self.field[int(tmpState[0]),int(tmpState[1])][0:6]

        # 差分
        nextState[8] = nextState[2] - tmpState[2]
        nextState[9] = nextState[3] - tmpState[3]
        nextState[10] = nextState[4] - tmpState[4]
        nextState[11] = nextState[5] - tmpState[5]
        nextState[12] = nextState[6] - tmpState[6]
        nextState[13] = nextState[7] - tmpState[7]

        self.oldState = np.array(self.currentState)
        self.currentState = np.array(nextState)

        self.reward, self.done = self.get_reward()

        # stateにはTも含まれているため必要な部分だけを返す
        #self.render()
        

        #例えば (0~12まで) self.currentState[:13], self.reward, self.done
        return self.currentState, self.reward, self.done, dummy

#env EOF

-------------------------------

#!/usr/bin/env python
# -*- coding: utf-8 -*-

#act start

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

                 tData,

                 vData,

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

        self.state_size = 12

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
        dummy = bias()
        self.env = dummy.make(tData, vData, args.env_name)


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
        #つまり、input shapeの順番はchannel last(None, データサイズ, 変数の種類数)が正しいのではないかと思います。
        #l_input = Input(shape=(4,84,84))
        #l_input = Input(shape=(14,))
        l_input = Input(shape=(12)) 
        fltn = Dense(128, activation='relu', name="in_"+str(self.num))(l_input)

        v = Dense(128, activation='relu', name="dense_v1_"+str(self.num))(fltn)

        v = Dense(1, name="dense_v2_"+str(self.num))(v)

        adv = Dense(128, activation='relu', name="dense_adv1_"+str(self.num))(fltn)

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
        #this
        l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions,))(y)
        # disable comma
        #l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions))(y)
        model = Model(input=l_input,output=l_output)


        #???
        s = tf.placeholder(tf.float32, [None, self.state_size])
        #s = tf.placeholder(tf.float32, [None, self.state_length, self.frame_width, self.frame_height])

        q_values = model(s)



        return s, q_values, model



    def old_get_initial_state(self, observation, last_observation):

        processed_observation = np.maximum(observation, last_observation)

        processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        state = [processed_observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)





    def old_preprocess(self, observation, last_observation):

        processed_observation = np.maximum(observation, last_observation)

        processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        return np.reshape(processed_observation, (1, self.frame_width, self.frame_height))







    def old_get_action_and_q(self, state):

        action = self.repeated_action

        q = self.q_values.eval(feed_dict={self.s: [np.float32(state / 255.0)]}, session=self.sess)

        if self.t % self.action_interval == 0:

            if self.epsilon >= random.random():

                action = random.randrange(self.num_actions)

            else:

                action = np.argmax(q[0])

            self.repeated_action = action



        return action, q[0]



    def preprocess(self, observation, last_observation):
        #error => comment out
        processed_observation = np.maximum(observation, last_observation)

        #processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        #not reshape
        return processed_observation[2:]
        #return np.reshape(processed_observation, (1, self.frame_width, self.frame_height))




    def get_action_and_q(self, state):

        action = self.repeated_action

        q = self.q_values.eval(feed_dict={self.s: [np.float32(state)]}, session=self.sess)

        if self.t % self.action_interval == 0:

            if self.epsilon >= random.random():

                action = random.randrange(self.num_actions)

            else:

                action = np.argmax(q[0])

            self.repeated_action = action

        return action, q[0]


    def get_initial_state(self, observation, last_observation):
        #error => comment out
        processed_observation = np.maximum(observation, last_observation)

        #processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        state = processed_observation[2:] #[processed_observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)


    def get_action_at_test(self, state):

        action = self.repeated_action



        if self.t % self.action_interval == 0:

            if random.random() <= 0.05:

                action = random.randrange(self.num_actions)

            else:
                action = np.argmax(self.q_values.eval(feed_dict={self.s: [np.float32(state)]}))
                #action = np.argmax(self.q_values.eval(feed_dict={self.s: [np.float32(state / 255.0)]}))

            self.repeated_action = action



        self.t += 1



        return action



    def get_sample(self, n):

        s, a, _, _, _, q = self.buffer[0]

        _, _, _, s_, done, q_ = self.buffer[n-1]

        return s, a, self.R, s_, done, q, q_





    def run(self):# , server):
        eps_per_render = round(self.num_episodes/5,0)

        for i in range(self.num_episodes):

            terminal = False

            observation = self.env.reset()

            for _ in range(random.randint(1, self.no_op_steps)):

                last_observation = observation

                rand_act = random.randint(0,4)
                #sel_act_vec = np.zeros(5)
                #sel_act_vec[rand_act] = 1
                observation, _, _, _ = self.env.step(rand_act)    #ランダムに変更
                #observation, _, _, _ = self.env.step(0)  # Do nothing


            state = self.get_initial_state(observation, last_observation)

            start = time.time()

            steps = 0
            while not terminal:

                last_observation = observation

                action, q = self.get_action_and_q(state)

                #デバッグ用(マルチスレッド上では動かないかもしれない)
                if i % eps_per_render == 0:
                    self.env.render(i,steps,self.num)

                observation, reward_ori, terminal, _ = self.env.step(action)
                steps += 1
                reward = np.sign(reward_ori)
                
                # 必須ではないため一旦削除
                # self.env.render(mode='rgb_array')

                processed_observation = self.preprocess(observation, last_observation)

                next_state = np.append(state, processed_observation, axis=0)
                #next_state = np.append(state[1:, :, :], processed_observation, axis=0)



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
                    target_q_values_batch = self.target_q_values.eval(feed_dict={self.st: np.float32(np.array(next_state_batch))}, session=self.sess)
                    #target_q_values_batch = self.target_q_values.eval(feed_dict={self.st: np.float32(np.array(next_state_batch) / 255.0)}, session=self.sess)

                    # DDQN

                    actions = np.argmax(qn_batch, axis=1)

                    target_q_values_batch = np.array([target_q_values_batch[i][action] for i, action in enumerate(actions)])

                    # shape = (BATCH_SIZE,)

                    y_batch = reward_batch + (1 - terminal_batch) * self.gamma_n * target_q_values_batch



                    error_batch = self.error.eval(feed_dict={
                        self.s: np.float32(np.array(state_batch)),
                        #self.s: np.float32(np.array(state_batch) / 255.0),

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
                self.total_q_max += np.max(self.q_values.eval(feed_dict={self.s: [np.float32(state)]}, session=self.sess))
                #self.total_q_max += np.max(self.q_values.eval(feed_dict={self.s: [np.float32(state / 255.0)]}, session=self.sess))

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


--------------------


#!/usr/bin/env python
# -*- coding: utf-8 -*-

#learner start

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

                 tData,

                 vData,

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

        self.state_size = 12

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
        tmp = bias()
        self.num_actions = tmp.make(tData, vData, args.env_name).action_space
        #self.num_actions = 5 #envi.make(args.env_name).action_space.n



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

        self.tData = tData
        self.vData = vData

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
        #l_input = Input(shape=(14,))
        l_input = Input(shape=(12)) 
        fltn = Dense(128, activation='relu', name="in"+str(self.num))(l_input)

        v = Dense(128, activation='relu', name="dense_v1"+str(self.num))(fltn)

        v = Dense(1, name="dense_v2"+str(self.num))(v)

        adv = Dense(128, activation='relu', name="dense_adv1"+str(self.num))(fltn)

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

        #change dim (: dim-1, + 
        l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions,))(y)

        model = Model(input=l_input,output=l_output)


        s = tf.placeholder(tf.float32, [None, self.state_size])
        #s = tf.placeholder(tf.float32, [None, self.state_length, self.frame_width, self.frame_height])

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


                self.total_q_max += np.max(self.q_values.eval(feed_dict={self.s: [np.float32(data[0])]},session=self.sess))
                #self.total_q_max += np.max(self.q_values.eval(feed_dict={self.s: [np.float32(data[0] / 255.0)]},session=self.sess))



            # Convert True to 1, False to 0

            terminal_batch = np.array(terminal_batch) + 0

            # shape = (BATCH_SIZE, num_actions)
            target_q_values_batch = self.target_q_values.eval(feed_dict={self.st: np.float32(np.array(next_state_batch))}, session=self.sess)
            #target_q_values_batch = self.target_q_values.eval(feed_dict={self.st: np.float32(np.array(next_state_batch) / 255.0)}, session=self.sess)

            # DDQN
            actions = np.argmax(self.q_values.eval(feed_dict={self.s: np.float32(np.array(next_state_batch))}, session=self.sess), axis=1)
            #actions = np.argmax(self.q_values.eval(feed_dict={self.s: np.float32(np.array(next_state_batch) / 255.0)}, session=self.sess), axis=1)

            target_q_values_batch = np.array([target_q_values_batch[i][action] for i, action in enumerate(actions)])

            # shape = (BATCH_SIZE,)

            y_batch = reward_batch + (1 - terminal_batch) * self.gamma_n * target_q_values_batch





            error_batch = self.error_abs.eval(feed_dict={
                self.s: np.float32(np.array(state_batch)),
                #self.s: np.float32(np.array(state_batch) / 255.0),

                self.a: action_batch,

                self.y: y_batch

            }, session=self.sess)





            loss, _ = self.sess.run([self.loss, self.grad_update], feed_dict={
                self.s: np.float32(np.array(state_batch)),
                #self.s: np.float32(np.array(state_batch) / 255.0),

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

----------------------------


#!/usr/bin/env python
# -*- coding: utf-8 -*-

#load data start

import numpy as np
import os

class load:
    def __init__(self,version):
        #全体に対して正規化してる(1024じゃなくて、取得した値の最大値)
        self.width = 15
        self.height = 8
        self.channel = 6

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
        elif version == 2:
            npx1 = np.loadtxt('v4\\1.csv',delimiter=",")
            npx2 = np.loadtxt('v4\\2.csv',delimiter=",")
            npx3 = np.loadtxt('v4\\1.csv',delimiter=",")
            npx4 = np.loadtxt('v4\\2.csv',delimiter=",")
            npx_test = np.loadtxt('v4\\t.csv',delimiter=",")


        npx = []
        npx.extend(npx1)
        npx.extend(npx2)
        npx.extend(npx3)
        npx.extend(npx4)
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


---------------------------------



#!/usr/bin/env python
# -*- coding: utf-8 -*-

#main start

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





def actor_work(args, queues, num, tData, vData):

    # with tf.device('/cpu:0'):

    sess = tf.InteractiveSession()

    actor = Actor(args, queues, num, sess, tData, vData, param_copy_interval=2000, send_size=200)

    actor.run()



def leaner_work(args, queues, tData, vData):

    # with tf.device('/gpu:0'):

    sess = tf.InteractiveSession()

    leaner = Learner(args, queues, sess, tData, vData, batch_size=126)

    leaner.run()



# Train Mode

if __name__ == '__main__':

    ld = load()
    tData, vData = ld.getAllData()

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

    #引数として与えたい
    #parser.add_argument('--data', type=float, default=allData, help='loadData')

    args = parser.parse_args()



    if args.network_path == 0:
        args.network_path = 'saved_networks/' + args.env_name

    if not args.load:
        #assert not os.path.exists('saved_networks/'+args.env_name), 'Saved network already exists.'
        tmp = 0
        while(True):
            if os.path.exists('saved_networks' + str(tmp) + '/'+args.env_name):
                args.network_path = 'saved_networks' + str(tmp) + '/' + args.env_name
            else:
                args.network_path = 'saved_networks' + str(tmp) + '/' + args.env_name
                break
            tmp = tmp + 1


    if not os.path.exists(args.network_path):
        os.makedirs(args.network_path)

    
    if args.train:
        assert not os.path.exists(args.env_name+'_output.txt'), 'Output file already exists. Change file name.'



    if args.train:

        transition_queue = mp.Queue(100)



        param_queue = mp.Queue(args.num_actors)

        ps = [mp.Process(target=leaner_work, args=(args, (transition_queue, param_queue), tData, vData))]



        for i in range(args.num_actors):

            ps.append(mp.Process(target=actor_work, args=(args, (transition_queue, param_queue), i, tData,vData)))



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
        # 環境の作成
        bi = bias()
        env = bi.make(tData, vData, args.env_name)

        # 指定のディレクトリにビデオを保存する環境のラップクラス
        # force=True：以前のモニタファイルを自動的にクリア
        # env = envi.wrappers.Monitor(env, args.network_path, force=True)

        sess = tf.InteractiveSession()

        agent = Agent(args, sess, tData, vData)

        t = 0

        total_reward = 0

        for episode in range(10):

            terminal = False
            # 実装する 
            observation = env.reset()

            for _ in range(random.randint(1, agent.no_op_steps)):

                last_observation = observation

                rand_act = random.randint(0,4)
                #sel_act_vec = np.zeros(5)
                #sel_act_vec[rand_act] = 1
                observation, _, _, _ = env.step(rand_act)    #ランダムに変更
                #observation, _, _, _ = env.step(0)  # Do nothing → 時間で変化するわけではないため不要

            state = agent.get_initial_state(observation, last_observation)

            with open(args.network_path + '_evaluation.txt','a') as f:
                f.write('---------start---------' + '\n')
                f.write('episode:' + str(episode) + ',initialState:' + str(state) + '\n')

            while not terminal:

                last_observation = observation

                action = agent.get_action_at_test(state)

                observation, reward, terminal, _ = env.step(action)

                with open(args.network_path + '\_evaluation.txt','a') as f:
                    f.write('episode:' + str(episode) + ',steps:' + str(t) + ',selected_action:' + str(action) + ',reward:' + str(reward) + ',state' + str(state) + '\n')


                env.render(episode,t,args.network_path + '\_evaluation.txt',0)

                processed_observation = agent.preprocess(observation, last_observation)

                state = np.append(state, processed_observation, axis=0)
                #state =np.append(state[1:, :, :], processed_observation, axis=0)

                total_reward += reward

                t += 1


            with open(args.network_path + '\_evaluation.txt','a') as f:
                f.write('episode:' + str(episode) + ',steps:' + str(t) + ',total_reward:' + str(total_reward) + '\n')
                f.write('---------finish---------' + '\n')

            with open(args.network_path + '\_evaluationSummary.txt','a') as f:
                f.write('episode:' + str(episode) + ',steps:' + str(t) + ',total_reward:' + str(total_reward) + '\n')
            
            text = 'EPISODE: {0:6d} / STEPS: {1:5d} / EPSILON: {2:.5f} / TOTAL_REWARD: {3:3.0f}'.format(

                episode + 1, t, agent.test_epsilon, total_reward)

            print(text)

            total_reward = 0

            t = 0

# main EOF

----------------------------

#!/usr/bin/env python
# -*- coding: utf-8 -*-

#sumtree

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

-------------------------

#!/usr/bin/env python
# -*- coding: utf-8 -*-

# agent start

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

                 tData,

                 vData,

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

        self.state_size = 12

        self.test_epsilon = test_epsilon



        self.action_interval = action_interval

        self.no_op_steps = no_op_steps



        self.num = 0

        # 環境の作成
        dummy = bias()
        self.env = dummy.make(tData, vData, args.env_name)

        self.num_actions = 5 #self.env.action_space.n

        self.t = 0

        self.repeated_action = 0

        self.tData = tData
        self.vData = vData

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
        #l_input = Input(shape=(14,))
        l_input = Input(shape=(12)) 
        fltn = Dense(128, activation='relu', name="in"+str(self.num))(l_input)

        v = Dense(128, activation='relu', name="dense_v1"+str(self.num))(fltn)

        v = Dense(1, name="dense_v2"+str(self.num))(v)

        adv = Dense(128, activation='relu', name="dense_adv1"+str(self.num))(fltn)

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


        s = tf.placeholder(tf.float32, [None, self.state_size])
        #s = tf.placeholder(tf.float32, [None, self.state_length, self.frame_width, self.frame_height])

        q_values = model(s)



        return s, q_values, model



    def old_get_initial_state(self, observation, last_observation):

        processed_observation = np.maximum(observation, last_observation)

        processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        state = [processed_observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)





    def old_preprocess(self, observation, last_observation):

        processed_observation = np.maximum(observation, last_observation)

        processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        return np.reshape(processed_observation, (1, self.frame_width, self.frame_height))





    def old_get_action_at_test(self, state):

        action = self.repeated_action



        if self.t % self.action_interval == 0:

            if random.random() <= self.test_epsilon:

                action = random.randrange(self.num_actions)

            else:

                action = np.argmax(self.q_values.eval(feed_dict={self.s: [np.float32(state / 255.0)]}))

            self.repeated_action = action



        self.t += 1



        return action


    
    def preprocess(self, observation, last_observation):
        #error => comment out
        processed_observation = np.maximum(observation, last_observation)

        #processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        #not reshape
        return processed_observation[2:]
        #return np.reshape(processed_observation, (1, self.frame_width, self.frame_height))




    def get_action_and_q(self, state):

        action = self.repeated_action

        q = self.q_values.eval(feed_dict={self.s: [np.float32(state)]}, session=self.sess)

        if self.t % self.action_interval == 0:

            if self.epsilon >= random.random():

                action = random.randrange(self.num_actions)

            else:

                action = np.argmax(q[0])

            self.repeated_action = action

        return action, q[0]


    def get_initial_state(self, observation, last_observation):
        #error => comment out
        processed_observation = np.maximum(observation, last_observation)

        #processed_observation = np.uint8(resize(rgb2gray(processed_observation), (self.frame_width, self.frame_height)) * 255)

        state = processed_observation[2:] #[processed_observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)


    def get_action_at_test(self, state):

        action = self.repeated_action



        if self.t % self.action_interval == 0:

            if random.random() <= 0.05:

                action = random.randrange(self.num_actions)

            else:
                action = np.argmax(self.q_values.eval(feed_dict={self.s: [np.float32(state)]}))
                #action = np.argmax(self.q_values.eval(feed_dict={self.s: [np.float32(state / 255.0)]}))

            self.repeated_action = action



        self.t += 1



        return action

# test_agt EOF

--------------------