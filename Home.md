using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;
using System.Diagnostics;
using System.IO;
using System.Configuration;
using System.Threading;
using System.ComponentModel;
using System.Data;

namespace View
{
    /// <summary>
    /// MainWindow.xaml の相互作用ロジック
    /// </summary>
    public partial class MainWindow : Window
    {
        /// <summary>
        /// Python
        /// ConfigurationManager.AppSettings["PYTHON EXE"];
        /// </summary>
        String PYTHON_EXE = ConfigurationManager.AppSettings["PYTHON EXE"];

        /// <summary>
        /// Python app
        /// ConfigurationManager.AppSettings["PYTHON APP"];
        /// </summary>
        String PYTHON_APP = ConfigurationManager.AppSettings["PYTHON APP"];

        // Python用
        Process _process = new Process();
        StreamReader _reader;
        StreamWriter _writer;
        Boolean _opend = false;

        ViewModel _viewModel = new ViewModel();
        CancellationTokenSource _cts;
        public MainWindow()
        {
            InitializeComponent();


            this.DataContext = _viewModel;
            Utility.dataCreated += RowCreated;
        }

        Task OpenAsync(
            IProgress<Int32> progress,
            CancellationToken cancel,
            ViewModel viewModel)
        {
            return Task.Run(() =>
            {
                //非同期の処理
                Console.Write("start");

                ProcessStartInfo processStartInfo = new ProcessStartInfo(PYTHON_EXE);
                processStartInfo.UseShellExecute = false;
                processStartInfo.RedirectStandardOutput = true;
                processStartInfo.RedirectStandardInput = true;

                processStartInfo.Arguments = PYTHON_APP;
                _process.StartInfo = processStartInfo;

                _process.Start();

                _reader = _process.StandardOutput;
                _writer = _process.StandardInput;

                _opend = true;

                //ここでPythonからの要求を処理する
                try
                {
                    String result = "";
                    while (viewModel.IsTrain)
                    {   //train
                        if (cancel.IsCancellationRequested)
                        {
                            _writer.WriteLine(DefineParameter.COMMAND_SHUTDOWN + DefineParameter.STATUS_START);
                            _writer.Flush();
                            System.Threading.Thread.Sleep(50);

                            while (result.Contains(DefineParameter.COMMAND_SHUTDOWN + DefineParameter.STATUS_COMPLETE))
                            {
                                result = _reader.ReadLine();
                                System.Threading.Thread.Sleep(50);
                            }

                            if (_process != null)
                            {
                                _process.Close();
                            }
                            _opend = false;

                            cancel.ThrowIfCancellationRequested();
                        }

                        result = _reader.ReadLine();

                        if (result != null)
                        {
                            Console.WriteLine(result);
                            if (result.Contains(DefineParameter.COMMAND_INITIALIZE + DefineParameter.STATUS_COMPLETE))
                            {
                                _writer.WriteLine(DefineParameter.COMMAND_TRAIN + DefineParameter.STATUS_START);
                                _writer.Flush();
                                result = _reader.ReadLine();
                            }
                            else if (result.Contains(DefineParameter.COMMAND_TRAIN + DefineParameter.STATUS_COMPLETE))
                            {
                                _writer.WriteLine(DefineParameter.COMMAND_SHUTDOWN + DefineParameter.STATUS_START);
                                _writer.Flush();
                                System.Threading.Thread.Sleep(50);

                                while (result.Contains(DefineParameter.COMMAND_SHUTDOWN + DefineParameter.STATUS_COMPLETE))
                                {
                                    result = _reader.ReadLine();
                                    System.Threading.Thread.Sleep(50);
                                }

                                if (_process != null)
                                {
                                    _process.Close();
                                }
                                _opend = false;


                                break;
                            }
                            else if (result.Contains(DefineParameter.COMANND_FIELD_DATA))
                            {
                                UpdateFieldData(result, viewModel);
                            }
                        }
                        else
                        {
                            throw new Exception();
                        }
                    }


                    while (viewModel.IsTest)
                    {   //test
                        //コードもテスト=trueに切り替える必要あり
                        if (cancel.IsCancellationRequested)
                        {
                            _writer.WriteLine(DefineParameter.COMMAND_SHUTDOWN + DefineParameter.STATUS_START);
                            _writer.Flush();
                            System.Threading.Thread.Sleep(50);

                            while (result.Contains(DefineParameter.COMMAND_SHUTDOWN + DefineParameter.STATUS_COMPLETE))
                            {
                                result = _reader.ReadLine();
                                System.Threading.Thread.Sleep(50);
                            }

                            if (_process != null)
                            {
                                _process.Close();
                            }
                            _opend = false;

                            cancel.ThrowIfCancellationRequested();
                        }

                        result = _reader.ReadLine();

                        if (result != null)
                        {
                            Console.WriteLine(result);
                            if (result.Contains(DefineParameter.COMMAND_INITIALIZE + DefineParameter.STATUS_COMPLETE))
                            {
                                _writer.WriteLine(DefineParameter.COMMAND_TEST + DefineParameter.STATUS_START);
                                _writer.Flush();
                                result = _reader.ReadLine();
                            }
                            else if (result.Contains(DefineParameter.COMMAND_TEST + DefineParameter.STATUS_COMPLETE))
                            {
                                _writer.WriteLine(DefineParameter.COMMAND_SHUTDOWN + DefineParameter.STATUS_START);
                                _writer.Flush();
                                System.Threading.Thread.Sleep(50);

                                while (result.Contains(DefineParameter.COMMAND_SHUTDOWN + DefineParameter.STATUS_COMPLETE))
                                {
                                    result = _reader.ReadLine();
                                    System.Threading.Thread.Sleep(50);
                                }

                                if (_process != null)
                                {
                                    _process.Close();
                                }
                                _opend = false;


                                break;
                            }
                            else if (result.Contains(DefineParameter.COMANND_FIELD_DATA))
                            {
                                UpdateFieldData(result, viewModel);
                                Thread.Sleep(500);
                            }
                        }
                        else
                        {
                            throw new Exception();
                        }
                    }
                }
                catch
                {
                    if (_process != null)
                    {
                        _process.Close();
                    }
                    _opend = false;
                }
            });
        }

