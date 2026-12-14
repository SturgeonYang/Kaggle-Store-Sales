# 🛒 超市销量预测

用 [Kaggle Store Sales](https://www.kaggle.com/competitions/store-sales-time-series-forecasting) 的数据，预测 54 家门店、33 个品类未来 16 天的销量。

📊 打开 [main.ipynb](main.ipynb) 就能查看图表和结果。实验把验证集分成四个时间段，比较九种模型，再用前几个时间段的误差确定融合权重。

## ▶️ 怎么运行

1. 从[比赛数据页](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data)下载数据，把七份 CSV 解压到笔记本旁的 `store-sales-time-series-forecasting/` 文件夹。
2. 推荐使用 Python 3.10，在项目目录运行 `python -m pip install -r requirements.txt`。
3. 运行 `jupyter lab main.ipynb`，按顺序执行所有单元格。若中文显示为方框，请安装 Noto Sans CJK 字体并重启内核。

📁 [submission.csv](submission.csv) 保留了原参赛版本的预测。笔记本简化了客流估计和训练设置，新预测另存到 `outputs/submission.csv`，图表保存在 `figures/`。
