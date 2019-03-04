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



using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Configuration;
using System.Diagnostics;
using System.IO;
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

namespace himawariSys.HimawariSystem
{
    /// <summary>
    /// ViewHimawariSystem.xaml の相互作用ロジック
    /// </summary>
    public partial class ViewHimawariSystem : UserControl
    {
        String PYTHON_EXE = ConfigurationManager.AppSettings["PYTHON EXE"];
        String PYTHON_APP = ConfigurationManager.AppSettings["PYTHON APP"];

        Process _process = new Process();
        StreamReader _reader;
        StreamWriter _writer;
        Boolean _opend = false;

        const Int32 FIELD_X = 15;
        const Int32 FIELD_Y = 8;

        ViewModel _viewModel = new ViewModel();
        MainModel _mainModel;

        Random _random = new Random(5);
        public ViewHimawariSystem()
        {
            InitializeComponent();
            _mainModel = new MainModel(_viewModel);
            this.DataContext = _viewModel;
        }

        async private void button1_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                await Start();

            }
            catch (Exception ex)
            {
                _viewModel.InfoText1 = ex.Message + Environment.NewLine
                    + "Source:" + ex.Source + Environment.NewLine
                    + "StackTrace:" + ex.StackTrace + Environment.NewLine
                    + "Target:" + ex.TargetSite;
            }

        }

        private void button2_Click(object sender, RoutedEventArgs e)
        {


            if (!_opend)
            {
                _viewModel.InfoText1 = "起動していません。";
                return;
            }

            try
            {
                _viewModel.InfoText1 = "start task";
                button_start.Content = "continue";
                _mainModel.ReinforcementLearningProc(_viewModel, _reader, _writer);


            }
            finally
            {
            }


        }

        private void reversi_filed_MouseDoubleClick(object sender, MouseButtonEventArgs e)
        {
            var elem = e.MouseDevice.DirectlyOver as FrameworkElement;
            if (elem != null)
            {
                DataGridCell cell = elem.Parent as DataGridCell;

                if (cell != null)
                {
                    GridRow rR = (GridRow)field.SelectedItem;

                }
                else
                {


                }
            }
        }

        private void reversi_filed_AutoGeneratingColumn(object sender, DataGridAutoGeneratingColumnEventArgs e)
        {
            if (e.PropertyName == "INDEX")
            {
                e.Cancel = true;
            }
        }

        Task Start()
        {
            return Task.Run(() =>
            {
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

                System.Threading.Thread.Sleep(1000);

                try
                {
                    String result = "";
                    while (true)
                    {
                        result = _reader.ReadLine();

                        if (result != null)
                        {
                            Console.WriteLine(result);
                            if (result.Equals(MainModel.ZERO_RECEIVE_EXE_START))
                            {
                                //_writer.WriteLine("test_start");
                                //_writer.Flush();
                                _viewModel.InfoText1 = "initialize completed";
                                //result = _reader.ReadLine();
                                break;
                            }
                        }
                        else
                        {
                            throw new Exception();
                        }
                    }
                }
                catch (Exception ex)
                {
                    if (_process != null)
                    {
                        _process.Close();
                    }

                    _opend = false;

                    //throw ex;
                }

            });
        }

    }

}