        private void UpdateFieldData(String result, ViewModel viewModel)
        {

            Int32 currentColumnNum = 0;
            List<DataRow> fieldData = new List<DataRow>();
            DataRow dataRow = viewModel.FieldData.NewRow();
            Boolean isHeader = true;
            foreach (String d in result.Split(','))
            {
                if (isHeader)
                {   //header
                    isHeader = false;
                    continue;
                }

                dataRow[currentColumnNum % DefineParameter.FIELD_COLUMN] = d;
                currentColumnNum++;
                if (currentColumnNum % DefineParameter.FIELD_COLUMN == 0)
                {
                    fieldData.Add(dataRow);

                    dataRow = viewModel.FieldData.NewRow();
                }
            }

            EventArgs eventArgs = new EventArgs();
            eventArgs.FieldData = new List<DataRow>(fieldData);
            Utility.OnDataCreated(eventArgs);
        }

        private void ProgressCallback(Int32 progress)
        {
            progressBar.Value = progress;
        }

        async private void Button_py_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                if (_opend)
                {
                    //停止処理
                    EnableButton(false);

                    if (_process != null)
                    {
                        _process.Close();
                    }
                    _opend = false;
                    textBox.Text = "開始";
                }
                else
                {
                    //起動処理
                    EnableButton(false);
                    textBox.Text = "停止";
                    Progress<Int32> progress = new Progress<Int32>(ProgressCallback);
                    _cts = new CancellationTokenSource();
                    await OpenAsync(progress, _cts.Token, _viewModel);
                }
            }
            catch (Exception ex)
            {
                textBox.Text = ex.Message + Environment.NewLine
                    + "Source:" + ex.Source + Environment.NewLine
                    + "StackTrace:" + ex.StackTrace + Environment.NewLine
                    + "Target:" + ex.TargetSite;
            }
            finally
            {
                progressBar.Value = 0;
                _cts = null;
                EnableButton(true);
            }
        }

        private void EnableButton(Boolean enable)
        {
            button_py.IsEnabled = enable;
            textBox.IsEnabled = enable;
            button_cancel.IsEnabled = true;
        }

        private void Button_cancel_click(object sender, RoutedEventArgs e)
        {
            if (_cts != null)
            {
                button_cancel.IsEnabled = false;
                _cts.Cancel();
            }
        }


        delegate void AddChartPointDelegate(EventArgs e);

        private void AddDataRow(EventArgs e)
        {
            _viewModel.FieldData.Rows.Clear();
            foreach (DataRow dataRow in e.FieldData)
            {
                _viewModel.FieldData.Rows.Add(dataRow);
            }
        }

        private void RowCreated(object sender, EventArgs e)
        {
            try
            {
                Dispatcher.Invoke(new AddChartPointDelegate(AddDataRow), e);
            }
            catch (Exception)
            {
            }
        }
    }

    class ViewModel : INotifyPropertyChanged
    {
        public event PropertyChangedEventHandler PropertyChanged;

        private void OnPropertyChanged(String propertyName)
        {
            if (PropertyChanged != null)
            {
                PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
            }
        }
        public ViewModel()
        {
            FieldData = new DataTable();
            for (Int32 i = 0; i < DefineParameter.FIELD_COLUMN; i++)
            {
                FieldData.Columns.Add(i.ToString());
            }
        }

        DataTable _fieldData;
        public DataTable FieldData
        {
            get
            {
                return _fieldData;
            }
            set
            {
                if (_fieldData != value)
                {
                    _fieldData = value;
                    OnPropertyChanged("FieldData");
                }
            }
        }

        Boolean _isTrain;
        public Boolean IsTrain
        {
            get
            {
                return _isTrain;
            }
            set
            {
                if (_isTrain != value)
                {
                    _isTrain = value;
                    OnPropertyChanged("IsTrain");
                }
            }
        }

        Boolean _isTest;
        public Boolean IsTest
        {
            get
            {
                return _isTest;
            }
            set
            {
                if (_isTest != value)
                {
                    _isTest = value;
                    OnPropertyChanged("IsTest");
                }
            }
        }

        public String LogFilePath
        {
            get;
            set;
        }
    }

    static class DefineParameter
    {
        public const Int32 FIELD_ROW = 15;
        public const Int32 FIELD_COLUMN = 8;

        public const String COMANND_FIELD_DATA = "FIELD_DATA_";
        public const String COMMAND_INITIALIZE = "INITIALIZE_";
        public const String COMMAND_TRAIN = "TRAIN_";
        public const String COMMAND_TEST = "TEST_";
        public const String COMMAND_SHUTDOWN = "SHUTDOWN_";

        public const String STATUS_COMPLETE = "COMPLETE";
        public const String STATUS_START = "START";
        public const String STATUS_STOP = "STOP";
    }
}






