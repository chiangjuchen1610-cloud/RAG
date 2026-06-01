# 运行方法

## 安装依赖

首先请确保你的系统已经安装了 uv 和 Jupyter，否则请参照如下链接安装：

- uv: https://docs.astral.sh/uv/getting-started/installation/
- Jupyter: https://jupyter.org/install

然后在项目根目录下创建一个名为 `.env` 的文件，并添加以下内容：

```env
GEMINI_API_KEY=xxx
```

其中 xxx 为你的 Google Gemini API 密钥。没有密钥的用户可以在 https://aistudio.google.com/apikey 上申请。

然后使用 uv 安装如下 Python 依赖：

```bash
uv add sentence_transformers chromadb google-genai python-dotenv
```

再使用 uv 运行 Jupyter Notebook：

```bash
uv run --with jupyter jupyter lab
```


## 📝 專案說明 (About This Project)

這是一個用於學習與練習的專案 (Practice Repository)。
主要是跟著 [使用Python構建RAG系統 —— 用代碼還原 RAG系統的每個細節] 的教學步驟，親手實作並測試相關功能。

**📚 學習來源 (Credits & Resources)：**
* 原始教學 / 檔案提供者：[馬克的技術工作坊]
* 教學連結：[https://www.youtube.com/watch?v=D8mqIMeZ4fQ&list=WL&index=12]

**💡 我在這個練習中學到了什麼？**
* 透過 Python 實作，讓我對 RAG 系統有更深刻的認識。比如：親自證實了「重排」階段確實比單純的「召回」階段具有更高的準確率。
* 學習到更多實用的 Python 語法。比如：enumerate() 函數的應用，以及列表推導式（List Comprehension）等等。