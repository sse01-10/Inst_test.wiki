
//参照の追加（System.configuration)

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

namespace WpfApp1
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

        async private void Button_start_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                textBox.Text = "";

                Progress<Int32> progress = new Progress<Int32>(ProgressCallback);
                _cts = new CancellationTokenSource();
                //await StartTask(progress);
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
            }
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

                String path = Directory.GetCurrentDirectory();
                path = path + @"\Resources\testModule_2.py";
                processStartInfo.Arguments = path;//PYTHON_APP;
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


/*
 * APP.config
 *
 * 

 <? xml version="1.0" encoding="utf-8"?>
<configuration>
  <startup>
    <supportedRuntime version = "v4.0" sku=".NETFramework,Version=v4.5.2" />
  </startup>
  <appSettings>
    <add key = "PYTHON EXE" value="C:\Anaconda3\python.exe" />
    <add key = "PYTHON APP" value="Resources\testModule_2.py" />
    <add key = "ClientSettingsProvider.ServiceUri" value="" />
  </appSettings>
  <system.web>
    <membership defaultProvider = "ClientAuthenticationMembershipProvider" >
      < providers >
        < add name="ClientAuthenticationMembershipProvider" type="System.Web.ClientServices.Providers.ClientFormsAuthenticationMembershipProvider, System.Web.Extensions, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35" serviceUri="" />
      </providers>
    </membership>
    <roleManager defaultProvider = "ClientRoleProvider" enabled="true">
      <providers>
        <add name = "ClientRoleProvider" type="System.Web.ClientServices.Providers.ClientRoleProvider, System.Web.Extensions, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35" serviceUri="" cacheTimeout="86400" />
      </providers>
    </roleManager>
  </system.web>
</configuration>
*/

/* MainWindow.xaml
 * 
 * 
 * 
<Window x:Class="WpfApp1.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:WpfApp1"
        mc:Ignorable="d"
        Title="MainWindow" Height="508" Width="800">
    <Grid>
        <Button x:Name="button_cancel" Content="Cancel" HorizontalAlignment="Left" Margin="176,82,0,0" VerticalAlignment="Top" Width="75" Click="Button_cancel_click" Height="24"/>
        <Button x:Name="button_py" Content="Start" HorizontalAlignment="Left" Margin="96,82,0,0" VerticalAlignment="Top" Width="75" Click="Button_py_Click" Height="24"/>
        <ProgressBar x:Name="progressBar" HorizontalAlignment="Left" Height="20" Margin="10,139,0,0" VerticalAlignment="Top" Width="241"/>
        <TextBox x:Name="textBox" HorizontalAlignment="Left" Height="23" Margin="10,111,0,0" TextWrapping="Wrap" Text="" VerticalAlignment="Top" Width="241"/>
        <DataGrid x:Name="field" HorizontalAlignment="Left" Height="457" Margin="256,10,0,0" VerticalAlignment="Top" Width="526" ItemsSource="{Binding Path=FieldData, Mode=OneTime, UpdateSourceTrigger=PropertyChanged}" MinColumnWidth="30"/>
        <CheckBox x:Name="checkBox_train" Content="A1" HorizontalAlignment="Left" Margin="38,19,0,0" VerticalAlignment="Top" IsChecked="{Binding Path=IsTrain}"/>
        <CheckBox x:Name="checkBox_test" Content="A2" HorizontalAlignment="Left" Margin="38,39,0,0" VerticalAlignment="Top" IsChecked="{Binding Path=IsTest}"/>

    </Grid>
</Window>
*/



/* Utility.cs
 * 
 * 
 * 
 * using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace WpfApp1
{
    class Utility
    {
        public static event EventHandler<EventArgs> dataCreated;

        public static void OnDataCreated(EventArgs e)
        {
            EventHandler<EventArgs> DataCreated = dataCreated;
            if (DataCreated != null)
            {
                DataCreated(null, e);
            }
        }
    }
}
*/


/*EventArgs.cs
 * 
 * 
 * 
 * using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace WpfApp1
{
class EventArgs
{
    public List<DataRow> FieldData
    {
        get;
        set;
    }

    public enum EVENT_TYPE
    {
        ADD = 0,
        CLEAR
    }

    public EVENT_TYPE EventType
    {
        get;
        set;
    }

}
}
*/