/* appconfig*/
/*
<? xml version="1.0" encoding="utf-8" ?>
<configuration>
  <startup>
    <supportedRuntime version = "v4.0" sku=".NETFramework,Version=v4.5.2" />
  </startup>
  <appSettings>
    <add key = "PYTHON EXE" value="C:\Anaconda3\python.exe" />
    <add key = "PYTHON APP" value="Resources\Ape-X_v2\debug_module.py" />
  </appSettings>
</configuration>
*/





/* main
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

    ld = load(4)
    tData, vData = ld.getAllData()

    parser = argparse.ArgumentParser()

    parser.add_argument('--num_actors', type=int, default=3, help='number of Actors')

    parser.add_argument('--env_name', type=str, default='himawari-v0', help='_')

    parser.add_argument('--train', type=int, default=1, help='train mode or test mode')

    parser.add_argument('--test_gui', type=int, default=0, help='decide whether you use GUI or not in test mode')

    parser.add_argument('--load', type=int, default=0, help='loading saved network')

    parser.add_argument('--network_path', type=str, default=0, help='used in loading and saving (default: \'Output\saved_networks/<env_name>\')')

    #parser.add_argument('--replay_memory_size', type=int, default=2000000, help='replay memory size')
    parser.add_argument('--replay_memory_size', type=int, default=500000, help='replay memory size')
    
    #parser.add_argument('--initial_memory_size', type=int, default=20000, help='Learner waits until replay memory stores this number of transition')
    parser.add_argument('--initial_memory_size', type=int, default=5000, help='Learner waits until replay memory stores this number of transition')
    
    #parser.add_argument('--num_episodes', type=int, default=10000, help='number of episodes each agent plays')
    parser.add_argument('--num_episodes', type=int, default=2000, help='number of episodes each agent plays')

    #parser.add_argument('--frame_width', type=int, default=84, help='width of input frames')
    parser.add_argument('--frame_width', type=int, default=14, help='width of input frames')

    #parser.add_argument('--frame_height', type=int, default=84, help='height of input frames')
    parser.add_argument('--frame_height', type=int, default=7, help='height of input frames')

    #parser.add_argument('--state_length', type=int, default=4, help='number of input frames')
    parser.add_argument('--state_length', type=int, default=1, help='number of input frames')

    #multi step bootstrapが無効になるのと同じ?
    #parser.add_argument('--n_step', type=int, default=3, help='n step bootstrap target')
    parser.add_argument('--n_step', type=int, default=1, help='n step bootstrap target')

    parser.add_argument('--gamma', type=float, default=0.99, help='discount factor')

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
        print('Train complete!')
    #else:

        from test_agt import Agent
        # データのロード

        # 環境の作成 & resetも行われる
        # 環境の作成
        bi = bias()
        env = bi.make(tData, vData, args.env_name)

        print('create test env')
        # 指定のディレクトリにビデオを保存する環境のラップクラス
        # force=True：以前のモニタファイルを自動的にクリア
        # env = envi.wrappers.Monitor(env, args.network_path, force=True)

        sess = tf.InteractiveSession()

        agent = Agent(args, sess, tData, vData)

        print('create test agt')

        t = 0

        total_reward = 0

        for episode in range(100):

            terminal = False
            # 実装する 
            observation = env.reset(True)
            last_observation = observation
            #for _ in range(random.randint(1, agent.no_op_steps)):

            #    last_observation = observation

            #    rand_act = random.randint(0,4)
            #    observation, _, _, _ = env.step(rand_act)    #ランダムに変更
                #observation, _, _, _ = env.step(0)  # Do nothing → 時間で変化するわけではないため不要

            state = agent.get_initial_state(observation, last_observation)

            with open(args.network_path + '_evaluation.txt','a') as f:
                f.write('---------start---------' + '\n')
                f.write('episode:' + str(episode) + ',initialState:' + str(state) + '\n')

            while not terminal:

                last_observation = observation

                action = agent.get_action_at_test(state)

                observation, reward, terminal, _ = env.step(action)

                with open(args.network_path + '_evaluation.txt','a') as f:
                    f.write('episode:' + str(episode) + ',steps:' + str(t) + ',selected_action:' + str(action) + ',reward:' + str(reward) + ',state' + str(state) + '\n')


                env.render(episode,t,args.network_path + '_evaluation.txt',0)

                processed_observation = agent.preprocess(observation, last_observation)

                state = np.append(state, processed_observation, axis=0)
                #state =np.append(state[1:, :, :], processed_observation, axis=0)

                total_reward += reward

                t += 1


            with open(args.network_path + '_evaluation.txt','a') as f:
                f.write('episode:' + str(episode) + ',steps:' + str(t) + ',total_reward:' + str(total_reward) + '\n')
                f.write('---------finish---------' + '\n')

            with open(args.network_path + '_evaluationSummary.txt','a') as f:
                f.write('episode:' + str(episode) + ',steps:' + str(t) + ',total_reward:' + str(total_reward) + '\n')
            
            text = 'EPISODE: {0:6d} / STEPS: {1:5d} / EPSILON: {2:.5f} / TOTAL_REWARD: {3:3.0f}'.format(

                episode + 1, t, agent.test_epsilon, total_reward)

            print(text)

            total_reward = 0

            t = 0

# main EOF
*/







