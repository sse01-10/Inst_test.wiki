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


(1)8スライド目
　　　⇒　カレンダーが見づらいので、一部切り取りの方が良いかも。
　
(2)13スライド
　　　⇒　必修科目と選択科目の一覧があった方が良いかも。
　　　　　#スマートエスイーでは、どんなことが学べるのか？

(3)全体
　　　⇒　文字が多い印象を受けたので、スライドを分割して絵を増やした
　　　　　方が見やすいと思います。

期間はきっちりとられているものの、、、、それ以外が。。

Overtureに戻ってくることが目標
インタビュー資料をひっぱってくる
□画像リスト
病院
(経緯)会社と個人
普段の生活→入院生活わかるる用に
□参考サイト・□ホワイトボード、壁なし(監獄とか)
□NNの層構成・□優秀な人の会議と、子供からお年寄りの絵、登校
□配線がすっきりした図
□BB→シールド基板はんだ付け
□モータ変えた
□有線→無線化


using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Diagnostics;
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
using System.Configuration;
using System.IO;

/// <summary>
/// System.ConfigurationManagerを参照に追加すること
/// </summary>

namespace Como.UserControl.Monitor
{
    /// <summary>
    /// Monitor.xaml の相互作用ロジック
    /// </summary>
    public partial class Monitor : System.Windows.Controls.UserControl
    {
        /// <summary>
        /// </summary>
        String PYTHON_EXE = ConfigurationManager.AppSettings["PYTHON EXE"];

        /// <summary>
        /// </summary>
        /// <add key="PYTHON REVERSI APP" value="Resources\Reversi\ReversiLearning.py" />
        String PYTHON_APP = ConfigurationManager.AppSettings["PYTHON REVERSI APP"];

        // Python用
        Process _process = new Process();
        StreamReader _reader;
        StreamWriter _writer;
        Boolean _opend = false;

        const Int32 FIELD_X = 15;
        const Int32 FIELD_Y = 8;

        ViewModel _viewModel = new ViewModel();
        //ObservableCollection<GridRow> _girdMonitor = new ObservableCollection<GridRow>();
        MainModel _mainModel;

        Random _random = new Random(5);
        public Monitor()
        {
            InitializeComponent();
            _mainModel = new MainModel(_viewModel);
            this.DataContext = _viewModel;
        }