/* testmodule
* 
#!/usr/bin/env python

# -*- coding: utf-8 -*-
import sys
import random

class test(object):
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
    self.renderData = []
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



def render(self,episode, step, filePath='', number=0):
    np.set_printoptions(threshold=np.inf,suppress=True)

    self.renderData = np.array([['#','#','#','#','#','#','#','#'],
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
        self.renderData[int(lista[0]),int(lista[1])] = 'o'

    listb = []
    for listb in self.history:
        self.renderData[int(listb[0]),int(listb[1])] = listb[2]

    self.renderData[int(self.currentState[0]),int(self.currentState[1])] = 'x'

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
        #ret += '['
        ret += ', '.join(['{}'.format(xx) for xx in x])
        #ret += ', '.join(['{: s}'.format(xx) for xx in x])
        #ret += ']'
        if i != n:
            ret += '\n'
    #ret += ']'
    return ret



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
        print('out of range old')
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
    if tmpState[0] <= (self.width - 1) and tmpState[0] >= 0 and tmpState[1] <= (self.height - 1) and tmpState[1] >= 0:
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


#bias EOF

import argparse
import os
from loadData import load
import numpy as np

parser = argparse.ArgumentParser()

parser.add_argument('--num_actors', type=int, default=4, help='number of Actors')
parser.add_argument('--env_name', type=str, default='test-v0', help='Environment of')
parser.add_argument('--train', type=int, default=1, help='train mode or test mode')
parser.add_argument('--test_gui', type=int, default=0, help='decide whether you use GUI or not in test mode')
parser.add_argument('--load', type=int, default=0, help='loading saved network')
parser.add_argument('--network_path', type=str, default=0, help='used in loading and saving (default: \'saved_networks/<env_name>\')')
parser.add_argument('--replay_memory_size', type=int, default=2000000, help='replay memory size')
#parser.add_argument('--initial_memory_size', type=int, default=20000,
#help='Learner waits until replay memory stores this number of transition')
parser.add_argument('--initial_memory_size', type=int, default=5000, help='Learner waits until replay memory stores this number of transition')
#parser.add_argument('--num_episodes', type=int, default=10000, help='number of
#episodes each agent plays')
parser.add_argument('--num_episodes', type=int, default=500, help='number of episodes each agent plays')

parser.add_argument('--frame_width', type=int, default=14, help='width of input frames')

parser.add_argument('--frame_height', type=int, default=7, help='height of input frames')
parser.add_argument('--state_length', type=int, default=1, help='number of input frames')
parser.add_argument('--n_step', type=int, default=1, help='n step bootstrap target')
parser.add_argument('--gamma', type=float, default=0.99, help='discount factor')

args = parser.parse_args()
if args.network_path == 0:
args.network_path = 'saved_networks/' + args.env_name

if not args.load:
#assert not os.path.exists('saved_networks/'+args.env_name), 'Saved network
#already exists.'
tmp = 0
while(True):
    if os.path.exists('saved_networks' + str(tmp) + '/' + args.env_name):
        args.network_path = 'saved_networks' + str(tmp) + '/' + args.env_name
    else:
        args.network_path = 'saved_networks' + str(tmp) + '/' + args.env_name
        break
    tmp = tmp + 1


if not os.path.exists(args.network_path):
os.makedirs(args.network_path)


#
#
# main sequence
#
#
def progress(p, l):
sys.stdout.write("\r%d / 100" % (int(p * 100 / (l - 1))))
sys.stdout.flush()

length = 100

for i in range(length):
progress(i, length)

COMANND_FIELD_DATA = "FIELD_DATA_"
COMMAND_INITIALIZE = "INITIALIZE_"
COMMAND_TRAIN = "TRAIN_"
COMMAND_TEST = "TEST_"
COMMAND_SHUTDOWN = "SHUTDOWN_"

STATUS_COMPLETE = "COMPLETE"
STATUS_START = "START"
STATUS_STOP = "STOP"

class myClass():
def __init__(self):
    self.buffer = []
    self.state_length = 1
    self.R = 0
    self.gamma = 0.99
    self.gamma_n = 0.99

    self.repeated_action = 0



def preprocess(self, observation, last_observation):
    #error => comment out
    processed_observation = np.maximum(observation, last_observation)

    #processed_observation =
    #np.uint8(resize(rgb2gray(processed_observation), (self.frame_width,
    #self.frame_height)) * 255)

    #not reshape
    return processed_observation[2:]
    #return np.reshape(processed_observation, (1, self.frame_width,
    #self.frame_height))




def get_action_and_q(self, state):

    action = self.repeated_action

    #q = self.q_values.eval(feed_dict={self.s: [np.float32(state)]},
    #session=self.sess)
    q = random.randint(-1,1)
    action = random.randrange(5)

    self.repeated_action = action

    return action, q




def get_initial_state(self, observation, last_observation):
    #error => comment out
    processed_observation = np.maximum(observation, last_observation)

    #processed_observation =
    #np.uint8(resize(rgb2gray(processed_observation), (self.frame_width,
    #self.frame_height)) * 255)

    state = processed_observation[2:] #[processed_observation for _ in range(self.state_length)]

    #0行目に要素を追加
    return np.stack(state, axis=0)


def get_input(self):
    inputStr = input()
    mList = inputStr.split(',')
    return mList


def main(self):

    while(True):
        inputList = self.get_input()
        if inputList.count == 0:
            continue

        if inputList[0] == COMMAND_TRAIN + STATUS_START:
            ld = load(2)
            tData, vData = ld.getAllData()

            print(tData, flush=True)
            print(vData, flush=True)

            #使い方
            t = test()
            tmp = t.make(tData,vData, "testen")

            act_n = t.make(tData, vData, args.env_name).action_space
            print('act_n:' + str(act_n), flush=True)
            print("make comp", flush=True)

            for p in range(10):

                observation = tmp.reset()
                print('env' + str(p) + ':start', flush=True)
                print(observation)

                if True:
                    for n in range(2):

                        last_observation = observation
                        rand_act = random.randint(0,4)
                        print('sweep' + str(p) + ':selected is:' + str(rand_act), flush=True)
                        observation,r,d, dum = tmp.step(rand_act)
                        print(observation[:2], flush=True)

                    state = self.get_initial_state(observation, last_observation)
                    input_reshape = np.reshape(state,(1,2,6))

                    steps = 0
                    while not d:
                        last_observation = observation
                        action, q = self.get_action_and_q(state)
                        print('sweep:' + str(p) + ', steps:' + str(steps) + ', selected is:' + str(action), flush=True)
                        observation,r,d, dum = tmp.step(action)
                        print(observation[:2], flush=True)
                        steps += 1

                        processed_observation = self.preprocess(observation, last_observation)

                        #next_state = np.append(state[1:, :, :],
                        #processed_observation, axis=0)
                        #単純に後ろに追加される
                        kakou = np.reshape(processed_observation, (1, 2, 6))
                        print('kakou:' + str(kakou), flush=True)

                        #appendと言いつつも上書きしているだけのように見える
                        next_state = np.append(input_reshape[1:, :, :], kakou, axis=0)
                        #next_state = np.append(state,
                        #processed_observation, axis=0)
                        print('next_state:' + str(next_state), flush=True)

                        reward = np.sign(r)

                        self.buffer.append((state, action, reward, next_state, d, q))

                        self.R = round((self.R + reward * self.gamma_n) / self.gamma,3)

                        #eps_per_render = round(10/2,0)
                        #if p % eps_per_render == 0:
                        ret = tmp.render(p,steps,args.network_path + '\_evaluation.txt',0)

                        print(ret, flush=True)

                        if d:
                            print('eps comp', flush=True)
                            if r > 0:
                                print(',sweep' + str(p) + ':s', flush=True)
                            else:
                                print(',sweep' + str(p) + ':f', flush=True)
                            print('_')
                            break


                print('env' + str(p) + ':complete', flush=True)
                print('_')

            print(COMMAND_TRAIN + STATUS_COMPLETE,flush=True)

        elif inputList[0] == COMMAND_SHUTDOWN + STATUS_START:
            return

mycls = myClass()

print(COMMAND_INITIALIZE + STATUS_COMPLETE,flush=True)

mycls.main()

print(COMMAND_SHUTDOWN + STATUS_COMPLETE, flush=True)
*/