using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace himawariSys.HimawariSystem
{
    public class MainModel
    {
        FieldModel _fieldModel = new FieldModel();
        bool _isFiledLook = false;
        bool _isStart = false;
        Random _random = new Random(1);

        StreamReader _reader = null;
        StreamWriter _writer = null;

        const int ZERO_TRAIALS = 500;


        const double ZERO_THRESHOLD = 0.2;


        const int ZERO_TIMES_THRESHOLD = 5;


        const int ZERO_TIME_MAX = 1000;


        const int ZERO_SELF_PLAY = 5;


        const int ZERO_DENOMINATOR = 100;


        const int ZERO_SAMPLES = 1;


        const int ZERP_UPDATE_THRESHOLD = 1;


        const int ZERO_EVALUATIONS = 5;


        const double ZERO_EVALUATION_RATO = 0.55;


        public const string ZERO_CALL_LEARNING = "LEARNING";


        public const string ZERO_CALL_PREDICT = "PREDICT";


        public const string ZERO_CALL_PREDICT_S = "S_PREDICT";


        public const string ZERO_CALL_PREDICT_P = "predictP";


        public const string ZERO_CALL_PREDICT_V = "predictV";


        public const string ZERO_CALL_PREDICT_SP = "S_predictP";


        public const string ZERO_CALL_PREDICT_SV = "S_predictV";


        public const string ZERO_CALL_UPDATE_MODEL = "UPDATE_MODEL";


        public const string ZERO_CALL_DOWNGRADE_MODEL = "DOWNGRADE_MODEL";


        public const string ZERO_CALL_SAVE_MODEL = "SAVE_MODEL";


        public const string ZERO_RECEIVE_EXE_START = "EXE START";


        public const string ZERO_RECEIVE_LEARNING_END = "LEARNING END";


        public const string ZERO_RECEIVE_UPDATE_MODEL_END = "UPDATE_MODEL END";


        public const string ZERO_RECEIVE_DOWNGRADE_MODEL_END = "DOWNGRADE_MODEL END";


        public const string ZERO_RECEIVE_SAVE_MODEL_END = "SAVE_MODEL END";
        public const string R_TRAIN_COMPLETE = "TRAIN COMPLETE";
        public const string W_TRAIN_START = "TRAIN START";

        public const int C_PUCT = 5;

        public MainModel(ViewModel viewModel)
        {
            _fieldModel.ResetField(viewModel, CreateDebugList(true));
        }

        private List<List<String>> CreateDebugList(Boolean isRandom = false)
        {
            List<List<String>> debugList = new List<List<String>>();

            for (Int32 row = 0; row <= 7; row++)
            {
                List<String> debugRow = new List<String>();
                for (Int32 column = 0; column <= 14; column++)
                {
                    if (isRandom)
                    {
                        debugRow.Add(_random.Next(100).ToString());
                    }
                    else
                    {
                        debugRow.Add((row * column).ToString());
                    }
                }

                debugList.Add(new List<String>(debugRow));
            }

            return debugList;
        }


        private String Call(StreamReader reader, StreamWriter writer, string callMessage, string returnMessage)
        {
            writer.WriteLine(callMessage);
            writer.Flush();

            // 更新完了メッセージの取得
            string wResult = "";

            while (!wResult.Contains(returnMessage))
            {
                wResult = reader.ReadLine();
                if (wResult == null)
                {
                    wResult = "";
                }

                Console.WriteLine(wResult);
            }

            return wResult;
        }

        async public void ReinforcementLearningProc(ViewModel viewModel, StreamReader reader, StreamWriter writer)
        {
            await ReinforcementLearningAsync(viewModel, reader, writer);
        }

        public const string W_UPDATE_COMPLETE = "UPDATE_COMPLETE";
        public const string R_UPDATED = "UPDATED";

        Task ReinforcementLearningAsync(ViewModel viewModel, StreamReader reader, StreamWriter writer)
        {
            return Task.Run(() =>
            {
                int wTimes = 1;
                int wUpdates = 0;

                Call(reader, writer, W_TRAIN_START, R_TRAIN_COMPLETE);
                Console.WriteLine("training complete");

                while (wTimes < 100)
                {
                    Reset(viewModel);

                    for (int i = 0; i < 10; ++i)
                    {
                        Console.WriteLine("total：" + wTimes + "回目");
                        //viewModel.InfoText3 = "" + "  :" + wTimes;

                        //モニタアップデート待ち (select random)
                        String retWord = Call(reader, writer, W_UPDATE_COMPLETE, R_UPDATED);

                        Int32 currentSegment = 0;
                        Int32 rowIndex = 0, columnIndex = 0;
                        foreach (String info in retWord.Split(','))
                        {
                            if (currentSegment == 1)
                            {
                                rowIndex = Convert.ToInt32(info);
                                viewModel.InfoText2 = info;
                            }
                            else if (currentSegment == 2)
                            {
                                columnIndex = Convert.ToInt32(info);
                                viewModel.InfoText3 = info;
                            }

                            currentSegment++;
                        }

                        _fieldModel.UpdateField(viewModel, rowIndex, columnIndex);

                        if (viewModel.IsSlowly)
                        {
                            System.Threading.Thread.Sleep(400);
                        }

                        //SelfPlayProc(viewModel, reader, writer);

                        ++wTimes;

                        viewModel.InfoText3 = "update param" + " total:" + wTimes;
                    }



                    ++wUpdates;
                    /*
                    if (wUpdates >= ZERP_UPDATE_THRESHOLD)
                    {
                        wUpdates = 0;
                        viewModel.InfoText3 = "評価対戦中" + " トータルセルフプレイ:" + wTimes;

                        int wWinCount = 0;
                        for (int i = 0; i < ZERO_EVALUATIONS; ++i)
                        {

                            wWinCount += EvaluationProc(viewModel, i, reader, writer);
                        }

                        double wRato = (double)wWinCount / ZERO_EVALUATIONS;
                        if (wRato > ZERO_EVALUATION_RATO)
                        {

                            ModelUpdate(reader, writer);
                        }
                        else
                        {

                            ModelDowngrade(reader, writer);
                        }
                    }
                    */
                }

                Call(reader, writer, "FINISH", "OK");

                //viewModel.InfoText3 = "end" + " total:" + wTimes;
                //SaveModel(reader, writer);
            });
        }


        public void Reset(ViewModel viewModel)
        {
            _fieldModel.ResetField(viewModel, CreateDebugList(true));
        }
        /*

        private void Select(ViewModel viewModel)
        {
            CellPoint wCellPoint = new CellPoint(0, "A");
            if (_reversiFiledModel.TurnUser == UserType.BLACK)
            {
                _IsPassB = false;
                viewModel._memory.SetFieldInfo(UserType.BLACK, viewModel.ReversiFiled);
                wCellPoint = _player1.SelectPoint(UserType.BLACK, viewModel.ReversiFiled, viewModel._memory);
            }
            else
            {
                _IsPassW = false;
                viewModel._memory.SetFieldInfo(UserType.WHITE, viewModel.ReversiFiled);
                wCellPoint = _player2.SelectPoint(UserType.WHITE, viewModel.ReversiFiled, viewModel._memory);
            }

            if (wCellPoint != null)
            {
                _reversiFiledModel.exec(wCellPoint.ROW, wCellPoint.COL, viewModel);
            }
            else
            {

                viewModel._memory._policies[64] = 1.0;
                Pass(viewModel);
            }
            */
    }
}