        async private void button1_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                await Step();
            }
            catch
            { }

        }

        private void button2_Click(object sender, RoutedEventArgs e)
        {

            // Pythonが起動していなければエラー
            if (!_opend)
            {
                _viewModel.InfoText1 = "Pythonが起動していません。";
                return;
            }

            try
            {
                // ボタン操作を固定する
                //EnableButton(false);

                // 強化学習メイン処理
                _viewModel.InfoText1 = "強化学習開始";
                button2.Content = "学習中";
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
                    GridRow rR = (GridRow)filed.SelectedItem;
                    //_mainModel.ReversiFiledClick(rR.INDEX, cell.Column.Header.ToString());
                }
                else
                {
                    //セルじゃない
                    //_viewModel.InfoText1 = "セルじゃないところを押したよ";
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

        Task Step()
        {
            return Task.Run(() =>
            {
                _viewModel.GridField[0]._20 = "〇";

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
                    while (true)
                    {
                        result = _reader.ReadLine();

                        if (result != null)
                        {
                            Console.WriteLine(result);
                            if (result.Equals(MainModel.ZERO_RECEIVE_EXE_START))
                            {
                                _writer.WriteLine("test_start");
                                _writer.Flush();
                                result = _reader.ReadLine();
                                break;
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
            public string _a;
            public string _b;
            public string _c;
            public string _d;
            public string _e;
            public string _f;
            public string _g;
            public string _h;

            public string _0
            {
                get
                {
                    return _a;
                }
                set
                {
                    _a = value;
                    OnPropertyChanged("_10");
                }
            }
            public string _10
            {
                get
                {
                    return _b;
                }
                set
                {
                    _b = value;
                    OnPropertyChanged("_10");
                }
            }
            public string _20
            {
                get
                {
                    return _c;
                }
                set
                {
                    _c = value;
                    OnPropertyChanged("_20");
                }
            }
            public string _30
            {
                get
                {
                    return _d;
                }
                set
                {
                    _d = value;
                    OnPropertyChanged("_30");
                }

            }
            public string _40
            {
                get
                {
                    return _e;
                }
                set
                {
                    _e = value;
                    OnPropertyChanged("_40");
                }
            }
            public string _50
            {
                get
                {
                    return _f;
                }
                set
                {
                    _f = value;
                    OnPropertyChanged("_50");
                }

            }
            public string _60
            {
                get
                {
                    return _g;
                }
                set
                {
                    _g = value;
                    OnPropertyChanged("_60");
                }
            }
            public string _70
            {
                get
                {
                    return _h;
                }
                set
                {
                    _h = value;
                    OnPropertyChanged("_70");
                }
            }

            public string _80
            {
                get
                {
                    return _h;
                }
                set
                {
                    _h = value;
                    OnPropertyChanged("_80");
                }
            }

            public string _90
            {
                get
                {
                    return _h;
                }
                set
                {
                    _h = value;
                    OnPropertyChanged("_90");
                }
            }

            public string _100
            {
                get
                {
                    return _h;
                }
                set
                {
                    _h = value;
                    OnPropertyChanged("_100");
                }
            }

            public string _110
            {
                get
                {
                    return _h;
                }
                set
                {
                    _h = value;
                    OnPropertyChanged("_110");
                }
            }

            public string _120
            {
                get
                {
                    return _h;
                }
                set
                {
                    _h = value;
                    OnPropertyChanged("_120");
                }
            }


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
                _70 = INVALID_POS;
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
                    OnPropertyChanged("A");
                }
            }
        }

        public class ViewModel : INotifyPropertyChanged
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
                InfoText1 = "初期化したよ";
                InfoText2 = "初期化したよ";

                GridField = new ObservableCollection<GridRow>();
                BindingOperations.EnableCollectionSynchronization(this.GridField, new object());
                GridField.Add(new GridRow(1));

                RowSize = 5;
                ColumnSize = 4;
            }

            public Boolean IsSlowly
            {
                get;
                set;
            }

            String _infoText1;
            public String InfoText1
            {
                get
                {
                    return _infoText1;
                }

                set
                {
                    _infoText1 = value;
                    OnPropertyChanged("InfoText1");
                }
            }

            String _infoText2;
            public String InfoText2
            {
                get
                {
                    return _infoText2;
                }

                set
                {
                    _infoText2 = value;
                    OnPropertyChanged("InfoText2");
                }
            }

            String _infoText3;
            public String InfoText3
            {
                get
                {
                    return _infoText3;
                }

                set
                {
                    _infoText3 = value;
                    OnPropertyChanged("InfoText3");
                }
            }

            public Int32 RowSize
            {
                get;
                set;
            }

            public Int32 ColumnSize
            {
                get;
                set;
            }

            ObservableCollection<GridRow> _filed;
            public ObservableCollection<GridRow> GridField
            {
                get
                {
                    return _filed;
                }

                set
                {
                    _filed = value;
                    OnPropertyChanged("GridField");
                }
            }
        }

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
        }

        public class MainModel
        {
            FieldModel _fieldModel = new FieldModel();
            bool _isFiledLook = false;
            bool _isStart = false;

            // 強化学習用
            StreamReader _reader = null;
            StreamWriter _writer = null;


            // 強化学習の定数　1手打つのに先読みする数　論文では1600
            const int ZERO_TRAIALS = 500;

            // 強化学習の定数　セルフプレイ時に次の1手をランダムに選択する確率
            const double ZERO_THRESHOLD = 0.2;

            // 強化学習の定数　次の1手を試行回数に応じてランダムに選択する閾値(手番)
            const int ZERO_TIMES_THRESHOLD = 5;

            // 強化学習の定数　全てが終わるまでにセルフプレイする回数　論文では4900000
            const int ZERO_GAME_MAX = 1000;

            // 強化学習の定数　1回パラメータ更新するまでにセルフプレイする回数　論文では25000
            const int ZERO_SELF_PLAY = 5;

            // 強化学習の定数　パラメータ更新用に使用するセルフプレイログを過去何回分を母数とするか　論文では500000
            const int ZERO_DENOMINATOR = 100;

            // 強化学習の定数　パラメータ更新用にランダム抽出するセルフプレイログの数　論文では2048
            const int ZERO_SAMPLES = 1;

            // 強化学習の定数　評価対戦をするまでにセルフプレイモデルのパラメータ更新を行う回数　論文では1000
            const int ZERP_UPDATE_THRESHOLD = 1;

            // 強化学習の定数　評価対戦(パラメータ更新済みセルフプレイモデルVS過去最強モデル)する回数　論文では400
            const int ZERO_EVALUATIONS = 5;

            // 強化学習の定数　評価対戦で最強モデルを更新するための勝率
            const double ZERO_EVALUATION_RATO = 0.55;

            // 強化学習Python呼び出し用定数　セルフプレイモデルのパラメータ更新実行
            public const string ZERO_CALL_LEARNING = "LEARNING";

            // 強化学習Python呼び出し用定数　セルフプレイモデルの推論実行
            public const string ZERO_CALL_PREDICT = "PREDICT";

            // 強化学習Python呼び出し用定数　最強モデルの次の一手予測実行
            public const string ZERO_CALL_PREDICT_S = "S_PREDICT";

            // 強化学習Python呼び出し用定数　セルフプレイモデルの次の一手予測実行
            public const string ZERO_CALL_PREDICT_P = "predictP";

            // 強化学習Python呼び出し用定数　セルフプレイモデルの勝率予測実行
            public const string ZERO_CALL_PREDICT_V = "predictV";

            // 強化学習Python呼び出し用定数　最強モデルの次の一手予測実行
            public const string ZERO_CALL_PREDICT_SP = "S_predictP";

            // 強化学習Python呼び出し用定数　最強モデルの勝率予測実行
            public const string ZERO_CALL_PREDICT_SV = "S_predictV";

            // 強化学習Python呼び出し用定数　最強モデルをセルフプレイモデルで上書きする
            public const string ZERO_CALL_UPDATE_MODEL = "UPDATE_MODEL";

            // 強化学習Python呼び出し用定数　セルフプレイモデルを最強モデルで上書きする(学習前に戻す)
            public const string ZERO_CALL_DOWNGRADE_MODEL = "DOWNGRADE_MODEL";

            // 強化学習Python呼び出し用定数　最強モデルを保存する
            public const string ZERO_CALL_SAVE_MODEL = "SAVE_MODEL";

            // 強化学習Python返答用定数　Python起動
            public const string ZERO_RECEIVE_EXE_START = "EXE START";

            // 強化学習Python返答用定数　パラメータ更新完了
            public const string ZERO_RECEIVE_LEARNING_END = "LEARNING END";

            // 強化学習Python返答用定数　最強モデルの更新完了
            public const string ZERO_RECEIVE_UPDATE_MODEL_END = "UPDATE_MODEL END";

            // 強化学習Python返答用定数　セルフプレイモデルの巻き戻し更新完了
            public const string ZERO_RECEIVE_DOWNGRADE_MODEL_END = "DOWNGRADE_MODEL END";

            // 強化学習Python返答用定数　最強モデルの保存完了
            public const string ZERO_RECEIVE_SAVE_MODEL_END = "SAVE_MODEL END";

            // 強化学習　MTCS温度パラメータ
            public const int C_PUCT = 5;

            public MainModel(ViewModel viewModel)
            {
                _fieldModel.ResetField(viewModel);
            }

            /// <summary>
            /// 強化学習のメイン処理
            /// </summary>
            async public void ReinforcementLearningProc(ViewModel viewModel, StreamReader reader, StreamWriter writer)
            {
                await ReinforcementLearningAsync(viewModel, reader, writer);
            }

            Task ReinforcementLearningAsync(ViewModel viewModel, StreamReader reader, StreamWriter writer)
            {
                return Task.Run(() =>
                {
                    // 全体ループ 論文では490万回セルフプレイする
                    int wGames = 1; // セルフプレイした回数
                    int wUpdates = 0; // パラメータ更新した回数

                    // メイン処理
                    while (wGames < ZERO_GAME_MAX)
                    {

                        // セルフプレイ部
                        for (int i = 0; i < ZERO_SELF_PLAY; ++i)
                        {
                            Console.WriteLine("トータルセルフプレイ：" + wGames + "回目");
                            viewModel.InfoText3 = "セルフプレイ中" + " トータルセルフプレイ:" + wGames;

                            // 盤面初期化
                            Reset(viewModel);

                            // 1回セルフプレイする
                            SelfPlayProc(viewModel, reader, writer);

                            ++wGames;
                        }
                        // パラメータ更新部
                        viewModel.InfoText3 = "パラメータ更新中" + " トータルセルフプレイ:" + wGames;
                        //ParameterUpdate(MEMORY_DIR, reader, writer);
                        ++wUpdates;

                        if (wUpdates >= ZERP_UPDATE_THRESHOLD)
                        {
                            wUpdates = 0;
                            viewModel.InfoText3 = "評価対戦中" + " トータルセルフプレイ:" + wGames;
                            // 新パラメータ評価部
                            int wWinCount = 0;
                            for (int i = 0; i < ZERO_EVALUATIONS; ++i)
                            {
                                // 評価対戦する
                                wWinCount += EvaluationProc(viewModel, i, reader, writer);
                            }

                            double wRato = (double)wWinCount / ZERO_EVALUATIONS;
                            if (wRato > ZERO_EVALUATION_RATO)
                            {
                                // 最強モデルを更新する
                                ModelUpdate(reader, writer);
                            }
                            else
                            {
                                // セルフプレイモデルを元に戻す
                                ModelDowngrade(reader, writer);
                            }
                        }
                    }
                    viewModel.InfoText3 = "強化学習終了" + " トータルセルフプレイ:" + wGames;
                    SaveModel(reader, writer);
                });
            }


            public void Reset(ViewModel viewModel)
            {
                //盤面初期化
                _fieldModel.ResetField(viewModel);
            }

            public void SelfPlayProc(ViewModel viewModel, StreamReader reader, StreamWriter writer)
            {
                _reader = reader;
                _writer = writer;

                //プレイヤー作成
                //SetPlayerModel(viewModel);

                //盤面初期化
                Reset(viewModel);

                //メモリー初期化
                viewModel._memory = new Memory();

                //対戦開始
                while (true)
                {
                    // ポリシーを引き継ぐ必要はないので初期化
                    viewModel._memory._policies = new double[65];

                    //石を置く
                    Select(viewModel);

                    //メモリー保持
                    _memories.Add(ReversiUtil.DeepClone(viewModel._memory));

                    //判定
                    if (ReversiUtil.IsFinishGame(viewModel, _IsPassB, _IsPassW))
                    {
                        break;
                    }

                    if (viewModel.IsSlowly)
                    {
                        System.Threading.Thread.Sleep(100);
                    }
                }

                //対戦終了
                viewModel.InfoText1 = "ゲーム終了";
            }
        }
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
                //viewModel._memory._policies.Add(64, 1.0);
                viewModel._memory._policies[64] = 1.0;
                Pass(viewModel);
            }
        }
    }
}



