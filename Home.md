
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
                 action_interval = 1,

                 no_op_steps=4,                # Maximum number of "do nothing" actions to be performed by the agent at the start of an episode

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

        self.state_size = args.state_size

        self.test_epsilon = test_epsilon



        self.action_interval = action_interval

        self.no_op_steps = no_op_steps

        self.step_limit = args.step_limit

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
            self.s, self.q_values, self.q_network = self.build_network()

        DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
        TEMP_WEIGHTS_FILE_NAME = DIRECTORY_NAME + 'temp_model.h5'

        MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'
        TEMP_MODEL_FILE_NAME = DIRECTORY_NAME + 'temp_model.h5'
        STRONGEST_MODEL_NAME = DIRECTORY_NAME + 'strongest_model.h5'

        #各層毎に名前順でパラメタのソートを行う。(意図??)
        #新しいロード方法ではこれは不要か？
        self.q_network_weights = self.bubble_sort_parameters(q_network.trainable_weights)

        self.sess = sess

        self.sess.run(tf.global_variables_initializer())

        #デバイスを指定して処理を実行
        with tf.device("/cpu:0"):
            #コメントにはSaverがうまく動かないとの記載あり
            self.saver = tf.train.Saver(self.q_network_weights)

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

    #チェックポイントのロード
    def load_network(self):
        #この辺でエラー
        checkpoint = tf.train.get_checkpoint_state(self.save_network_path)

        if checkpoint and checkpoint.model_checkpoint_path:
            #この辺でエラー
            self.saver.restore(self.sess, checkpoint.model_checkpoint_path)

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

        l_input = Input(shape=(4,12)) 
        fltn = Dense(128, activation='relu', name="in_")(l_input)

        v = Dense(128, activation='relu', name="dense_v1_")(fltn)

        v = Dense(1, name="dense_v2_")(v)

        adv = Dense(128, activation='relu', name="dense_adv1_")(fltn)

        adv = Dense(self.num_actions, name="dense_adv2_")(adv)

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

        s = tf.placeholder(tf.float32, [None, self.state_length, self.state_size])
        #s = tf.placeholder(tf.float32, [None, self.state_length, self.frame_width, self.frame_height])
        q_values = model(s)

        return s, q_values, model


    def preprocess(self, observation, last_observation):
        processed_observation = np.array(observation[2:])

        return np.reshape(processed_observation, (1,self.state_size))        #return np.reshape(processed_observation, (1, self.frame_width, self.frame_height))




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


----------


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

                 lr=0.00025/4,

                 save_interval=1000,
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
        print('learner test state_size:' + str(self.state_size))
        print('learner' + 'build m net start')
        with tf.variable_scope("learner_parameters", reuse=True):
            self.s, self.q_values, q_network = self.build_network()
        print('learner' + 'build m net comp')

        self.q_network_weights = self.bubble_sort_parameters(q_network.trainable_weights)
        print('learner' + 'bubble sort m net comp')

        # Create target network
        print('learner' + 'build t net start')
        with tf.variable_scope("learner_target_parameters", reuse=True):
            self.st, self.target_q_values, self.target_network = self.build_network()
        print('learner' + 'build t net comp')

        self.target_network_weights = self.bubble_sort_parameters(self.target_network.trainable_weights)
        print('learner' + 'bubble sort t net comp')

        # Define target network update operation

        self.update_target_network = [self.target_network_weights[i].assign(self.q_network_weights[i]) for i in range(len(self.target_network_weights))]
        print('learner' + 'update t net comp')

        # Define loss and gradient update operation
        self.a, self.y, self.error_abs, self.loss, self.grad_update, self.gv, self.cl = self.build_training_op(self.q_network_weights)
        print('learner' + 'loss and gradient op comp')

        self.sess = sess

        self.sess.run(tf.global_variables_initializer())
        print('learner' + 'sess initialize comp')

        with tf.device("/cpu:0"):

            self.saver = tf.train.Saver(self.q_network_weights)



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
        #ValueError：Dimensions must be equal, but are 4 and 0 for 'lambda_1/add' (op: 'Add') with input shapes: [?,4,6,1], [?,0,4,6].
        #12,4,
        #ValueError: Dimensions must be equal, but are 6 and 11 for 'learner_parameters/lambda_1/add' (op: 'Add') with input shapes: [?,6,1], [?,11,6].
        #4,12
        #ValueError: Dimensions must be equal, but are 6 and 3 for 'lambda_1/add' (op: 'Add') with input shapes: [?,6,1], [?,3,6].

    def build_network(self):
        #つまり、input shapeの順番はchannel last(None, データサイズ, 変数の種類数)が正しいのではないかと思います。
        #l_input = Input(shape=(4,84,84))
        #l_input = Input(shape=(14,))

        l_input = Input(shape=(None,4,12))
        print('learner' + 'input shape define comp')

        fltn = Dense(128, activation='relu', name="in_")(l_input)
        print('learner' + 'dense in_ comp')

        v = Dense(128, activation='relu', name="dense_v1_")(fltn)
        print('learner' + 'dense_v1_ comp')

        v = Dense(1, name="dense_v2_")(v)
        print('learner' + 'dense_v2_ comp')

        adv = Dense(128, activation='relu', name="dense_adv1_")(fltn)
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
        #l_output = Lambda(lambda a: K.expand_dims(a[:, 0], -1) + a[:, 1:] - tf.stop_gradient(K.mean(a[:,1:],keepdims=True)), output_shape=(self.num_actions))(y)
        model = Model(input=l_input,output=l_output)
        print('learner' + 'model generate comp')

        s = tf.placeholder(tf.float32, [None, self.state_length, self.state_size])
        print('learner' + 'define placeholder comp')
        #s = tf.placeholder(tf.float32, [None, self.state_length, self.frame_width, self.frame_height])
        q_values = model(s)
        print('learner' + 'set placeholder comp')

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

                if True:
                    #original
                    save_path = self.saver.save(self.sess, self.save_network_path , global_step=(self.t))
                    print('Successfully saved: ' + save_path)

                    #チェックポイントと一緒に移植したSave modelも実行する
                    self.SaveModel(self.save_network_path)
                else:
                    #ちゃんと保存できてなかったらこっちを試す
                    json_string = model.to_json()
                    open(self.save_network_path + 'learner.json', 'w').write(json_string)

                    #save weight
                    model.save_weights(self.save_network_path + 'learner.h5')


        print("The Learning is Over.")

        time.sleep(0.5)


# learner EOF