using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace himawariSys.HimawariSystem
{
    public class GridRow : INotifyPropertyChanged
    {
        const String CURRENT_POS = "〇";
        const String GOAL_POS = "G";
        const String START_POS = "S";
        const String INVALID_POS = "　";
        public event PropertyChangedEventHandler PropertyChanged;
        private void OnPropertyChanged(string propertyName)
        {
            if (PropertyChanged != null)
            {
                PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
            }
        }

        public int _index;
        public string _column0;
        public string _column10;
        public string _column20;
        public string _column30;
        public string _column40;
        public string _column50;
        public string _column60;
        public string _column70;
        public string _column80;
        public string _column90;
        public string _column100;
        public string _column110;
        public string _column120;
        public string _column130;
        public string _column140;

        public string _0
        {
            get
            {
                return _column0;
            }
            set
            {
                _column0 = value;
                OnPropertyChanged("_0");
            }
        }
        public string _10
        {
            get
            {
                return _column10;
            }
            set
            {
                _column10 = value;
                OnPropertyChanged("_10");
            }
        }
        public string _20
        {
            get
            {
                return _column20;
            }
            set
            {
                _column20 = value;
                OnPropertyChanged("_20");
            }
        }
        public string _30
        {
            get
            {
                return _column30;
            }
            set
            {
                _column30 = value;
                OnPropertyChanged("_30");
            }

        }
        public string _40
        {
            get
            {
                return _column40;
            }
            set
            {
                _column40 = value;
                OnPropertyChanged("_40");
            }
        }
        public string _50
        {
            get
            {
                return _column50;
            }
            set
            {
                _column50 = value;
                OnPropertyChanged("_50");
            }

        }
        public string _60
        {
            get
            {
                return _column60;
            }
            set
            {
                _column60 = value;
                OnPropertyChanged("_60");
            }
        }

        public string _70
        {
            get
            {
                return _column70;
            }
            set
            {
                _column70 = value;
                OnPropertyChanged("_70");
            }
        }

        public string _80
        {
            get
            {
                return _column80;
            }
            set
            {
                _column80 = value;
                OnPropertyChanged("_80");
            }
        }

        public string _90
        {
            get
            {
                return _column90;
            }
            set
            {
                _column90 = value;
                OnPropertyChanged("_90");
            }
        }

        public string _100
        {
            get
            {
                return _column100;
            }
            set
            {
                _column100 = value;
                OnPropertyChanged("_100");
            }
        }

        public string _110
        {
            get
            {
                return _column110;
            }
            set
            {
                _column110 = value;
                OnPropertyChanged("_110");
            }
        }

        public string _120
        {
            get
            {
                return _column120;
            }
            set
            {
                _column120 = value;
                OnPropertyChanged("_120");
            }
        }

        public string _130
        {
            get
            {
                return _column130;
            }
            set
            {
                _column130 = value;
                OnPropertyChanged("_130");
            }
        }

        public string _140
        {
            get
            {
                return _column140;
            }
            set
            {
                _column140 = value;
                OnPropertyChanged("_140");
            }
        }

        /// <summary>
        /// DataGrid Listがある場合
        /// </summary>
        /// <param name="columnParameter"></param>
        public GridRow(Int32 index, List<String> columnParameter)
        {
            if (columnParameter.Count != 15)
            {
                return;
            }

            INDEX = index;

            _0 = columnParameter[0];
            _10 = columnParameter[1];
            _20 = columnParameter[2];
            _30 = columnParameter[3];
            _40 = columnParameter[4];
            _50 = columnParameter[5];
            _60 = columnParameter[6];
            _70 = columnParameter[7];
            _80 = columnParameter[8];
            _90 = columnParameter[9];
            _100 = columnParameter[10];
            _110 = columnParameter[11];
            _120 = columnParameter[12];
            _130 = columnParameter[13];
            _140 = columnParameter[14];
        }

        /// <summary>
        /// Randomで生成する場合
        /// </summary>
        /// <param name="index"></param>
        public GridRow(Int32 index)
        {
            INDEX = index;
            _0 = INVALID_POS;
            _10 = INVALID_POS;
            _20 = INVALID_POS;
            _30 = INVALID_POS;
            _40 = INVALID_POS;
            _50 = INVALID_POS;
            _60 = INVALID_POS;
            _70 = INVALID_POS;
            _80 = INVALID_POS;
            _90 = INVALID_POS;
            _100 = INVALID_POS;
            _110 = INVALID_POS;
            _120 = INVALID_POS;
            _130 = INVALID_POS;
            _140 = INVALID_POS;
        }


        public GridRow Clone()
        {
            return (GridRow)MemberwiseClone();
        }

        public int INDEX
        {
            get
            {
                return _index;
            }
            set
            {
                _index = value;
                OnPropertyChanged("INDEX");
            }
        }

        public void SetColumnValue(Int32 column, String valueUpdate)
        {
            switch (column)
            {
                case 0:
                    _0 = valueUpdate;
                    break;

                case 1:
                    _10 = valueUpdate;
                    break;

                case 2:
                    _20 = valueUpdate;
                    break;

                case 3:
                    _30 = valueUpdate;
                    break;

                case 4:
                    _40 = valueUpdate;
                    break;

                case 5:
                    _50 = valueUpdate;
                    break;

                case 6:
                    _60 = valueUpdate;
                    break;

                case 7:
                    _70 = valueUpdate;
                    break;

                case 8:
                    _80 = valueUpdate;
                    break;

                case 9:
                    _90 = valueUpdate;
                    break;

                case 10:
                    _100 = valueUpdate;
                    break;

                case 11:
                    _110 = valueUpdate;
                    break;

                case 12:
                    _120 = valueUpdate;
                    break;

                case 13:
                    _130 = valueUpdate;
                    break;

                case 14:
                    _140 = valueUpdate;
                    break;
            }
        }
    }
}


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace himawariSys.HimawariSystem
{
    public class FieldModel
    {
        public void ResetField(ViewModel viewModel)
        {
            viewModel.GridField.Clear();

            for (Int32 rows = 0; rows < viewModel.RowSize; rows++)
            {
                viewModel.GridField.Add(new GridRow(rows));
            }
        }

        /// <summary>
        /// dataGrid listがある場合
        /// </summary>
        /// <param name="viewModel"></param>
        /// <param name="field"></param>
        public void ResetField(ViewModel viewModel, List<List<String>> field)
        {
            viewModel.GridField.Clear();

            Int32 rowIndex = 0;
            foreach (List<String> row in field)
            {
                viewModel.GridField.Add(new GridRow(rowIndex, row));
                rowIndex++;
            }
        }

        public void UpdateField(ViewModel viewModel, Int32 row, Int32 column)
        {
            if (viewModel.GridField.Count <= row || 15 <= column)
            {
                return;
            }

            foreach (GridRow gridRow in viewModel.GridField)
            {
                if (gridRow.INDEX == row)
                {
                    //前回値を引き継いでいくのがベスト
                    //このままだと全部C
                    gridRow.SetColumnValue(column, "C");
                }
            }
        }
    }
}