/* loadData*/
/*
class load:
    def __init__(self,version):
        #全体に対して正規化してる(1024じゃなくて、取得した値の最大値)
        self.width = 15
        self.height = 8
        self.channel = 6
        
        if version == 4:
            npx1 = np.loadtxt('Input\\v4\\1.csv',delimiter=",")
            npx2 = np.loadtxt('Input\\v4\\2.csv',delimiter=",")
            npx3 = np.loadtxt('Input\\v4\\3.csv',delimiter=",")
            npx4 = np.loadtxt('Input\\v4\\4.csv',delimiter=",")
            npx_test = np.loadtxt('Input\\v4\\5.csv',delimiter=",")
        elif version == 3:
            npx1 = np.loadtxt('Input\\v3\\1.csv',delimiter=",")
            npx2 = np.loadtxt('Input\\v3\\2.csv',delimiter=",")
            npx3 = np.loadtxt('Input\\v3\\3.csv',delimiter=",")
            npx4 = np.loadtxt('Input\\v3\\4.csv',delimiter=",")
            npx_test = np.loadtxt('Input\\v3\\5.csv',delimiter=",")
        elif version == 2:
            npx1 = np.loadtxt('Resources\\Ape-X_v2\\v4\\1.csv',delimiter=",")
            npx2 = np.loadtxt('Resources\\Ape-X_v2\\v4\\2.csv',delimiter=",")
            npx3 = np.loadtxt('Resources\\Ape-X_v2\\v4\\1.csv',delimiter=",")
            npx4 = np.loadtxt('Resources\\Ape-X_v2\\v4\\1.csv',delimiter=",")
            npx_test = np.loadtxt('Resources\\Ape-X_v2\\v4\\t.csv',delimiter=",")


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

*/