///
///XAML
///
/*
 * <UserControl x:Class="UserControl.Monitor.Monitor"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:local="clr-namespace:UserControl.Monitor"
             mc:Ignorable="d" Width="600.824" Height="600.471">
    <Grid>
        <DataGrid 
            Margin="10,0,0,65" 
            x:Name="filed"
            HorizontalScrollBarVisibility="Disabled"
            VerticalScrollBarVisibility="Disabled"
            CanUserResizeRows="False"
            IsReadOnly="True"
            VerticalAlignment="Bottom"
            HorizontalAlignment="Left"
            CanUserReorderColumns="False"
            CanUserSortColumns="False"
            AutoGeneratingColumn="reversi_filed_AutoGeneratingColumn"
            HeadersVisibility="All"
            Width="450"
            Height="440" 
            MinHeight="380"
            FontSize="25" 
            ColumnWidth="50"
            ItemsSource="{Binding GridField}"
            MouseDoubleClick="reversi_filed_MouseDoubleClick">
            <DataGrid.Resources>
                <!-- 選択中セルのテキスト色（フォーカスがあるとき） -->
                <SolidColorBrush x:Key="{x:Static SystemColors.HighlightTextBrushKey}"
                    Color="Black" />
                <!-- 選択中セルの塗りつぶし色（フォーカスがあるとき） -->
                <SolidColorBrush x:Key="{x:Static SystemColors.HighlightBrushKey}"
                    Color="White" />
            </DataGrid.Resources>
            <DataGrid.RowHeaderStyle>
                <Style TargetType="{x:Type DataGridRowHeader}">
                    <Setter Property="Content" Value="{Binding INDEX}" />
                </Style>
            </DataGrid.RowHeaderStyle>

            <DataGrid.ColumnHeaderStyle>
                <Style TargetType="DataGridColumnHeader">
                    <Setter Property="HorizontalContentAlignment" Value="Center"/>
                </Style>
            </DataGrid.ColumnHeaderStyle>
        </DataGrid>
        <Button x:Name="button1" Content="Step1" HorizontalAlignment="Left" Margin="193,3,0,0" VerticalAlignment="Top" Width="75" Click="button1_Click"/>
        <Button x:Name="button2" Content="Step2" HorizontalAlignment="Left" Margin="273,0,0,0" VerticalAlignment="Top" Width="75" Click="button2_Click"/>
        <Label x:Name="info_label1" Content="{Binding InfoText1}" HorizontalAlignment="Left" Height="25" Margin="10,10,0,0" VerticalAlignment="Top" Width="196"/>
        <Label x:Name="info_label2" Content="{Binding InfoText2}" HorizontalAlignment="Left" Margin="130,64,0,0" VerticalAlignment="Top" Width="76" Height="26"/>
        <Label x:Name="info_label3" Content="{Binding InfoText3}" HorizontalAlignment="Left" Height="24" Margin="260,11,-61,0" VerticalAlignment="Top" Width="200"/>

    </Grid>
</UserControl>
*/