/*xaml*/
 * <UserControl x:Class="himawariSys.HimawariSystem.ViewHimawariSystem"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:local="clr-namespace:himawariSys.HimawariSystem"
             mc:Ignorable="d" 
            Width="720.824" Height="700.471">
    <Grid>

        <DataGrid
            Margin = "10,200,10,10"
            x:Name="field"
            HorizontalScrollBarVisibility="Disabled"
            VerticalScrollBarVisibility="Disabled"
            CanUserResizeRows="False"
            IsReadOnly="True"
            CanUserReorderColumns="False"
            CanUserSortColumns="False"
            AutoGeneratingColumn="reversi_filed_AutoGeneratingColumn"
            HeadersVisibility="All" 
            MinHeight="380"
            FontSize="25" 
            ColumnWidth="45"
            ItemsSource="{Binding GridField}"
            MouseDoubleClick="reversi_filed_MouseDoubleClick">
            <DataGrid.Resources>
                <!-- 選択中セルのテキスト色（フォーカスがあるとき） -->
                <SolidColorBrush x:Key="{x:Static SystemColors.HighlightTextBrushKey}"
                    Color="Black" />
                <!-- 選択中セルの塗りつぶし色（フォーカスがあるとき） -->
                <SolidColorBrush x:Key="{x:Static SystemColors.HighlightBrushKey}"
                    Color="White" />

                <Style TargetType = "DataGridCell" >
                    < Style.Triggers >
                        < DataTrigger Binding="{Binding GridField}" Value="C">
                            <Setter Property = "Background"  Value="#FFA2EE92" />
                        </DataTrigger>
                    </Style.Triggers>

                </Style>


            </DataGrid.Resources>

            <DataGrid.RowHeaderStyle>
                <Style TargetType = "{x:Type DataGridRowHeader}" >
                    < Setter Property="Content" Value="{Binding INDEX}" />
                </Style>
            </DataGrid.RowHeaderStyle>

            <DataGrid.ColumnHeaderStyle>
                <Style TargetType = "DataGridColumnHeader" >
                    < Setter Property="HorizontalContentAlignment" Value="Center"/>
                </Style>
            </DataGrid.ColumnHeaderStyle>
        </DataGrid>
        <Button x:Name="button_initialize" Content="Initialize" HorizontalAlignment="Left" Margin="215,11,0,0" VerticalAlignment="Top" Width="75" Click="button1_Click"/>
        <Button x:Name="button_start" Content="Start" HorizontalAlignment="Left" Margin="215,41,0,0" VerticalAlignment="Top" Width="75" Click="button2_Click"/>
        <Label x:Name="info_label1" Content="{Binding InfoText1}" HorizontalAlignment="Left" Height="25" Margin="10,10,0,0" VerticalAlignment="Top" Width="200"/>
        <Label x:Name="info_label2" Content="{Binding InfoText2}" HorizontalAlignment="Left" Margin="10,70,0,0" VerticalAlignment="Top" Width="200" Height="25"/>
        <Label x:Name="info_label3" Content="{Binding InfoText3}" HorizontalAlignment="Left" Height="25" Margin="10,40,0,0" VerticalAlignment="Top" Width="200"/>
        <CheckBox x:Name="checkBox" Content="IsSlowly" HorizontalAlignment="Left" Margin="317,11,0,0" VerticalAlignment="Top" IsChecked="{Binding IsSlowly}"/>

    </Grid>
