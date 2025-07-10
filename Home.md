'''
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using System.Windows.Forms.DataVisualization.Charting;

namespace CompleteChartApp
{
    public partial class Form1 : Form
    {
        class GraphInfo
        {
            public string Name;
            public List<double> Values = new List<double>();
            public double YMin = double.MaxValue;
            public double YMax = double.MinValue;
            public Color LineColor;
        }

        List<DateTime> timestamps = new List<DateTime>();
        List<GraphInfo> graphs = new List<GraphInfo>();
        Random rand = new Random();

        public Form1()
        {
            InitializeComponent();
            InitUI();
        }

        private void InitUI()
        {
            // チェックリストボックス
            checkedListBox1.CheckOnClick = true;
            checkedListBox1.ItemCheck += (s, e) =>
            {
                // 表示切替処理
                string name = checkedListBox1.Items[e.Index].ToString();
                bool visible = e.NewValue == CheckState.Checked;
                if (chart1.Series.IsUniqueName(name))
                    return;
                chart1.Series[name].Enabled = visible;
            };
        }

        private void btnLoadCsv_Click(object sender, EventArgs e)
        {
            var ofd = new OpenFileDialog();
            ofd.Filter = "CSVファイル|*.csv";
            if (ofd.ShowDialog() != DialogResult.OK) return;

            LoadCsv(ofd.FileName);
            DrawChart();
        }

        private void LoadCsv(string path)
        {
            timestamps.Clear();
            graphs.Clear();

            using (var reader = new StreamReader(path))
            {
                string headerLine = reader.ReadLine();
                var headers = headerLine.Split(',');

                // Series名の登録（1列目は時刻）
                for (int i = 1; i < headers.Length; i++)
                {
                    graphs.Add(new GraphInfo
                    {
                        Name = headers[i],
                        LineColor = Color.FromArgb(rand.Next(50, 230), rand.Next(50, 230), rand.Next(50, 230))
                    });
                }

                // データ読み込み
                while (!reader.EndOfStream)
                {
                    var line = reader.ReadLine();
                    var parts = line.Split(',');

                    DateTime t = DateTime.Parse(parts[0]);
                    timestamps.Add(t);

                    for (int i = 0; i < graphs.Count; i++)
                    {
                        double val = double.Parse(parts[i + 1]);
                        graphs[i].Values.Add(val);
                        graphs[i].YMin = Math.Min(graphs[i].YMin, val);
                        graphs[i].YMax = Math.Max(graphs[i].YMax, val);
                    }
                }
            }

            // チェックリスト更新
            checkedListBox1.Items.Clear();
            foreach (var g in graphs)
                checkedListBox1.Items.Add(g.Name, true);
        }

        private void DrawChart()
        {
            chart1.Series.Clear();
            chart1.ChartAreas.Clear();
            chart1.Legends[0].Enabled = true;

            for (int i = 0; i < graphs.Count; i++)
            {
                var g = graphs[i];

                // ChartArea
                var area = new ChartArea(g.Name + "Area")
                {
                    Position = new ElementPosition(0, 0, 100, 100),
                    AxisX = {
                        LabelStyle = { Format = "HH:mm" },
                        ScrollBar = { Enabled = true },
                        ScaleView = { Zoomable = true },
                        CursorX = { IsUserEnabled = true, IsUserSelectionEnabled = true }
                    },
                    AxisY = {
                        Minimum = g.YMin, Maximum = g.YMax,
                        Title = g.Name,
                        LabelStyle = { ForeColor = g.LineColor }
                    }
                };

                if (i > 0)
                {
                    area.AlignWithChartArea = graphs[0].Name + "Area";
                    area.AlignmentOrientation = AreaAlignmentOrientations.Vertical;
                    area.AxisX.Enabled = AxisEnabled.False;
                    area.AxisY.MajorGrid.Enabled = false;
                }

                chart1.ChartAreas.Add(area);

                // Series
                var s = new Series(g.Name)
                {
                    ChartType = SeriesChartType.Line,
                    ChartArea = g.Name + "Area",
                    XValueType = ChartValueType.DateTime,
                    Color = g.LineColor
                };

                for (int j = 0; j < timestamps.Count; j++)
                    s.Points.AddXY(timestamps[j], g.Values[j]);

                chart1.Series.Add(s);
            }
        }
    }
}
'''