///
///
///
/*
 * 
DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
TEMP_WEIGHTS_FILE_NAME = DIRECTORY_NAME + 'temp_model.h5'

MODEL_FILE_NAME = DIRECTORY_NAME + 'model.h5'
TEMP_MODEL_FILE_NAME = DIRECTORY_NAME + 'temp_model.h5'

STRINGEST_MODEL_FILE = 'strongest_weights.hdf5'

MODEL_IMAGE_FILE_NAME = DIRECTORY_NAME + 'modelImage.svg'

TIMER_FILE_NAME = DIRECTORY_NAME + 'PythonTimer.csv'

# アプリからの受信
RECEIVE_LEARNING = 'LEARNING'
RECEIVE_PREDICT = 'PREDICT'
RECEIVE_PREDICT_P = 'predictP'
RECEIVE_PREDICT_V = 'predictV'
RECEIVE_STRONGEST_PREDICT = 'S_PREDICT'
RECEIVE_STRONGEST_PREDICT_P = 'S_predictP'
RECEIVE_STRONGEST_PREDICT_V = 'S_predictV'
RECEIVE_UPDATE_MODEL = 'UPDATE_MODEL'
RECEIVE_DOWNGRADE_MODEL = 'DOWNGRADE_MODEL'
RECEIVE_SAVE_MODEL = 'SAVE_MODEL'

# アプリへの返信
START_EXE = 'EXE START'
END_LEARN = 'LEARNING END'
END_UPDATE_MODEL = 'UPDATE_MODEL END'
END_DOWNGRADE_MODEL = 'DOWNGRADE_MODEL END'
END_SAVE_MODEL = 'SAVE_MODEL END'

# 過去最強ネットワーク
strongestDualNet = DualNet()
# 対戦用ネットワーク
selfPlayDualNet = DualNet()

#既存モデルがあれば読み込む
if(os.path.exists(MODEL_FILE_NAME)):
    strongestDualNet.loadModel(MODEL_FILE_NAME)
    selfPlayDualNet.loadModel(MODEL_FILE_NAME)
    print('LOAD FIRST MODEL',flush=True)

# C#へPythonの立ち上がりを知らせる
print(START_EXE,flush=True)

# 推論時間出力用文字列　学習開始時に、ファイル出力する
timerStr = ''

# アプリ()からの入力を受け付ける
while(True):
    inputList = get_input()

    if(inputList[0] == RECEIVE_LEARNING):
        #学習
        output_time(timerStr)
        timerStr = ''

        selfPlayDualNet.learn(inputList[1],inputList[2],inputList[3], MODEL_FILE_NAME)
        print('dummy',flush=True)
        print(END_LEARN,flush=True)

    elif(inputList[0] == RECEIVE_PREDICT):
        # 推論
        t1 = time.time()
        results = selfPlayDualNet.predict(inputList)
        t2 = time.time()

        elapsed_time = t2-t1
        timerStr += (format(elapsed_time) + ',')

        selfPlayDualNet.return_results(results)

    elif(inputList[0] == RECEIVE_SAVE_MODEL):
        tdatetime = dt.now()
        tstr = tdatetime.strftime('%Y%m%d%H%M%S')
        name = DIRECTORY_NAME + tstr + STRINGEST_MODEL_FILE
        strongestDualNet.saveModel(name)

        print('dummy',flush=True)
        print(END_SAVE_MODEL,flush=True)
    else:
        print('call:'+inputList[0] ,flush=True)

        */