</UserControl>













//python

    
# coding: utf-8

import random
import time
from PIL import Image
import os
import sys
import random
import numpy as np
import matplotlib.pyplot as plt

START_EXE = 'EXE START'
R_UPDATED = 'UPDATED'
W_UPDATE_COMPLETE = 'UPDATE_COMPLETE'
R_TRAIN_COMPLETE = 'TRAIN COMPLETE'
W_TRAIN_START = 'TRAIN START'
W_FINISH = 'FINISH'
R_OK = 'OK'

class bias(object):
    def __init__(self):
        self.width = 15
        self.height =8
        self.channel = 12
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
# データ読み込み
# 当初の想定データ
# npx212 = np.loadtxt('MNIST\\20190212_train.csv',delimiter=",")
# npx213 = np.loadtxt('MNIST\\20190213_train.csv',delimiter=",")
# npx214 = np.loadtxt('MNIST\\20190214_train.csv',delimiter=",")
# npx215 = np.loadtxt('MNIST\\20190215_train.csv',delimiter=",")

# 平均化前+正規化
npx218 = np.loadtxt('v2\\20190218_t.csv',delimiter=",")
        npx219 = np.loadtxt('v2\\20190219_t.csv',delimiter=",")
        npx220 = np.loadtxt('v2\\20190220_t.csv',delimiter=",") #90度
        npx222 = np.loadtxt('v2\\20190222_t.csv',delimiter=",")
        npx223 = np.loadtxt('v2\\20190223_t.csv',delimiter=",")
        npx226 = np.loadtxt('v2\\20190226_t.csv',delimiter=",") #オレンジ
        npx225_test = np.loadtxt('v2\\20190225_t.csv',delimiter=",")
        #平均化前、角度90（変更）
        #npx220 = np.loadtxt('MNIST\\20190220_train.csv',delimiter=",")

        npx = []
