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

namespace UserControl.Monitor
{
    /// <summary>

    /// </summary>
    public partial class Monitor : System.Windows.Controls.UserControl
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
                SetupControl(false);
                await Start();

            }
            catch (Exception ex)
            {
                _viewModel.InfoText1 = ex.Message + Environment.NewLine
                    + "Source:" + ex.Source + Environment.NewLine
                    + "StackTrace:" + ex.StackTrace + Environment.NewLine
                    + "Target:" + ex.TargetSite;
            }
            finally
            {
                SetupControl(true);
            }

        }

        Task DebugAsync()
        {
            return Task.Run(() =>
            {
                ACO debug = new ACO();
                debug.MainExe();
            });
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
                SetupControl(false);
                _viewModel.InfoText1 = "start task";
                button_start.Content = "continue";
                _mainModel.ReinforcementLearningProc(_viewModel, _reader, _writer);


            }
            finally
            {
                SetupControl(true);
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

        private void SetupControl(Boolean isEnabled)
        {
            button_initialize.IsEnabled = isEnabled;
            button_start.IsEnabled = isEnabled;
            field.IsEnabled = isEnabled;
            checkBox.IsEnabled = isEnabled;
            checkBox_aco.IsEnabled = isEnabled;
            checkBox_sgd.IsEnabled = isEnabled;
            checkBox_random.IsEnabled = isEnabled;
        }
    }


    public class MainModel
    {
        FieldModel _fieldModel = new FieldModel();
        bool _isFiledLook = false;
        bool _isStart = false;
        Random _random = new Random(1);
        Record _record = new Record();

        //StreamReader _reader = null;
        //StreamWriter _writer = null;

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
        public const string W_REQUEST_UPDATE = "REQUEST UPDATE";
        public const string R_UPDATE_COMPLETE = "UPDATED";
        public const string W_REQUEST_FIELD = "REQUEST FIELD";
        public const string R_RECIEVE_FIELD = "RECEIVE FIELD";
        public const string W_PROGRAM_TERM = "FINISH";
        public const string R_OK = "OK";
        public const Int32 COLUMN_SIZE = 15;
        public const Int32 ROW_SIZE = 8;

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
            //処理時間測定
            //await TestAsync(viewModel, reader, writer);

            //定常処理
            await ReinforcementLearningAsync(viewModel, reader, writer);
        }

        Task ReinforcementLearningAsync(ViewModel viewModel, StreamReader reader, StreamWriter writer)
        {
            return Task.Run(() =>
            {
                int wTimes = 1;

                Call(reader, writer, W_TRAIN_START, R_TRAIN_COMPLETE);
                Console.WriteLine("complete");

                while (wTimes <= 10)
                {
                    String recvField = Call(reader, writer, W_REQUEST_FIELD, R_RECIEVE_FIELD);
                    //取得したデータをもとに生成
                    Reset(viewModel, recvField);
                    Boolean isComplete = false;
                    for (int i = 0; i < 50; ++i)
                    {
                        Console.WriteLine("total：" + wTimes + "回目");
                        //viewModel.InfoText3 = "" + "  :" + wTimes;

                        //モニタアップデート待ち (select random)
                        String recvPos = Call(reader, writer, W_REQUEST_UPDATE, R_UPDATE_COMPLETE);

                        isComplete = SetCurrentPos(viewModel, recvPos);

                        if(isComplete)
                        {
                            break;
                        }

                        if (viewModel.IsSlowly)
                        {
                            System.Threading.Thread.Sleep(300);
                        }


                    }

                    ++wTimes;

                    viewModel.InfoText3 = "update param" + " total:" + wTimes;

                    if (viewModel.IsCheck)
                    {
                        if(viewModel.IsRandom)
                        {

                        }
                        
                        if(viewModel.IsSGD)
                        {

                        }

                        if(viewModel.IsACO)
                        {

                        }
                    }

                    /*
                    if (wUpdates >= ZERP_UPDATE_THRESHOLD)
                    {
                        wUpdates = 0;
                        viewModel.InfoText3 = "評価" + " :" + wTimes;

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

                Call(reader, writer, W_PROGRAM_TERM, R_OK);

                //viewModel.InfoText3 = "end" + " total:" + wTimes;
                //SaveModel(reader, writer);
            });
        }

        Task TestAsync(ViewModel viewModel, StreamReader reader, StreamWriter writer)
        {
            return Task.Run(() =>
            {
                Stopwatch stopwatch = new Stopwatch();
                List<Double> time = new List<Double>();

                for (Int32 j = 0; j <= 2000; j++)
                {

                    stopwatch.Start();

                    for (Int32 i = 0; i <= 1000; i++)
                    {
                        Call(reader, writer, "TEST PROCESS", "TEST COMPLETE");
                    }

                    stopwatch.Stop();
                    time.Add(stopwatch.ElapsedMilliseconds);
                    stopwatch.Reset();
                }

                String filePath = "time.csv";
                using (StreamWriter logWriter = new StreamWriter(filePath, false, Encoding.GetEncoding("Shift_JIS")))
                {
                    foreach (Double t in time)
                    {
                        logWriter.WriteLine(t.ToString());
                    }
                }
            });
        }



        private Boolean SetCurrentPos(ViewModel viewModel, String recvData)
        {
            Int32 currentIndex = 0;
            Int32 rowIndex, columnIndex = 0;

            foreach (String data in recvData.Split(','))
            {
                if (currentIndex == 1)
                {
                    viewModel.InfoText2 = data;
                    columnIndex = Convert.ToInt32(data);
                }
                else if (currentIndex == 2)
                {
                    viewModel.InfoText3 = data;
                    rowIndex = Convert.ToInt32(data);

                    _fieldModel.UpdateField(viewModel, rowIndex, columnIndex);
                }
                else if(currentIndex == 3)
                {
                    if(data == "Complete")
                    {
                        return true;
                    }
                    else
                    {
                        return false;
                    }
                }

                currentIndex++;
            }

            return false;
        }

        public void Reset(ViewModel viewModel)
        {
            _fieldModel.ResetField(viewModel, CreateDebugList(true));
        }

        public void Reset(ViewModel viewModel, String recvField)
        {
            List<List<String>> field = new List<List<String>>();

            List<String> row;
            Boolean isFirst = true;
            foreach (String data in recvField.Split(','))
            {
                if (isFirst)
                {
                    isFirst = false;
                    continue;
                }

                row = new List<String>();
                for (Int32 currentColum = 0; currentColum < COLUMN_SIZE; currentColum++)
                {
                    row.Add(data);
                }

                field.Add(new List<String>(row));
            }

            _fieldModel.ResetField(viewModel, field);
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
            InfoText1 = "Initialized";
            InfoText2 = "Initialized";

            GridField = new ObservableCollection<GridRow>();
            BindingOperations.EnableCollectionSynchronization(this.GridField, new object());
            GridField.Add(new GridRow(1));

            RowSize = 5;
            ColumnSize = 4;
        }

        private Boolean _isSlowly = false;

        public Boolean IsSlowly
        {
            get
            {
                return _isSlowly;
            }
            set
            {
                if (_isSlowly != value)
                {
                    _isSlowly = value;
                    OnPropertyChanged("IsSlowly");
                }
            }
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

        public Boolean IsCheck
        {
            get
            {
                if (_isSGD || _isACO || _isRandom)
                {
                    return true;
                }
                else
                {
                    return false;
                }
            }
        }

        Boolean _isSGD;
        public Boolean IsSGD
        {
            get
            {
                return _isSGD;
            }
            set
            {
                if (_isSGD != value)
                {
                    _isSGD = value;
                    OnPropertyChanged("IsSGD");
                }
            }
        }

        Boolean _isACO;
        public Boolean IsACO
        {
            get
            {
                return _isACO;
            }
            set
            {
                if (_isACO != value)
                {
                    _isACO = value;
                    OnPropertyChanged("IsACO");
                }
            }
        }

        Boolean _isRandom;
        public Boolean IsRandom
        {
            get
            {
                return _isRandom;
            }
            set
            {
                if (_isRandom != value)
                {
                    _isRandom = value;
                    OnPropertyChanged("IsRandom");
                }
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
            if (viewModel.GridField.Count <= row || MainModel.COLUMN_SIZE <= column)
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

    public class Record
    {
        public Record()
        {
            ResultList = new List<Result>();
        }

        public List<Result> ResultList
        {
            get;
            set;
        }
    }

    public class Result
    {
        public Result(Boolean isRandom, Boolean isSGD, Boolean isACO)
        {
            IsCompRandom = isRandom;
            IsCompACO = isACO;
            IsCompSGD = isSGD;
        }

        public Boolean IsCompRandom
        {
            get;
            set;
        }

        public Boolean IsCompSGD
        {
            get;
            set;
        }

        public Boolean IsCompACO
        {
            get;
            set;
        }

    }

    public partial class ACO
    {
        //https://qiita.com/tanuk1647/items/8977868e08c08af13947
        const Int32 _CRT_SECURE_NO_WARNINGS = 0;

        const Int32 NOA = 10;
        const Int32 ILIMIT = 50;
        const Int32 Q = 3;
        const Double RHO = 0.8;
        const Int32 STEP = 10;
        const Int32 STEP_WIDTH = 15;
        const Int32 STEP_HIGHT = 8;
        const Double EPSILON = 0.1;
        const Int32 SEED = 31;

        Random _random = new Random(SEED);

        public int MainExe()
        {
            List<List<Double>> cost = new List<List<Double>>();
            List<List<Double>> phe = new List<List<Double>>();
            List<List<Int32>> mstep = new List<List<Int32>>();
            List<Int32> itmp = new List<Int32>();
            List<Double> tmp0 = new List<Double>();
            List<Double> tmp1 = new List<Double>();
            List<Double> tmp2 = new List<Double>();
            for (Int32 ii = 0; ii < STEP; ii++)
            {
                itmp.Add(0);
                tmp0.Add(0);
                tmp1.Add(1);
                tmp2.Add(5);
            }

            cost.Add(new List<Double>(tmp1));
            cost.Add(new List<Double>(tmp2));
            phe.Add(new List<Double>(tmp0));
            phe.Add(new List<Double>(tmp0));

            for (Int32 j = 0; j < NOA; j++)
            {
                mstep.Add(new List<Int32>(itmp));
            }
            int i;

            for (i = 0; i < ILIMIT; ++i)
            {

                Console.WriteLine("time=," + i);

                Printp(phe);

                Walk(cost, phe, mstep);

                Update(cost, phe, mstep);
            }

            Console.WriteLine("final=," + i);
            Printp(phe);

            return 0;
        }

        void Update(List<List<Double>> cost, List<List<Double>> phe, List<List<Int32>> mstep)
        {
            int m;
            Double lm;
            double sum_lm = 0;


            for (int i = 0; i < 2; ++i)
            {
                for (int j = 0; j < STEP; ++j)
                {
                    phe[i][j] *= RHO;
                }
            }


            for (m = 0; m < NOA; ++m)
            {

                lm = 0;
                for (int i = 0; i < STEP; ++i)
                {
                    lm += cost[mstep[m][i]][i];
                }

                for (int i = 0; i < STEP; ++i)
                {
                    phe[mstep[m][i]][i] += Q * (1.0 / lm);
                }
                sum_lm += lm;
            }

            Console.WriteLine("Average Distance=" + (sum_lm / NOA).ToString());
        }



        void Walk(List<List<Double>> cost, List<List<Double>> phe, List<List<Int32>> mstep)
        {
            int m;
            int s;

            for (m = 0; m < NOA; ++m)
            {
                for (s = 0; s < STEP; ++s)
                {
                    //ε-greedyによる行動選択* 
                    if ((_random.NextDouble() < EPSILON) || (Math.Abs(phe[0][s] - phe[1][s]) < 1e-9))
                    {
                        mstep[m][s] = Rand01();
                    }
                    else
                    {
                        if (phe[0][s] > phe[1][s]) mstep[m][s] = 0;
                        else mstep[m][s] = 1;
                    }
                }
            }

            Printmstep(mstep);
        }


        void Printmstep(List<List<Int32>> mstep)
        {
            Console.WriteLine("*mstep");
            for (int i = 0; i < NOA; ++i)
            {
                for (int j = 0; j < STEP; ++j)
                {
                    Console.Write(mstep[i][j] + ",");
                }
                Console.WriteLine("");
            }
        }

        void Printp(List<List<Double>> phe)
        {
            Console.WriteLine("*phe");
            for (int i = 0; i < 2; ++i)
            {
                for (int j = 0; j < STEP; ++j)
                {
                    Console.Write(phe[i][j] + ",");
                }
                Console.WriteLine("");
            }
        }

        int Rand01()
        {
            int rnd;
            Double r = _random.NextDouble();

            if (r >= 0.5)
            {
                rnd = 1;
            }
            else
            {
                rnd = 0;
            }

            return rnd;
        }
    }
}

/* xaml
 * 
 * 
 * 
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
            Visibility="Hidden"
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
                    <Style.Triggers >
                        <DataTrigger Binding="{Binding GridField}" Value="C">
                            <Setter Property = "Background"  Value="#FFA2EE92" />
                        </DataTrigger>
                    </Style.Triggers>

                </Style>


            </DataGrid.Resources>

            <DataGrid.RowHeaderStyle>
                <Style TargetType = "{x:Type DataGridRowHeader}" >
                    <Setter Property="Content" Value="{Binding INDEX}" />
                </Style>
            </DataGrid.RowHeaderStyle>

            <DataGrid.ColumnHeaderStyle>
                <Style TargetType = "DataGridColumnHeader" >
                    <Setter Property="HorizontalContentAlignment" Value="Center"/>
                </Style>
            </DataGrid.ColumnHeaderStyle>
        </DataGrid>
        <Button x:Name="button_initialize" Content="Initialize" HorizontalAlignment="Left" Margin="215,11,0,0" VerticalAlignment="Top" Width="75" Click="button1_Click"/>
        <Button x:Name="button_start" Content="Start" HorizontalAlignment="Left" Margin="215,41,0,0" VerticalAlignment="Top" Width="75" Click="button2_Click"/>
        <Label x:Name="info_label1" Content="{Binding InfoText1}" HorizontalAlignment="Left" Height="25" Margin="10,10,0,0" VerticalAlignment="Top" Width="200"/>
        <Label x:Name="info_label2" Content="{Binding InfoText2}" HorizontalAlignment="Left" Margin="10,70,0,0" VerticalAlignment="Top" Width="200" Height="25"/>
        <Label x:Name="info_label3" Content="{Binding InfoText3}" HorizontalAlignment="Left" Height="25" Margin="10,40,0,0" VerticalAlignment="Top" Width="200"/>
        <CheckBox x:Name="checkBox" Content="IsSlowly" HorizontalAlignment="Left" Margin="317,11,0,0" VerticalAlignment="Top" IsChecked="{Binding IsSlowly}"/>
        <CheckBox Content="Monitor1" Name="checkBox_sgd" HorizontalAlignment="Left" Margin="394,11,0,0" VerticalAlignment="Top" IsChecked="{Binding IsSGD}"/>
        <CheckBox Content="Monitor2" Name="checkBox_aco" HorizontalAlignment="Left" Margin="394,31,0,0" VerticalAlignment="Top" IsChecked="{Binding IsACO}"/>
        <CheckBox Content="Monitor3" Name="checkBox_random" HorizontalAlignment="Left" Margin="394,51,0,0" VerticalAlignment="Top" IsChecked="{Binding IsRandom}"/>

    </Grid>
    
*/

/*
import os
import sys
import random
import time
import numpy as np

START_EXE = 'EXE START'
R_UPDATED = 'UPDATED'
W_REQUEST_UPDATE = 'REQUEST UPDATE'
W_UPDATE_COMPLETE = 'UPDATE_COMPLETE'

W_TEST_PROCESS = 'TEST PROCESS'
R_TEST_COMPLETE = 'TEST COMPLETE'
W_REQUEST_FIELD = 'REQUEST FIELD'
R_RECIEVE_FIELD = 'RECEIVE FIELD'

R_TRAIN_COMPLETE = 'TRAIN COMPLETE'
W_TRAIN_START = 'TRAIN START'
W_PROGRAM_TERM = 'FINISH'
R_OK = 'OK'

npx = np.loadtxt('Resources\inputfile.csv',delimiter=",")

print(npx)
print(npx.shape)

npx_reshape = npx.reshape(-1,15*8*12)

print(npx_reshape)
print(npx_reshape.shape)

def get_input():
inputStr = input()
mList = inputStr.split(',')
return mList

episodes = 500

times = 50

print(START_EXE, flush= True)

while True:

inputList = get_input()

if inputList[0] == W_REQUEST_UPDATE:
    data = R_UPDATED
    data += ','
    data += str(random.randint(0,7))
    data += ','
    data += str(random.randint(0,14))
    data += ','
    data += "n"

    print(data, flush= True)

if inputList[0] == W_TRAIN_START:
    print(R_TRAIN_COMPLETE, flush= True)


if inputList[0] == W_REQUEST_FIELD:
    npx_selected = npx_reshape[random.randint(0, 9)]
    retData = R_RECIEVE_FIELD
    retData += ','

    for i in npx_selected:
        retData += str(i)
        retData += ','

    print(retData, flush= True)

if inputList[0] == W_TEST_PROCESS:
    print(R_TEST_COMPLETE, flush= True)

if inputList[0] == W_PROGRAM_TERM:
    print(R_OK, flush= True)
    break

*/



