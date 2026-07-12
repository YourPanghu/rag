# 用Python构建RAG系统

## 项目结构
```
 |
 |-- RAG_Project.ipynb 项目文件
 |-- doc.md 文本内容
 |-- pyproject.toml 存储了项目的元信息和依赖列表
 |-- README.md 本项目说明文件
```

## 本项目运行环境
uv 极速 Python 包和项目管理工具
```bash
pip install uv
```

Jupyter Notebook 基于网页的交互式计算环境
```bash
pip install jupyter
```

## 依赖功能说明
```
sentence-transformer  用于加载 embedding 和 cross-encoder 模型
chromadb  一个非常流行的向量数据库
google-genai  Google 的 AI SDK，调用 gemini-2.5-flash 必备
python-dotenv  将 Gemini API Key 映射到环境变量中
```

## 使用
```
git clone 本项目至本地
本项目调用的是gemini-2.5-flash模型，需要先到Google AI Studio新建一个API KEY
在项目下创建一个.env文件，输入: GEMINI_API_KEY=你的apikey
在终端运行 uv run --with jupyter jupyter lab 使用jupyter打开
查看运行 RAG_Project.ipynb 文件
```