# npx.extend(npx212)
# npx.extend(npx213)
# npx.extend(npx214)
# npx.extend(npx215)
npx.extend(npx218)
        npx.extend(npx219)
        npx.extend(npx220)
        npx.extend(npx222)
        npx.extend(npx223)
        npx.extend(npx226)

        self.maze_list = np.reshape(npx,[-1, self.width, self.height, self.channel])

        self.test_list = np.reshape(npx225_test,[-1, self.width, self.height, self.channel])

        self.limit_pos_H_x = 15
        self.limit_pos_L_x = 0
        self.limit_pos_H_y = 8
        self.limit_pos_L_y = 0

        self.movable_vec = [[1,0],[-1,0],[0,1],[0,-1]] 

    def reset(self, isTest = False):
        if isTest == True:
            self.test_list = self.maze_list[random.randint(0, len(self.maze_list[0]) - 1)]
        else:
            self.maze_current = self.maze_list[random.randint(0, len(self.maze_list[0]) - 1)]
# x,y,ch0~4

        self.currentX = random.randint(0, self.width-1)
        self.currentY = random.randint(0,self.height-1)
        # ch0~4
        self.currentTarget = []
self.currentState = []
self.currentState.append(self.currentX)
        self.currentState.append(self.currentY)
        
        for i in self.maze_current[self.currentX, self.currentY]:
            self.currentState.append(i)
        self.display_list = self.maze_current


    def display(self, point= None):
        disp = []
