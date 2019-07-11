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

                 #no_op_steps=30, # Maximum number of "do nothing" actions to
                 #be performed by the agent at the start of an episode
                 no_op_steps=4,


                 epsilon=0.4,

                 alpha=4,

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

        self.gamma_n = self.gamma ** self.n_step

        self.state_size = args.state_size

        self.param_copy_interval = param_copy_interval

        self.send_size = send_size

        self.action_interval = action_interval

        self.no_op_steps = no_op_steps

        self.epsilon = epsilon

        self.alpha = alpha

        self.reward_clipping = args.reward_clipping

        self.anealing = anealing

        self.no_anealing_steps = no_anealing_steps

        self.anealing_steps = anealing_steps

        self.network_path = args.network_path

        self.step_limit = args.step_limit


        # 環境の作成
        dummy = bias()
        self.env = dummy.make(tData, vData, args.env_name)

        dummy_2 = bias()
        self.test_env = dummy.make(tData, vData, args.env_name + 'test')

        #print('create env')

        self.num = number

        self.num_actions = 5 #self.env.action_space.n

        #stopを選択しているが停止しない

        self.t = 0

        self.repeated_action = 0

        self.total_reward = 0

        self.total_q_max = 0

        self.total_loss = 0

        self.duration = 0

        self.episode = 0


        
        if not self.anealing:

            self.epsilon = self.epsilon ** (1 + (self.num / (self.num_actors - 1)) * self.alpha) if self.num_actors != 1 else self.epsilon

        else:

            self.epsilon = initial_epsilon

            self.epsilon_step = (initial_epsilon - final_epsilon) / anealing_steps







        self.local_memory = deque(maxlen=self.send_size * 2)

        self.buffer = []

        self.R = 0



        # with tf.device("/cpu:0"):
        #print('act test state_size:' + str(self.state_size))

        #print('process actor' + str(self.num) + 'build m net start')
        self.s, self.q_values, q_network = self.build_network()
        #print('process actor' + str(self.num) + 'build m net comp')

        self.q_network_weights = self.bubble_sort_parameters(q_network.trainable_weights)


        #print('process actor' + str(self.num) + 'build t net start')
        self.st, self.target_q_values, target_network = self.build_network()
        #print('process actor' + str(self.num) + 'build t net comp')
        self.target_network_weights = self.bubble_sort_parameters(target_network.trainable_weights)



        self.a, self.y, self.q, self.error = self.td_error_op()

        #print('process actor' + str(self.num) + '1')

        learner_params = self.param_queue.get()

        shapes = self.get_params_shape(learner_params)

        #print('process actor' + str(self.num) + '2')

        self.ph_list = [tf.placeholder(tf.float32, shape=shapes[i]) for i in range(len(shapes))]

        self.target_ph_list = [tf.placeholder(tf.float32, shape=shapes[i]) for i in range(len(shapes))]

        self.obtain_q_parameters = [self.q_network_weights[i].assign(self.ph_list[i]) for i in range(len(self.q_network_weights))]

        self.obtain_target_parameters = [self.target_network_weights[i].assign(self.target_ph_list[i]) for i in range(len(self.target_network_weights))]


        #print('process actor' + str(self.num) + '3')
        self.sess = sess



        self.sess.run(tf.global_variables_initializer())

        #print('process actor' + str(self.num) + '4')

        self.sess.run([self.obtain_q_parameters,self.obtain_target_parameters],
                      feed_dict=self.create_feed_dict(learner_params))

        #print('process actor' + str(self.num) + '5')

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



        # Convert action to one hot vector.  shape=(BATCH_SIZE, num_actions)

        a_one_hot = tf.one_hot(a, self.num_actions, 1.0, 0.0)

        # shape = (BATCH_SIZE,)

        q_value = tf.reduce_sum(tf.multiply(q, a_one_hot), reduction_indices=1)



        # Clip the error, the loss is quadratic when the error is in (-1, 1),
        # and linear outside of that region

        error = tf.abs(y - q_value)



        return a, y, q, error


        #tensorflow.python.framework.errors_impl.InvalidArgumentError:
        #1,4,12
        #ValueError：Dimensions must be equal, but are 4 and 0 for
        #'lambda_1/add' (op: 'Add') with input shapes: [?,4,6,1], [?,0,4,6].
        #12,4,
        #ValueError: Dimensions must be equal, but are 6 and 11 for
        #'learner_parameters/lambda_1/add' (op: 'Add') with input shapes:
        #[?,6,1], [?,11,6].
        #4,12
        #ValueError: Dimensions must be equal, but are 6 and 3 for
        #'lambda_1/add' (op: 'Add') with input shapes: [?,6,1], [?,3,6].

    def build_network(self, sequential=False):
        #つまり、input shapeの順番はchannel last(None, データサイズ, 変数の種類数)が正しいのではないかと思います。
        #l_input = Input(shape=(4,84,84))
        #l_input = Input(shape=(14,))

        if sequential == False:
            l_input = Input(shape=(4,12,)) 
            #print('learner' + 'input shape define comp')

            fltna = Flatten()(l_input)
            fltn = Dense(64, activation='relu', name="in_")(fltna)
            #print('learner' + 'dense in_ comp')

            v = Dense(64, activation='relu', name="dense_v1_")(fltn)
            #print('learner' + 'dense_v1_ comp')

            v = Dense(1, name="dense_v2_")(v)
            #print('learner' + 'dense_v2_ comp')

            adv = Dense(64, activation='relu', name="dense_adv1_")(fltna)
            #print('learner' + 'dense_adv1_ comp')

            adv = Dense(self.num_actions, name="dense_adv2_")(adv)
            #print('learner' + 'dense_adv2_ comp')
            #print('learner' + 'dense_adv2_ comp',flush=True)

            y = concatenate([v,adv])
            print('learner' + 'concatenate comp')

            l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions,))(y)
            #print(l_output)
            #print('process actor' + str(self.num) + 'Lambda comp')
            # disable comma
            #l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:]
            #- tf.stop_gradient(K.mean(a[:,1:],keepdims=True)),
            #output_shape=(self.num_actions))(y)
            model = Model(input=l_input,output=l_output)
            #print('process actor' + str(self.num) + 'model generate comp')

            s = tf.placeholder(tf.float32, [None, 4,12])
            #print('process actor' + str(self.num) + 'define placeholder comp')
            #s = tf.placeholder(tf.float32, [None, self.state_length,
            #self.frame_width, self.frame_height])
            q_values = model(s)
            #print('process actor' + str(self.num) + 'set placeholder comp')

        else:
            #未実装
            tmp = []

        return s, q_values, model



    def preprocess(self, observation, last_observation):
        #関数内だから大丈夫だと思うが、念のため
        processed_observation = np.array(observation[2:])

        return np.reshape(processed_observation, (1,self.state_size))        #return np.reshape(processed_observation, (1, self.frame_width,
                                                                             #self.frame_height))


    def get_action_and_q(self, state):

        action = self.repeated_action

        q = self.q_values.eval(feed_dict={self.s: [np.float32(state)]}, session=self.sess)
        #action_interval = 1なのですべてtrue
        if self.t % self.action_interval == 0:

            if self.epsilon >= random.random():

                action = random.randrange(self.num_actions)

            else:

                action = np.argmax(q[0])

            self.repeated_action = action

        return action, q[0]

    def get_squeeze_action_and_q(self, state):

        action = self.repeated_action

        q = self.q_values.eval(feed_dict={self.s: [np.float32(state)]}, session=self.sess)
        action = 4

        self.repeated_action = action

        return action, q[0]

    def get_initial_state(self, observation, last_observation):
        #関数内だから大丈夫だと思うが、念のため
        #2次元の場合の[2:]は意味合いが違う。
        processed_observation = np.array(observation[2:])

        #次元数を合わせるため同じものを4回並べる
        state = [processed_observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)


    def get_action_at_test(self, state):

        action = self.repeated_action

        if self.t % self.action_interval == 0:

            if random.random() <= 0.05:

                action = random.randrange(self.num_actions)

            else:
                action = np.argmax(self.q_values.eval(feed_dict={self.s: [np.float32(state)]}))

            self.repeated_action = action

        self.t += 1

        return action



    def get_sample(self, n):

        s, a, _, _, _, q = self.buffer[0]

        _, _, _, s_, done, q_ = self.buffer[n - 1]

        return s, a, self.R, s_, done, q, q_


    #ここでは、Main(つまりagent)に相当する部分を実装する
    #適切なログを出力できること（ログ開き中に別のログをオープンできるかどうかを確認する必要がある）
    #MainのTestでこれをやっていたらバグ。for _ in range(random.randint(1, agent.no_op_steps)):
    def getAllQvaluesforDebug(self, episode, best_only=False):
        
        observation = self.test_env.reset(True)

        STEP_LIMIT = 50
        currentStep = 0
        terminal = False

        for _ in range(self.no_op_steps):       
            last_observation = observation
            # Do nothing
            observation, _, _, _ = self.test_env.step(4) 
            #あるいは、ランダム動作
            #observation, _, _, _ = self.env.step(random.randint(0,5))

        state = self.get_initial_state(observation, last_observation)

        with open(self.network_path + 'act=' + str(self.num) + '_Eval.txt','a') as fs:
            fs.write('=============================start====================================== \n')
            fs.write('episode=,' + str(episode) + ',debug start\n')

        while(currentStep < STEP_LIMIT):
            
            while not terminal:
                last_observation = observation

                best_action = []
                best_action = self.get_best_action(state)

                observation, reward_ori, terminal, _ = self.test_env.step(best_action)

                self.test_env.render(episode,currentStep,self.network_path + 'act=' + str(self.num) + '_Eval.txt',0)

                with open(self.network_path + 'act=' + str(self.num) + '_Eval.txt','a') as fs:
                     fs.write('episode:,' + str(episode) + ',steps:,' + str(currentStep) + ',selected_action:,' + str(best_action) + ',reward_ori:,' + str(reward_ori) + '\n')

                #render()したい
                with open(self.network_path + 'act=' + str(self.num) + '_Eval.txt','a') as fs:
                    if terminal:
                        if reward_ori > 0:
                            fs.write('episode=,' + str(episode) + ',success,reward=,' + str(reward_ori) + '\n')
                            fs.write('==============================complete===================================== \n')
                            return 1,0

                        else:
                            fs.write('episode=,' + str(episode) + ',failed(stop or OutOfRange),reward=,' + str(reward_ori) + '\n')
                            fs.write('==============================complete===================================== \n')
                            return 0,1

                processed_observation = self.preprocess(observation, last_observation)

                next_state = np.append(state[1:, :], processed_observation, axis=0)

                state = next_state
    
            currentStep += 1

        with open(self.network_path + 'act=' + str(self.num) + '_Eval.txt','a') as fs:
            fs.write('episode=,' + str(episode) + ',failed(not Goal),reward=,' + str(reward_ori) + '\n')
            fs.write('==============================complete===================================== \n')

        return 0,1


    def get_best_action(self, state):

        best_actions = self.q_values.eval(feed_dict={self.s: [np.float32(state)]})

        best_action = np.argmax(best_actions)

        return best_action



    def evaluation(self,episode):
        i = 0
        EVAL_NUM = 100
        s_num = 0
        f_num = 0

        for i in range(EVAL_NUM):
            s,f = self.getAllQvaluesforDebug(i,True)
            s_num += s
            f_num += f

        with open(self.network_path + 'act=' + str(self.num) + '_Eval(summary).txt','a') as fs:
            fs.write('episode=,' + str(episode) + ',complete/failed=,' + str(s_num) + ',/,' + str(f_num) + ',percent=,' + str(s_num/EVAL_NUM) + '\n')


    def run(self):# , server):
        eps_per_render = round(self.num_episodes / 2000,0)
        
        print('process actor' + str(self.num) + 'train start')
        i = 0
        for i in range(self.num_episodes):

            #if i % eps_per_render == 0:
                #評価用
                #self.evaluation(i)
            #if i % eps_per_render == 0:
                #self.getAllQvaluesforDebug(i, best_only = False)
            isSqueeze = False
            terminal = False

            observation = self.env.reset()
            last_observation = observation
            for _ in range(self.no_op_steps):

                last_observation = observation
                #stop => done = Trueになってしまうが、見ていないため問題ない 
                observation, _, _, _ = self.env.step(4)  # Do nothing

            state = self.get_initial_state(observation, last_observation)

            start = time.time()

            if i % eps_per_render == 0:
                    self.env.render(i,0, self.network_path + '_act_' + str(self.num) + '_train.txt' ,self.num)

            steps = 0
            while not terminal:

                last_observation = observation

                if isSqueeze:
                    action, q = self.get_squeeze_action_and_q(state)
                    #isSqueeze = False
                else:
                    action, q = self.get_action_and_q(state)

                #デバッグ用(マルチスレッド上では動かないかもしれない)
                

                observation, reward_ori, terminal, r_args = self.env.step(action)
                if self.num_episodes / 5 > i:
                    if (r_args.isOverThreashold == True) and (random.random() > 0.2):
                        #isSqueeze = True
                        isSqueeze = False
                        #print('squeeze\n')

                steps += 1

                #ひたすら動作し続ける場合はここで落とす
                if self.step_limit != 0:
                    if self.step_limit < steps:
                        terminal = True
                        reward_ori = -1

                reward = reward_ori
                if self.reward_clipping:
                    reward = np.sign(reward_ori)
                                        
                processed_observation = self.preprocess(observation, last_observation)

                next_state = np.append(state[1:, :], processed_observation, axis=0)

                #debug
                #print('process actor' + str(self.num) + 'next_state=' +
                #str(next_state))
                #next_state = np.append(state[1:, :, :], processed_observation,
                #axis=0)

                #n-step bootstrap taret用のバッファにためる
                self.buffer.append((state, action, reward, next_state, terminal, q))

                self.R = round((self.R + reward * self.gamma_n) / self.gamma,3)


                # n-step transition
                if terminal:      # terminal state
                    if i % eps_per_render == 0:
                        with open(self.network_path + '_act_' + str(self.num) + '_train.txt','a') as fs:
                            fs.write("---------------- complete ----------------")

                    if isSqueeze:
                        text = 'EPISODE: {0:6d} / ACTOR: {1:3d} / TOTAL_STEPS: {2:8d} / STEPS: {3:5d} / EPSILON: {4:.5f} / REWARD: {5:3.0f} / SQUEEZE: {6:3d}\n'.format(self.episode + 1, self.num, self.t, self.duration, self.epsilon, reward, 1)
                    else:
                        text = 'EPISODE: {0:6d} / ACTOR: {1:3d} / TOTAL_STEPS: {2:8d} / STEPS: {3:5d} / EPSILON: {4:.5f} / REWARD: {5:3.0f} / SQUEEZE: {6:3d}\n'.format(self.episode + 1, self.num, self.t, self.duration, self.epsilon, reward, 0)
                    print(text)

                    with open(self.network_path + '_act_' + str(self.num) + 'history.txt','a') as fs:
                        fs.write(text)

                    isSqueeze = False

                    while len(self.buffer) > 0:

                        n = len(self.buffer)
    
                        # self.bufferの最初と最後の要素を取得する。)popではない。
                        # bufferの構造[state,action,reward,next_state,terminal, q-value(networkのeval結果)]
                        # [n_step*terminal][7?]
                        # get_sampleで出てくるrはself.Rのであることに注意
                        s, a, r, s_, done, q, q_ = self.get_sample(n)

                        self.local_memory.append((s, a, r, s_, done, q, q_))

                        # R = (R - reward) / gamma
                        #ここで計算されたRは次ループ時の"r"に相当する。=>ローカルメモリに追加される。
                        #terminalまでに得た報酬の総和Rから、即時報酬を引いていく。各行動に対する価値の分配
                        self.R = round((self.R - self.buffer[0][2]) / self.gamma,3)

                        #スタート→ゴールまで段々とRを計算していく感じ
                        self.buffer.pop(0)

                    self.R = 0


                if len(self.buffer) >= self.n_step:

                    # self.buffer[0]とself.buffer[引数-1]の情報を取得する。
                    # 現在地とnstep先の遷移状態を得る。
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
                        #先に入ったものから取り出す（スタート→ゴールの順）
                        data = self.local_memory.popleft()

                        state_batch.append(data[0])

                        action_batch.append(data[1])

                        reward_batch.append(data[2])

                        next_state_batch.append(data[3])

                        terminal_batch.append(data[4])

                        q_batch.append(data[5])

                        qn_batch.append(data[6])


                    terminal_batch = np.array(terminal_batch) + 0

                    # shape = (BATCH_SIZE, num_actions)
                    target_q_values_batch = self.target_q_values.eval(feed_dict={self.st: np.float32(np.array(next_state_batch))}, session=self.sess)

                    # DDQN
                    #1番q値が大きいものを選択
                    actions = np.argmax(qn_batch, axis=1)

                    #各行動に対するq値を取得
                    target_q_values_batch = np.array([target_q_values_batch[i][action] for i, action in enumerate(actions)])

                    # shape = (BATCH_SIZE,)
                    y_batch = reward_batch + (1 - terminal_batch) * self.gamma_n * target_q_values_batch



                    error_batch = self.error.eval(feed_dict={
                        self.s: np.float32(np.array(state_batch)),

                        self.a: action_batch,

                        self.q: q_batch,

                        self.y: y_batch

                    }, session=self.sess)



                    send = [(state_batch[i],action_batch[i],reward_batch[i],next_state_batch[i],terminal_batch[i]) for i in range(self.send_size)]

                    self.queue.put((send,error_batch))

                #update state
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

                self.duration += 1

                if i % eps_per_render == 0:
                    self.env.render(i,steps, self.network_path + '_act_' + str(self.num) + '_train.txt' ,self.num)


            elapsed = time.time() - start


            #if i % eps_per_render == 0:
                #text = 'EPISODE: {0:6d} / ACTOR: {1:3d} / TOTAL_STEPS: {2:8d} / STEPS: {3:5d} / EPSILON: {4:.5f} / TOTAL_REWARD: {5:3.0f} / MAX_Q_AVG: {6:2.4f} / STEPS_PER_SECOND: {7:.1f}'.format(self.episode + 1, self.num, self.t, self.duration, self.epsilon,

                #    self.total_reward, self.total_q_max / float(self.duration),

                #    self.duration / elapsed)


            #print(text)


            with open(self.env_name + '_output.txt','a') as f:

                f.write(text + "\n")


            self.total_reward = 0

            self.total_q_max = 0

            self.total_loss = 0

            self.duration = 0

            self.episode += 1



        print("Actor", self.num, "episodes" , i ,"is Over.")

        time.sleep(0.5)