/***
 * #!/usr/bin/env python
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

        self.network_path = args.network_path


        # 環境の作成
        dummy = bias()
        self.env = dummy.make(tData, vData, args.env_name)

        print('create env')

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

        print('process actor' + str(self.num) + 'build m net start')
        self.s, self.q_values, q_network = self.build_network()
        print('process actor' + str(self.num) + 'build m net comp')


        self.q_network_weights = self.bubble_sort_parameters(q_network.trainable_weights)


        print('process actor' + str(self.num) + 'build t net start')
        self.st, self.target_q_values, target_network = self.build_network()
        print('process actor' + str(self.num) + 'build t net comp')
        self.target_network_weights = self.bubble_sort_parameters(target_network.trainable_weights)



        self.a, self.y, self.q, self.error = self.td_error_op()

        print('process actor' + str(self.num) + '1')

        learner_params = self.param_queue.get()

        shapes = self.get_params_shape(learner_params)

        print('process actor' + str(self.num) + '2')

        self.ph_list = [tf.placeholder(tf.float32, shape=shapes[i]) for i in range(len(shapes))]

        self.target_ph_list = [tf.placeholder(tf.float32, shape=shapes[i]) for i in range(len(shapes))]

        self.obtain_q_parameters = [self.q_network_weights[i].assign(self.ph_list[i]) for i in range(len(self.q_network_weights))]

        self.obtain_target_parameters = [self.target_network_weights[i].assign(self.target_ph_list[i]) for i in range(len(self.target_network_weights))]


        print('process actor' + str(self.num) + '3')
        self.sess = sess



        self.sess.run(tf.global_variables_initializer())

        print('process actor' + str(self.num) + '4')

        self.sess.run([self.obtain_q_parameters,self.obtain_target_parameters],

                      feed_dict=self.create_feed_dict(learner_params))

        print('process actor' + str(self.num) + '5')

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
        l_input = Input(shape=(12,)) 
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
        return processed_observation[2:] #np.reshape(processed_observation, (1,processed_observation[2:]))        #return np.reshape(processed_observation, (1, self.frame_width, self.frame_height))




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
        eps_per_render = round(self.num_episodes/100,0)
        print('process actor' + str(self.num) + 'start')
        for i in range(self.num_episodes):

            terminal = False

            observation = self.env.reset()
            last_observation = observation
            #for _ in range(random.randint(1, self.no_op_steps)):

            #    last_observation = observation

            #    rand_act = random.randint(0,4)
                #sel_act_vec = np.zeros(5)
                #sel_act_vec[rand_act] = 1
             #   observation, _, _, _ = self.env.step(rand_act)    #ランダムに変更
                #observation, _, _, _ = self.env.step(0)  # Do nothing

            state = self.get_initial_state(observation, last_observation)

            start = time.time()

            steps = 0
            while not terminal:

                last_observation = observation

                action, q = self.get_action_and_q(state)

                #デバッグ用(マルチスレッド上では動かないかもしれない)
                if i % eps_per_render == 0:
                    self.env.render(i,steps, self.network_path + '_act_' + str(self.num) + '_train.txt' ,self.num)
                #print('process:' + str(self.num) +  ' epi:' + str(i) + str(observation))
                #def render(self,episode, step, filePath='', number=0):

                observation, reward_ori, terminal, _ = self.env.step(action)
                steps += 1
                reward = np.sign(reward_ori)
                
                # 必須ではないため一旦削除
                # self.env.render(mode='rgb_array')

                processed_observation = self.preprocess(observation, last_observation)

                #?????
                next_state = processed_observation #np.append(state, processed_observation, axis=0)
                #next_state = np.append(state[1:, :, :], processed_observation, axis=0)

                self.buffer.append((state, action, reward, next_state, terminal, q))

                self.R = round((self.R + reward * self.gamma_n) / self.gamma,3)

                # n-step transition
                # n-stepが有効になっているかをチェックする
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
*/