tmpMax = 0.0
        self.currentMax = 0.0
        for y in range(self.height):
            x_list = []
            for x in range(self.width):
                x_list.append(self.maze_current[x, y, 5])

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
                a = self.maze_current[x, y, self.channel - 1]
                if self.maze_current[x, y, self.channel - 1] > self.threshold:
                    x_list.append([x, y])
            self.currentTarget.extend(x_list)
    

        disp[self.currentY][self.currentX] = 0.0

        #for line in disp:
        #    print ("\t" + "%3s " * len(line) % tuple(line))

    def show(self):
         print("x: {}, y: {},".format(self.currentX, self.currentY))


    def is_completed(self):
        if self.currentState[self.channel + 1] > self.threshold:
            is_completed = True
        else:
            is_completed = False

        return is_completed


    def get_reward(self):
        reward = -0.01

        if self.is_overRanges():
            reward = -1000
        elif self.is_completed():
            reward = 1000

        return reward

    def is_overRanges(self):
        is_overRange = False

        if self.currentX > self.limit_pos_H_x or self.currentX<self.limit_pos_L_x:
            is_overRange = True
        elif self.currentY> self.limit_pos_H_y or self.currentY<self.limit_pos_L_y:
            is_overRange = True

        return is_overRange



    def is_overRange(self, state):
        is_overRange = False

        if state[0] > self.limit_pos_H_x or state[0] < self.limit_pos_L_x:
            is_overRange = True
        elif state[1] > self.limit_pos_H_y or state[1] < self.limit_pos_L_y:
            is_overRange = True

        return is_overRange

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
            if (0 <= x<self.width and 
                0 <= y<self.height): 
                #extend?
                movable = []
                movable.extend([x, y])
                movable.extend(self.maze_current[x, y])
                movables.append(movable)
              
        if len(movables) != 0: 
            return movables 
        else: 
            return None

    def get_target(self):
        return self.currentTarget


DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'

from keras.models import Sequential
from keras.layers import Dense, Activation, Flatten
from keras.optimizers import Adam, RMSprop
from collections import deque
from keras import backend as K
from keras.callbacks import EarlyStopping
from keras import metrics

class DQN :
    def __init__(self):
        self.memory = deque(maxlen=100000) 
        self.epsilon = 1.0
        self.e_decay = 0.9999#0.9999 # epsilon decay rate
        self.e_min = 0.01 # minimum rate of epsilon
    
        model = Sequential()
        model.add(Dense(64, input_shape=(2,11), activation='tanh'))
        model.add(Flatten())
        model.add(Dense(64, activation='tanh'))
        model.add(Dense(64, activation='relu'))
        model.add(Dense(1, activation='linear'))
        model.compile(loss="mse", optimizer=RMSprop(lr=0.001), metrics=[metrics.categorical_crossentropy, metrics.mae, metrics.categorical_accuracy])
        self.model = model
        self.early_stopping = EarlyStopping(monitor = 'val_loss', patience = 3, verbose = 1)
        self.model.summary()
#In [104] not use
    # model for neural network(import MAZE)
    def build_model(self):
        model = Sequential()
        model.add(Dense(128, input_shape= (2,4), activation='tanh'))
        model.add(Flatten())
        model.add(Dense(128, activation= 'tanh'))
        model.add(Dense(128, activation= 'tanh'))
        model.add(Dense(1, activation= 'linear'))
        model.compile(loss="mse", optimizer=RMSprop(lr= self.learning_rate))

        early_stopping = EarlyStopping(monitor = 'val_loss', patience = 3, verbose = 1)
        model_checpoint = ModelCheckpoint(
                            filepath = MODEL_FILE_NAME,
                            monitor = 'val_loss',
                            verbose = 0,
                            save_best_only = True,
                            save_weights_only = False,
                            mode = 'auto')

        return model

    def choice_action(self, state, actionable):
        if self.epsilon >= random.random():
            return random.choice(actionable)
        else:
            return self.choice_best_action(state, actionable)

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


    def choice_best_action(self, state, actionables):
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

    def removeInvalidStateForTrain(self, state):
        #教師データと位置x,y情報を外す
        if len(state) == 6:
            tmpState = np.array(state)
            tmpState.pop(-1)
            return tmpState

        validData = []
        validData.extend(state[2:])
        validData.pop(-1)

        return validData

    def remember_memory(self, state, action, reward, next_state, next_movables, is_completed):
        self.memory.append((state, action, reward, next_state, next_movables, is_completed))

    def replay_experience(self, batch_size):
        batch_size = min(batch_size, len(self.memory))
        minibatch = random.sample(self.memory, batch_size)
        Xarr = []
