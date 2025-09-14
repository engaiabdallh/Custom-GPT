# 🤖 Custom ChatGPT Assistant

A customizable ChatGPT interface built with Streamlit and LangChain, allowing you to create your own AI assistant with custom system roles and interactive chat functionality.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red.svg)
![LangChain](https://img.shields.io/badge/LangChain-Latest-green.svg)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-orange.svg)

## ✨ Features

- 🎭 **Custom System Roles**: Define how your AI assistant should behave
- 💬 **Interactive Chat Interface**: Real-time conversation with your AI
- 🔄 **Persistent Chat History**: Maintains conversation context throughout the session
- ⚙️ **Configurable Temperature**: Adjustable creativity level (set to 0.5)
- 🎨 **Beautiful UI**: Clean and intuitive Streamlit interface
- 🔐 **Secure API Key Management**: Environment-based configuration

## 📋 Prerequisites

Before running this application, make sure you have:

- 🐍 Python 3.8 or higher
- 🔑 OpenAI API key
- 📦 Required Python packages (see installation section)

## 🚀 Installation

1. **Clone or download the repository**
   ```bash
   git clone <your-repository-url>
   cd custom-chatgpt
   ```

2. **Install required packages**
   ```bash
   pip install streamlit langchain-openai streamlit-chat python-dotenv
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the project root:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

   Or export the environment variable:
   ```bash
   export OPENAI_API_KEY="your_openai_api_key_here"
   ```

## 🎯 Usage

1. **Start the application**
   ```bash
   streamlit run app.py
   ```

2. **Open your browser**
   
   Navigate to `http://localhost:8501`

3. **Configure your assistant**
   - 🎭 Enter a system role (e.g., "You are a helpful coding assistant")
   - 💬 Start chatting with your custom AI assistant

## 📁 Project Structure

```
custom-chatgpt/
├── app.py                 # Main application file
├── .env                   # Environment variables (create this)
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

## 🛠️ How It Works

### Core Components

1. **🧠 LangChain Integration**
   - Uses `ChatOpenAI` with GPT-4o-mini model
   - Manages conversation flow with SystemMessage, HumanMessage, and AIMessage

2. **🎨 Streamlit Interface**
   - Interactive web interface
   - Session state management for chat history
   - Real-time message display

3. **💾 Message Management**
   - Automatically adds default system message if none provided
   - Maintains conversation context
   - Alternates between user and AI messages

### Message Flow

```
User Input → System Message (Optional) → LangChain → OpenAI API → Response → Display
```

## ⚙️ Configuration Options

- **Model**: GPT-4o-mini (configurable in code)
- **Temperature**: 0.5 (balance between creativity and consistency)
- **System Role**: Customizable via input field
- **Page Title**: "Custom Assistant"
- **Page Icon**: 🤖

## 🎨 UI Features

- **Input Fields**:
  - 🎭 System Role configuration
  - 💬 Message input
- **Chat Display**:
  - 🤓 User messages (right-aligned)
  - 🤖 AI responses (left-aligned)
- **Loading Indicator**:
  - ⏳ Spinner during AI processing

## 📝 Example Usage

### Setting up a Coding Assistant
```
System Role: "You are an expert Python developer who explains code clearly and provides best practices."
User Message: "How do I create a REST API with FastAPI?"
```

### Creating a Creative Writing Helper
```
System Role: "You are a creative writing mentor who helps with storytelling and character development."
User Message: "Help me develop a character for my sci-fi novel."
```

## 🚨 Troubleshooting

### Common Issues

1. **API Key Error**
   - ✅ Ensure your `.env` file contains the correct OpenAI API key
   - ✅ Check that the key has sufficient credits

2. **Import Errors**
   - ✅ Install all required packages: `pip install -r requirements.txt`
   - ✅ Ensure Python version compatibility

3. **Streamlit Not Loading**
   - ✅ Check if port 8501 is available
   - ✅ Try running with `streamlit run app.py --server.port 8502`

## 📦 Dependencies

```txt
streamlit>=1.28.0
langchain-openai
streamlit-chat
python-dotenv
```

## 🤝 Contributing

Feel free to contribute to this project! Some ideas for improvements:

- 🎨 Add more UI customization options
- 📊 Implement conversation export/import
- 🔧 Add more model options
- 🎯 Create preset system roles
- 📱 Improve mobile responsiveness

## 📄 License

This project is open source. Feel free to use and modify as needed.

## 🙏 Acknowledgments

- 🦜 **LangChain** for the AI framework
- 🎈 **Streamlit** for the web interface
- 🤖 **OpenAI** for the GPT models
- 💬 **streamlit-chat** for the chat interface components

---

**Made with ❤️ Abdullah Samir ❤️ and Python** 🐍

*Happy chatting! 🚀*