# 学生成绩分析与预测系统

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.52.2-red.svg)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

这是一个基于Streamlit开发的学生成绩分析与预测平台，旨在帮助教育工作者更好地理解学生学习情况，预测学生成绩表现。

## 🎯 功能特性

- 📊 **数据可视化**：多维度展示学生成绩分布情况
- 🔍 **智能分析**：深入分析影响学生成绩的关键因素  
- 📈 **成绩预测**：基于机器学习算法预测学生期末成绩
- 📋 **报告生成**：自动生成详细的分析报告和建议

## 🛠 技术栈

- **前端框架**: Streamlit
- **数据处理**: Pandas, NumPy
- **机器学习**: Scikit-learn (Random Forest, Linear Regression)
- **数据可视化**: Plotly Express, Seaborn, Matplotlib

## 🚀 快速开始

### 环境要求
- Python 3.8+
- pip

### 安装步骤

1. **克隆项目**
```bash
git clone https://github.com/your-username/student-grade-analysis.git
cd student-grade-analysis
```

2. **创建虚拟环境（推荐）**
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

3. **安装依赖**
```bash
pip install -r requirements.txt
```

4. **运行应用**
```bash
streamlit run first.py
```

5. **访问应用**
在浏览器中打开 `http://localhost:8501`

## 📊 数据格式

系统使用CSV格式的学生数据，包含以下字段：

| 字段名 | 类型 | 描述 |
|--------|------|------|
| 学号 | String | 学生唯一标识 |
| 性别 | String | 男/女 |
| 专业 | String | 学生专业 |
| 每周学习时长（小时） | Float | 每周学习投入时间 |
| 上课出勤率 | Float | 出勤率（0-1） |
| 期中考试分数 | Float | 期中考试成绩 |
| 作业完成率 | Float | 作业完成率（0-1） |
| 期末考试分数 | Float | 期末考试成绩 |

## 📖 使用说明

### 1. 项目概述
- 查看系统整体介绍和数据概览
- 了解学生成绩分布和专业分布情况

### 2. 数据分析
- **成绩分布**：查看期中与期末成绩关系、学习时长与成绩关系
- **相关性分析**：通过热力图了解各变量间的相关性
- **专业对比**：对比不同专业的成绩分布情况

### 3. 成绩预测
- 输入学生基本信息和学习数据
- 使用随机森林和线性回归模型进行成绩预测
- 查看模型性能指标和特征重要性分析

## 🤖 模型说明

系统采用两种机器学习模型：

1. **随机森林回归**：集成学习方法，具有较好的泛化能力
2. **线性回归**：简单直观的线性关系建模

### 预测特征
- 每周学习时长
- 上课出勤率  
- 期中考试分数
- 作业完成率

## 📁 项目结构

```
student-grade-analysis/
├── first.py                              # 主应用文件
├── demo.py                               # 演示数据生成脚本
├── analyze_data.py                       # 数据分析脚本
├── requirements.txt                      # 依赖包列表
├── README.md                            # 项目说明
├── student_data_adjusted_rounded.csv    # 学生数据文件
├── student_data_demo.csv               # 演示数据文件
└── .gitignore                          # Git忽略文件
```

## 🔧 开发

### 生成演示数据
```bash
python demo.py
```

### 数据分析
```bash
python analyze_data.py
```

## ⚠️ 注意事项

- 确保数据文件 `student_data_adjusted_rounded.csv` 存在于项目根目录
- 数据格式需要与示例数据保持一致
- 建议使用Chrome或Firefox浏览器获得最佳体验
- 首次运行可能需要下载一些依赖包，请耐心等待

## 🤝 贡献

欢迎提交Issue和Pull Request来改进这个项目！

1. Fork 这个项目
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个Pull Request

## 📄 许可证

这个项目使用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 📞 联系方式

如果你有任何问题或建议，请通过以下方式联系：

- 提交 [Issue](https://github.com/your-username/student-grade-analysis/issues)
- 发送邮件到：your-email@example.com

## 🙏 致谢

感谢所有为这个项目做出贡献的开发者和用户！