Yarr = []
        for i in range(batch_size):
            # state(1,5) , next_state(1,5), reward(1,1), next_actionables(5?,0~4) or (0~4,5?), is_completed(1)
            state, action, reward, next_state, next_movables, is_completed = minibatch[i]

            state = self.removeInvalidStateForTrain(state)

            action = self.removeInvalidStateForTrain(action)

            next_state = self.removeInvalidStateForTrain(next_state)

            input_action = [state, action]
            if is_completed:
                target = reward
            else:
                next_rewards = []

                for ii in next_movables:
                    ii = self.removeInvalidStateForTrain(ii)
                    
                    np_next_s_a = np.array([[next_state, ii]])
                    next_rewards.append(self.model.predict(np_next_s_a))
                # target(X,1)
                #q_value = Q_s_a + self.alpha * ( r_s_a +  self.gamma * mQ_s_a - Q_s_a)
                target = reward + 0.9 * np.amax(np.array(next_rewards))

            Xarr.append(input_action)
            Yarr.append(target)

        np_X = np.array(Xarr)
        np_Y = np.array([Yarr]).T

self.model.fit(np_X, np_Y, epochs= 1, verbose= 1, callbacks = [self.early_stopping])
        if self.epsilon > self.e_min:
            self.epsilon *= self.e_decay

    def unison_shuffled_copies3(a, b, c):
        p = np.random.permutation(len(a))
        return a[p], b[p], c[p]


#start
dqn = DQN()

episodes = 100

times = 200

env = bias()

for e in range(episodes):
    env.reset()
    state = env.get_state()
    env.display()
    targets = env.get_target()
    print("target")
    print(targets)
    score = 0
    for time in range(times):
        movables = env.get_actions(state)
        action = dqn.choice_action(state, movables)
        is_completed = env.is_completed()
        reward = env.get_reward()
        score = score + reward
        next_state = action
        env.set_state(next_state)
        next_movables = env.get_actions(next_state)
        dqn.remember_memory(state, action, reward, next_state, next_movables, is_completed)
        if is_completed or time == (times - 1):
            #print("")
            if e % 100 == 0:
                print("episode: {}, score: {}, time {}".format(e, score, time))
            break
        state = next_state

    dqn.replay_experience(32)


print(START_EXE, flush= True)

def get_input():
    inputStr = input()
    mList = inputStr.split(',')
    return mList

while True:

    inputList = get_input()

    if inputList[0] == W_TRAIN_START:
        print("start")
        break


print(R_TRAIN_COMPLETE, flush= True)



    # 検証
def test_sequence():
    movables = env.get_actions(stateT)
    stateT = env.get_state()
    next_stateT = dqn.choice_best_action(stateT, movables)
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

    targets = env.get_target()
    for times in range(100):
        movables = env.get_actions(stateT)
        stateT = env.get_state()
        action = dqn.choice_best_action(stateT, movables)
        reward = env.get_reward()
        scoreT = scoreT + reward
        env.set_state(action)
        stateT = action

        inputList = get_input()

        if inputList[0] == W_UPDATE_COMPLETE:
            data = R_UPDATED
            data += ','
            data += str(stateT[1])
            data += ','
            data += str(stateT[0])
            print(data, flush= True)

        #print("current X: {0} \t Y: {1}".format(stateT[0], stateT[1]))
        #print("current step: {0} \t score: {1}\n".format(steps, scoreT))
        #env.display()
        #test_sequence()
        if env.is_completed():
            #print("current X: {0} \t Y: {1}\t time: {2}".format(stateT[0], stateT[1],times))
            break

    print("current X: {0} \t Y: {1}\t time: {2}".format(stateT[0], stateT[1], times))