# act EOF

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

        #セグメントをバッチサイズで決める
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

                 lr=0.00025 / 4,

                 save_interval=500,
                 #save_interval=50000,

                 print_interval=100,

                 #max_queue_no_added=2000
                 #Queueが空になる現象がX回起きたら終了
                 max_queue_no_added=10000):


        time.sleep(5)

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

        self.gamma_n = args.gamma ** args.n_step

        self.state_size = args.state_size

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

        self.step_limit = args.step_limit

        self.remote_memory = Memory(self.replay_memory_size)

        #tmp = bias()
        #self.num_actions = tmp.make(tData, vData, args.env_name).action_space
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

        self.tData = tData
        self.vData = vData

        # with tf.device('/gpu:0'):
        #print('learner test state_size:' + str(self.state_size))
        #print('learner' + 'build m net start')
        with tf.variable_scope("learner_parameters", reuse=True):
            self.s, self.q_values, q_network = self.build_network()
        #print('learner' + 'build m net comp')

        self.q_network_weights = self.bubble_sort_parameters(q_network.trainable_weights)
        #print('learner' + 'bubble sort m net comp')

        # Create target network
        #print('learner' + 'build t net start')
        with tf.variable_scope("learner_target_parameters", reuse=True):
            self.st, self.target_q_values, self.target_network = self.build_network()
        #print('learner' + 'build t net comp')

        self.target_network_weights = self.bubble_sort_parameters(self.target_network.trainable_weights)
        #print('learner' + 'bubble sort t net comp')

        # Define target network update operation

        self.update_target_network = [self.target_network_weights[i].assign(self.q_network_weights[i]) for i in range(len(self.target_network_weights))]
        #print('learner' + 'update t net comp')

        # Define loss and gradient update operation
        self.a, self.y, self.error_abs, self.loss, self.grad_update, self.gv, self.cl = self.build_training_op(self.q_network_weights)
        #print('learner' + 'loss and gradient op comp')

        self.sess = sess

        self.sess.run(tf.global_variables_initializer())
        #print('learner' + 'sess initialize comp')

        with tf.device("/cpu:0"):
            #saved networkweighではない？
            self.saver = tf.train.Saver(self.q_network_weights)
            #self.saver = tf.train.Saver(self.save_network_path)
            


        # Load network

        if self.load:
            self.LoadModel(self.save_network_path)
            
            #読み込むだけではなくてコンパイルも必要か?
            self.target_network.compile_model()

            #チェックポイントでエラーになるため削除(6/7)
            #self.load_network()

        params = self.sess.run((self.q_network_weights, self.target_network_weights))

        while not self.param_queue.full():

            self.param_queue.put(params)

        # Initialize target network

        self.sess.run(self.update_target_network)


    #移植
    def CopyModel(self, model1, model2):
        model1.saveModel(TEMP_MODEL_FILE_NAME)
        model2.loadModel(TEMP_MODEL_FILE_NAME)


    def LoadModel(self, filePath):
        #既存モデルがあれば読み込む
        if(os.path.exists(filePath)):
            self.SimpleLoadModel(filePath)
            #if(os.path.exists(STRONGEST_MODEL_NAME)):
            #    strongestDualNet.loadModel(STRONGEST_MODEL_NAME)
            #    print('LOAD MODEL2',flush=True)
            #else:
            #    strongestDualNet.loadModel(MODEL_FILE_NAME)
            #    print('LOAD MODEL',flush=True)
            print('LOAD MODEL complete',flush=True)
        else:
            # 初回は子機配布用にモデルファイルを作成しておく
            print('LOAD MODEL not found',flush=True)
            self.target_network.saveModel(filePath)
            
    #self."network"→build後のnetworkのこと。
    def SimpleLoadModel(self, filePath):
        del self.target_network.model
        self.target_network.model = load_model(fileName)

    def SaveModel(self, filePath):
        self.target_network.model.save(fileName)


    def bubble_sort_parameters(self, arr):

        change = True

        while change:

            change = False

            for i in range(len(arr) - 1):

                if arr[i].name > arr[i + 1].name:

                    arr[i], arr[i + 1] = arr[i + 1], arr[i]

                    change = True

        return arr

        #tensorflow.python.framework.errors_impl.InvalidArgumentError:
        #1,4,12
        #ValueError：Dimensions must be equal, but are 4 and 0 for
        #'lambda_1/add' (op: 'Add') with input shapes: [?,4,6,1], [?,0,4,6].
        #12,4,
        #ValueError: Dimensions must be equal, but are 6 and 11 for
        #'learner_parameters/lambda_1/add' (op: 'Add') with input shapes:
        #[?,6,1], [?,11,6].
        #4,12
        #ValueError: Dimensions must be equal, but are 6 and 3 for
        #'lambda_1/add' (op: 'Add') with input shapes: [?,6,1], [?,3,6].

    def build_network(self):
        #つまり、input shapeの順番はchannel last(None, データサイズ, 変数の種類数)が正しいのではないかと思います。
        #l_input = Input(shape=(4,84,84))
        #l_input = Input(shape=(14,))

        l_input = Input(shape=(4,12,)) 
        #print('learner' + 'input shape define comp')

        fltna = Flatten()(l_input)
        fltn = Dense(64, activation='relu', name="in_")(fltna)
        #print('learner' + 'dense in_ comp')

        v = Dense(64, activation='relu', name="dense_v1_")(fltn)
        #print('learner' + 'dense_v1_ comp')

        v = Dense(1, name="dense_v2_")(v)
        #print('learner' + 'dense_v2_ comp')

        adv = Dense(64, activation='relu', name="dense_adv1_")(fltna)
        #print('learner' + 'dense_adv1_ comp')

        adv = Dense(self.num_actions, name="dense_adv2_")(adv)
        #print('learner' + 'dense_adv2_ comp')
        #print('learner' + 'dense_adv2_ comp',flush=True)

        y = concatenate([v,adv])
        #print('learner' + 'concatenate comp')

        l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions,))(y)
        #print(l_output)
        #print('learner' + 'Lambda comp')
        # disable comma
        #l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] -
        #tf.stop_gradient(K.mean(a[:,1:],keepdims=True)),
        #output_shape=(self.num_actions))(y)
        model = Model(input=l_input,output=l_output)
        #print('learner' + 'model generate comp')

        s = tf.placeholder(tf.float32, [None, 4,12])
        #print('learner' + 'define placeholder comp')
        #s = tf.placeholder(tf.float32, [None, self.state_length,
        #self.frame_width, self.frame_height])
        q_values = model(s)
        #print('learner' + 'set placeholder comp')

        return s, q_values, model



    def huber_loss(self, x, delta=1.0):

        return tf.where(tf.abs(x) < delta,

            tf.square(x) * 0.5,

            delta * (tf.abs(x) - 0.5 * delta))





    def build_training_op(self, q_network_weights):

        a = tf.placeholder(tf.int64, [None])

        y = tf.placeholder(tf.float32, [None])

        #w = tf.placeholder(tf.float32, [None])



        # Convert action to one hot vector.  shape=(BATCH_SIZE, num_actions)

        a_one_hot = tf.one_hot(a, self.num_actions, 1.0, 0.0)

        # shape = (BATCH_SIZE,)

        q_value = tf.reduce_sum(tf.multiply(self.q_values, a_one_hot), reduction_indices=1)



        # Clip the error, the loss is quadratic when the error is in (-1, 1),
        # and linear outside of that region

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

            print('Successfully loaded atLearner: ' + checkpoint.model_checkpoint_path)

        else:

            print('Training new network atLearner...')







    def run(self):#, server):


        
        if self.remote_memory.length() < self.initial_memory_size:
            #メモリが一定数溜まるまでココ
            print("Learner is Waiting... Replay memory have {} transitions".format(self.remote_memory.length()))


            while not self.queue.empty():
                #キュー(td_err)に何か入ってれば取り出す
                t_error = self.queue.get()

                for i in range(len(t_error[0])):
                    #リモートメモリ(優先度木)に追加する
                    self.remote_memory.add(t_error[0][i], t_error[1][i])



            if not self.param_queue.full():
                #フルになるまで再帰呼び出し
                params = self.sess.run((self.q_network_weights, self.target_network_weights))
                
                while not self.param_queue.full():
                    #満タンじゃなくなるまで取り出し
                    self.param_queue.put(params)



            time.sleep(4)

            return self.run()



        print("Learner Starts!")
        #queue add数 < 2000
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


            #バッチデータ生成
            for data in minibatch:

                state_batch.append(data[0])

                action_batch.append(data[1])

                reward_batch.append(data[2])

                #shape = (BATCH_SIZE, 4, 32, 32)

                next_state_batch.append(data[3])

                terminal_batch.append(data[4])


                self.total_q_max += np.max(self.q_values.eval(feed_dict={self.s: [np.float32(data[0])]},session=self.sess))



            # Convert True to 1, False to 0

            terminal_batch = np.array(terminal_batch) + 0

            # shape = (BATCH_SIZE, num_actions)
            target_q_values_batch = self.target_q_values.eval(feed_dict={self.st: np.float32(np.array(next_state_batch))}, session=self.sess)

            # DDQN
            actions = np.argmax(self.q_values.eval(feed_dict={self.s: np.float32(np.array(next_state_batch))}, session=self.sess), axis=1)

            target_q_values_batch = np.array([target_q_values_batch[i][action] for i, action in enumerate(actions)])

            # shape = (BATCH_SIZE,)

            y_batch = reward_batch + (1 - terminal_batch) * self.gamma_n * target_q_values_batch





            error_batch = self.error_abs.eval(feed_dict={
                self.s: np.float32(np.array(state_batch)),

                self.a: action_batch,

                self.y: y_batch

            }, session=self.sess)





            loss, _ = self.sess.run([self.loss, self.grad_update], feed_dict={
                self.s: np.float32(np.array(state_batch)),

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

                text_l = 'AVERAGE LOSS: {0:.5F} / AVG_MAX_Q: {1:2.4F} / LEARN PER SECOND: {2:.1F} / NUM LEARN: {3:5d}'.format(self.total_loss / self.print_interval, self.total_q_max / (self.print_interval * self.batch_size), self.print_interval / self.total_time, self.t)

                print(text_l)

                with open(self.env_name + '_output.txt','a') as f:

                    f.write(text_l + "\n")

                #print("Average Loss: ", self.total_loss/PRINT_LOSS_INTERVAL, "
                #/ Learn Per Second: ", PRINT_LOSS_INTERVAL/self.total_time, "
                #/ AVG_MAX_Q",
                #self.total_q_max/(PRINT_LOSS_INTERVAL*BATCH_SIZE))

                self.total_loss = 0

                self.total_time = 0

                self.total_q_max = 0



            # Remove excess memory

            # if self.t % self.memory_remove_interval == 0 and
            # self.remote_memory.length() > self.replay_memory_size:

            #     self.remote_memory.remove()



            # Update target network

            if self.t % self.target_update_interval == 0:

                self.sess.run(self.update_target_network)



            # Save network

            if self.t % self.save_interval == 0:

                if True:
                    #original
                    save_path = self.saver.save(self.sess, self.save_network_path , global_step=(self.t))
                    print('Successfully saved: ' + save_path)

                    #DIRECTORY_NAME = self.save_network_path + '\\' #os.path.dirname(os.path.abspath(__file__)) + '\\'
                    #MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'
                    #self.target_q_values.saveModel(MODEL_FILE_NAME)

                    #チェックポイントと一緒に移植したSave modelも実行する
                    #self.SaveModel(self.save_network_path)
                else:
                    #ちゃんと保存できてなかったらこっちを試す
                    json_string = model.to_json()
                    open(self.save_network_path + 'learner.json', 'w').write(json_string)

                    #save weight
                    model.save_weights(self.save_network_path + 'learner.h5')


        DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
        MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'
        self.target_network.saveModel(MODEL_FILE_NAME)

        print("The Learning is Over.")

        time.sleep(0.5)


# learner EOF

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

import os


class Agent:

    def __init__(self,

                 args,

                 sess,

                 tData,

                 vData,

                 #action_interval=4,
                 action_interval=1,

                 no_op_steps=4,                # Maximum number of "do nothing" actions to be performed by the
                                               # agent at the start of an episode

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

        self.gamma_n = self.gamma ** self.n_step

        self.state_size = args.state_size

        self.test_epsilon = test_epsilon

        self.action_interval = action_interval

        self.no_op_steps = no_op_steps

        self.step_limit = args.step_limit

        self.num = 0

        DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
        MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'
        self.loadedModel = load_model(MODEL_FILE_NAME, custom_objects={'huberloss': huberloss})
       
        # 環境の作成
        dummy = bias()
        self.env = dummy.make(tData, vData, args.env_name)

        self.num_actions = 5 #self.env.action_space.n

        self.t = 0

        self.repeated_action = 0

        self.tData = tData
        self.vData = vData

        with tf.variable_scope("learner_parameters", reuse=True):
            self.s, self.q_values, self.q_network = self.build_network()

        DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
        TEMP_WEIGHTS_FILE_NAME = DIRECTORY_NAME + 'temp_model.h5'

        MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'

        #各層毎に名前順でパラメタのソートを行う。(意図??)
        #新しいロード方法ではこれは不要か？
        self.q_network_weights = self.bubble_sort_parameters(q_network.trainable_weights)

        self.sess = sess

        self.sess.run(tf.global_variables_initializer())

        #デバイスを指定して処理を実行
        with tf.device("/cpu:0"):
            #コメントにはSaverがうまく動かないとの記載あり
            self.saver = tf.train.Saver(self.q_network_weights)
            #パスが違うためこちらも試す
            #self.saver = tf.train.Saver(self.save_network_path)

            #load model
            #json_string = q_network.to_json()
            #q_network = model_from_json(json_string)

            #load weights
            #ちゃんと読めてなかったらこっちを試す
            #q_network.load_weights(self.save_network_path + 'learner.h5')

        # Load network

        if self.load:
            self.LoadModel(self.save_network_path)

            #読み込むだけではなくてコンパイルも必要か?
            self.q_network.compile_model()
            #チェックポイントでエラーが出るため削除(6/7) 代わりに動作保証済のロードで読み込み
            #self.load_network()


    def CopyModel(self, model1, model2):
        model1.saveModel(TEMP_MODEL_FILE_NAME)
        model2.loadModel(TEMP_MODEL_FILE_NAME)


    def LoadModel(self, filePath):
        #既存モデルがあれば読み込む
        if(os.path.exists(filePath)):
            self.SimpleLoadModel(filePath)
            #if(os.path.exists(STRONGEST_MODEL_NAME)):
            #    strongestDualNet.loadModel(STRONGEST_MODEL_NAME)
            #    print('LOAD MODEL2',flush=True)
            #else:
            #    strongestDualNet.loadModel(MODEL_FILE_NAME)
            #    print('LOAD MODEL',flush=True)
            print('LOAD MODEL complete',flush=True)
        else:
            # 初回は子機配布用にモデルファイルを作成しておく
            print('LOAD MODEL not found',flush=True)
            selfPlayDualNet.saveModel(filePath)
            
    #self."network"→build後のnetworkのこと。
    def SimpleLoadModel(self, filePath):
        del self.q_network.model
        self.q_network.model = load_model(fileName)

    def SaveModel(self, filePath):
        self.q_network.model.save(fileName)

    def load_network(self):
        a = 0

    #チェックポイントのロード
    def load_network_old(self):
        #この辺でエラー
        checkpoint = tf.train.get_checkpoint_state(self.save_network_path)

        if checkpoint and checkpoint.model_checkpoint_path:
            #この辺でエラー
            self.saver.restore(self.sess, checkpoint.model_checkpoint_path)
            
            #ロードの前にこれが出ているか確認する。
            #＊checkoint
            #＊linera.data-00000-of-00001
            #＊linear.index
            #＊linear.meta
            
            #パターン2
            # TensorFlowのセッション
            #sess = tf.Session()
            # 訓練済みモデルのmetaファイルを読み込み
            #saver = tf.train.import_meta_graph('linear.meta')
            #saver.restore(sess,tf.train.latest_checkpoint('./'))


            #dense_v1_など、agent時の読み込みと、保存時のパラーメータ名が異なる。
            #checkPointは作成されていてもmodelが無い場合はエラーになる

            #これが出たら、宣言前にリストアしようとしている可能性が高い
            #ValueError: No variables to save

            #パスが悪い可能性がある。model_checkpoint_pathは拡張子が".ckpt"になっているか？？
            #saver.restore(sess, "model.ckpt")

            #保存されたデータがあるかどうかをチェックする
            #無ければckptはNoneになる。
            #ckpt = tf.train.get_checkpoint_state('./'):

            print('Successfully loaded: ' + checkpoint.model_checkpoint_path)

        else:

            print('Training new network...')



    def bubble_sort_parameters(self, arr):

        change = True

        while change:

            change = False

            for i in range(len(arr) - 1):
                #nameがさすもの
                if arr[i].name > arr[i + 1].name:

                    arr[i], arr[i + 1] = arr[i + 1], arr[i]

                    change = True

        return arr


    def build_network(self):
        #つまり、input shapeの順番はchannel last(None, データサイズ, 変数の種類数)が正しいのではないかと思います。
        #l_input = Input(shape=(4,84,84))
        #l_input = Input(shape=(14,))

        l_input = Input(shape=(4,2,)) 
        print('learner' + 'input shape define comp')

        fltna = Flatten()(l_input)
        fltn = Dense(64, activation='relu', name="in_")(fltna)
        print('learner' + 'dense in_ comp')

        v = Dense(64, activation='relu', name="dense_v1_")(fltn)
        print('learner' + 'dense_v1_ comp')

        v = Dense(1, name="dense_v2_")(v)
        print('learner' + 'dense_v2_ comp')

        adv = Dense(64, activation='relu', name="dense_adv1_")(fltna)
        print('learner' + 'dense_adv1_ comp')

        adv = Dense(self.num_actions, name="dense_adv2_")(adv)
        print('learner' + 'dense_adv2_ comp')
        #print('learner' + 'dense_adv2_ comp',flush=True)

        y = concatenate([v,adv])
        print('learner' + 'concatenate comp')

        l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions,))(y)
        print(l_output)
        print('learner' + 'Lambda comp')
        # disable comma
        #l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] -
        #tf.stop_gradient(K.mean(a[:,1:],keepdims=True)),
        #output_shape=(self.num_actions))(y)
        model = Model(input=l_input,output=l_output)
        print('learner' + 'model generate comp')

        s = tf.placeholder(tf.float32, [None, 4,2])
        print('learner' + 'define placeholder comp')
        #s = tf.placeholder(tf.float32, [None, self.state_length,
        #self.frame_width, self.frame_height])
        q_values = model(s)
        print('learner' + 'set placeholder comp')

        return s, q_values, model


    def preprocess(self, observation, last_observation):
        processed_observation = np.array(observation[2:])

        return np.reshape(processed_observation, (1,self.state_size))        #return np.reshape(processed_observation, (1, self.frame_width,
                                                                             #self.frame_height))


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
        processed_observation = np.array(observation[2:])

        #これまでの状態から最新の4状態について取得する。
        state = [processed_observation for _ in range(self.state_length)]

        return np.stack(state, axis=0)


    def get_action_at_test(self, state):

        action = self.repeated_action

        if self.t % self.action_interval == 0:

            if random.random() <= self.test_epsilon:

                action = random.randrange(self.num_actions)

            else:
                actions = self.q_values.eval(feed_dict={self.s: [np.float32(state)]})

                #ちゃんと読み込めているか確認したい
                print('debug act worth=' + str(actions))
                print(str(actions))


                action = np.argmax(actions)

            self.repeated_action = action

        self.t += 1



        return action

# test_agt EOF


#!/usr/bin/env python
# -*- coding: utf-8 -*-

#env start
from PIL import Image
import os
import sys
import random
import numpy as np
import matplotlib.pyplot as plt
import argparse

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

        #前回との差分を追加(centerも入れる。)
        for j in range(self.additionalChannel):
            self.currentState.append(0)
        self.oldState = np.array(self.currentState)

        if isChangeMap:
            #thresholdの設定
            self.set_threashold()

        return self.currentState


    def set_threashold(self, point=None):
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

        #外に出たのかどうかを目視したい
        self.renderData = np.array([
                       ['__','__','__','__','__','__','__','__','__','__','__','__','__','__','__','__','__'],
                       ['__','□','□','□','□','□','□','□','□','□','□','□','□','□','□','□','__'],
                       ['__','□','□','□','□','□','□','□','□','□','□','□','□','□','□','□','__'],
                       ['__','□','□','□','□','□','□','□','□','□','□','□','□','□','□','□','__'],
                       ['__','□','□','□','□','□','□','□','□','□','□','□','□','□','□','□','__'],
                       ['__','□','□','□','□','□','□','□','□','□','□','□','□','□','□','□','__'],
                       ['__','□','□','□','□','□','□','□','□','□','□','□','□','□','□','□','__'],
                       ['__','□','□','□','□','□','□','□','□','□','□','□','□','□','□','□','__'],
                       ['__','□','□','□','□','□','□','□','□','□','□','□','□','□','□','□','__'],
                       ['__','__','__','__','__','__','__','__','__','__','__','__','__','__','__','__','__']])

        copy_currentTarget = []

        for copy_currentTarget in self.currentTarget:
            self.renderData[int(copy_currentTarget[1])+1,int(copy_currentTarget[0])+1] = '■'

        copy_history = []
        for copy_history in self.history:
            self.renderData[int(copy_history[0]+1),int(copy_history[1])+1] = copy_history[2]

        if self.renderData[int(self.currentState[1]+1),int(self.currentState[0])+1] == '■':
            self.renderData[int(self.currentState[1]+1),int(self.currentState[0])+1] = '◎'
        else:
            if self.selectedAction != 4:
                self.renderData[int(self.currentState[1]+1),int(self.currentState[0])+1] = '○'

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
        #0708 学習速度向上のため、センサ値が閾値以上になっているかのフラグを追加
        isOverThreashold = False
        is_completed = False

        #0702 stop = done,かつ判定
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

        #0708 学習速度向上のため、センサ値が閾値以上になっているかのフラグを追加
        parser = argparse.ArgumentParser()
        parser.add_argument('--isOverThreashold', type=bool, default=False, help='false:not goal position / true:goal position')
        args = parser.parse_args()

        #既に範囲外にも関わらず入ってきたら強制的にoutofRange
        if self.is_overRange == True:
            # print('out of range old')
            self.reward = self.reward_out_range
            self.done = True
            return self.currentState, self.reward, self.done, args
        
        # range 判定必須
        #tmpState[0] = X軸, [1] = Y軸
        #※historyに追加されるのは[y,x,act]の順
        if act == 0:
            tmp = [tmpState[1],tmpState[0],"→"]
            self.history.append(tmp)    
            tmpState[0] += 1

        elif act == 1:
            tmp = [tmpState[1],tmpState[0],"←"]
            self.history.append(tmp)
            tmpState[0] -= 1
        elif act == 2:
            tmp = [tmpState[1],tmpState[0],"↓"]
            self.history.append(tmp)
            tmpState[1] += 1
        elif act == 3:
            tmp = [tmpState[1],tmpState[0],"↑"]
            self.history.append(tmp)
            tmpState[1] -= 1
        elif act == 4:
            tmp = [tmpState[1],tmpState[0],"●"]
            self.history.append(tmp)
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
            return self.currentState, self.reward, self.done, args

        #ここで内部ステータスを更新する
        nextState = np.zeros(14)
        nextState[0] = tmpState[0]
        nextState[1] = tmpState[1]
        nextState[2:8] = np.array(self.field[int(tmpState[0]),int(tmpState[1])][0:6])

        # 差分
        nextState[8] = nextState[2] - tmpState[2]
        nextState[9] = nextState[3] - tmpState[3]
        nextState[10] = nextState[4] - tmpState[4]
        nextState[11] = nextState[5] - tmpState[5]
        nextState[12] = nextState[6] - tmpState[6]
        nextState[13] = nextState[7] - tmpState[7]

        self.oldState = np.array(self.currentState)
        self.currentState = np.array(nextState)

        self.reward, self.done, args.isOverThreashold = self.get_reward(act)

         #例えば (0~12まで) self.currentState[:13], self.reward, self.done
        return self.currentState, self.reward, self.done, args


    #train中のそれぞれのactパラメータ確認用
    def SetDebugDeg(self, x,y):
        #0708 学習速度向上のため、センサ値が閾値以上になっているかのフラグを追加
        parser = argparse.ArgumentParser()
        parser.add_argument('--isOverThreashold', type=bool, default=False, help='false:not goal position / true:goal position')
        args = parser.parse_args()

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

        self.reward, self.done, args.isOverThreashold  = self.get_reward()

        #例えば (0~12まで) self.currentState[:13], self.reward, self.done
        return self.currentState, self.reward, self.done, args

#end envi

#!/usr/bin/env python
# -*- coding: utf-8 -*-

#参考サイト
#https://qiita.com/omuram/items/bb7d463d8177cb395bb7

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

    ld = load(4)
    tData, vData = ld.getAllData()

    parser = argparse.ArgumentParser()

    parser.add_argument('--num_actors', type=int, default=4, help='number of Actors')

    parser.add_argument('--env_name', type=str, default='himawari-v0', help='_')

    parser.add_argument('--train', type=int, default=1, help='train mode or test mode')

    parser.add_argument('--test_gui', type=int, default=0, help='decide whether you use GUI or not in test mode')

    parser.add_argument('--load', type=int, default=0, help='loading saved network')

    parser.add_argument('--network_path', type=str, default=0, help='used in loading and saving (default: \'Output\saved_networks/<env_name>\')')

    #parser.add_argument('--replay_memory_size', type=int, default=2000000, help='replay memory size')
    parser.add_argument('--replay_memory_size', type=int, default=2000000, help='replay memory size')
    
    #parser.add_argument('--initial_memory_size', type=int, default=20000, help='Learner waits until replay memory stores this number of transition')
    parser.add_argument('--initial_memory_size', type=int, default=20000, help='Learner waits until replay memory stores this number of transition')
    
    #parser.add_argument('--num_episodes', type=int, default=10000, help='number of episodes each agent plays')
    parser.add_argument('--num_episodes', type=int, default=50000, help='number of episodes each agent plays')

    #parser.add_argument('--frame_width', type=int, default=84, help='width of input frames')
    parser.add_argument('--frame_width', type=int, default=14, help='width of input frames')

    #parser.add_argument('--frame_height', type=int, default=84, help='height of input frames')
    parser.add_argument('--frame_height', type=int, default=7, help='height of input frames')

    #parser.add_argument('--state_length', type=int, default=4, help='number of input frames')
    parser.add_argument('--state_length', type=int, default=4, help='number of input frames')

    
    #通常のDQNでは、次の状態へのstepで得られる報酬と次の状態でのQ値の和が、その状態でのQ値の目標値としていた。
    #それをn-step先までの累積報酬とn-step先でのQ値の和にしたものが multi-step bootstrap target
    #nステップ先までの遷移を格納するBufferを作成し、nステップ先まで溜まったら累積報酬を計算してローカルメモリにpushするという感じです。
    parser.add_argument('--n_step', type=int, default=3, help='n step bootstrap target')

    parser.add_argument('--gamma', type=float, default=0.99, help='discount factor')

    parser.add_argument('--state_size', type=int, default=12, help='6 + diff(6)')
    
    parser.add_argument('--reward_clipping', type=int, default=1, help='1=sign(r_ori), 0=r_ori')

    parser.add_argument('--step_limit', type=int, default=99, help='0:no limit, 1~:limit')
    #引数として与えたい
    #parser.add_argument('--data', type=float, default=allData, help='loadData')

    args = parser.parse_args()

    if args.network_path == 0:
        args.network_path = 'Output\saved_networks/' + args.env_name

    if not args.load:
        #assert not os.path.exists('saved_networks/'+args.env_name), 'Saved network already exists.'
        tmp = 0
        while(True):
            if os.path.exists('Output\saved_networks' + str(tmp) + '/'+args.env_name):
                args.network_path = 'Output\saved_networks' + str(tmp) + '/' + args.env_name
            else:
                args.network_path = 'Output\saved_networks' + str(tmp) + '/' + args.env_name
                break
            tmp = tmp + 1
    else:
        tmp = 0
        while(True):
            if os.path.exists('Output\saved_networks' + str(tmp) + '/'+args.env_name):
                args.network_path = 'Output\saved_networks' + str(tmp) + '/' + args.env_name
            else:
                #最後のパスを利用するため。
                args.network_path = 'Output\saved_networks' + str(tmp-1) + '/' + args.env_name
                break
            tmp = tmp + 1

        if not os.path.exists(args.network_path):
            print('not found networkfolder')



    if not os.path.exists(args.network_path):
        os.makedirs(args.network_path)

    
    if args.train:
        assert not os.path.exists(args.network_path+'_output.txt'), 'Output file already exists. Change file name.'

   




    if args.train:

        transition_queue = mp.Queue(100)



        param_queue = mp.Queue(args.num_actors)

        ps = [mp.Process(target=leaner_work, args=(args, (transition_queue, param_queue), tData, vData))]



        for i in range(args.num_actors):

            ps.append(mp.Process(target=actor_work, args=(args, (transition_queue, param_queue), i, tData,vData)))



        for p in ps:
            print('process start')
            p.start()

            time.sleep(0.5)



        for p in ps:
            print('process join')
            p.join()


    
    # Test Mode
        
    else:

        from test_agt import Agent

        bi = bias()
        env = bi.make(tData, vData, args.env_name)

        sess = tf.InteractiveSession()

        agent = Agent(args, sess, tData, vData)

        t = 0

        total_reward = 0

        for episode in range(100):

            terminal = False
 
            observation = env.reset(True)

            for _ in range(agent.no_op_steps):

                last_observation = observation

                observation, _, _, _ = env.step(4)  # Do nothing

            state = agent.get_initial_state(observation, last_observation)

            with open(args.network_path + '\_evaluation.txt','a') as f:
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

                state = np.append(state[1:, :], processed_observation, axis=0)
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

