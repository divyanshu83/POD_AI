# AI News Podcast Generator 🎙️

An intelligent agent that automatically researches the latest AI news for NASDAQ-listed companies, compiles comprehensive reports, and generates multi-speaker podcast audio files.

## 🚀 Features

- **Automated News Research**: Searches for latest AI news from trusted sources
- **Financial Data Integration**: Fetches real-time stock prices and market data
- **Smart Filtering**: Focuses on NASDAQ-listed US companies only
- **Comprehensive Reports**: Generates structured Markdown reports
- **Podcast Generation**: Creates natural conversational audio between two AI hosts
- **Resilient Workflow**: Continues processing even if some data points are missing

## 🛠️ Technology Stack

- **Google ADK (Agent Development Kit)**: Core agent framework
- **Gemini 2.0 Flash**: Advanced language model for research and analysis
- **Gemini 2.5 Flash TTS**: Multi-speaker text-to-speech generation
- **yFinance**: Real-time financial data fetching
- **Pydantic**: Data validation and structured output

## 📋 Prerequisites

- Python 3.8+
- Google AI API key (Gemini)
- Internet connection for news research and financial data

## ⚙️ Installation

1. **Clone the repository:**
```bash
git clone https://github.com/yourusername/ai-news-podcast-generator.git
cd ai-news-podcast-generator
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

3. **Set up environment variables:**
```bash
cp pod/.env.example pod/.env
```
Edit `pod/.env` and add your Gemini API key:
```
GEMINI_API_KEY=your_actual_api_key_here
```

## 🚀 Usage

### Web Interface (Recommended)
```bash
cd pod
adk web
```
Then open your browser to `http://127.0.0.1:8000`

### Command Line Interface
```bash
cd pod
adk run pod "Create an AI news podcast"
```

### Jupyter Notebook
Open and run `notebook.ipynb` for step-by-step execution.

## 📊 Output

The agent generates:
1. **`ai_research_report.md`** - Structured markdown report with:
   - Company analysis
   - Stock ticker information
   - Financial context (prices, changes)
   - News summaries and significance
   - Data sourcing notes

2. **`ai_today_podcast.wav`** - Multi-speaker podcast audio featuring:
   - Joe (enthusiastic host)
   - Jane (analytical host)
   - Natural conversation about the AI news

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   News Search   │───▶│  Financial Data  │───▶│ Report Builder  │
│   (Google API)  │    │   (yFinance)     │    │   (Pydantic)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                        │
┌─────────────────┐    ┌──────────────────┐           ▼
│ Audio Generator │◀───│ Script Creator   │◀───┌──────────────┐
│ (Gemini TTS)    │    │ (Conversational) │    │ Markdown     │
└─────────────────┘    └──────────────────┘    │ Generator    │
                                               └──────────────┘
```

## 🎯 Key Components

### Main Agent (`root_agent`)
- Orchestrates the entire workflow
- Uses Gemini 2.0 Flash for intelligent processing
- Implements resilient error handling

### Podcaster Agent (`podcaster_agent`)  
- Specialized in audio generation
- Converts text scripts to multi-speaker audio
- Uses Gemini 2.5 Flash TTS

### Smart Callbacks
- **Domain filtering**: Restricts to trusted news sources
- **Data freshness**: Ensures recent news only
- **Process logging**: Tracks all filtering actions

## 🔧 Configuration

### Whitelisted News Sources
- TechCrunch
- VentureBeat  
- The Verge
- MIT Technology Review
- Ars Technica

### Voice Configuration
- **Joe**: Kore voice (enthusiastic)
- **Jane**: Puck voice (analytical)

## 📝 Example Workflow

1. User requests: *"Create an AI news podcast"*
2. Agent searches for AI + NASDAQ company news
3. Extracts company names and stock tickers
4. Fetches real-time financial data
5. Structures data into comprehensive report
6. Saves markdown report
7. Creates conversational podcast script
8. Generates multi-speaker audio file
9. Confirms completion to user

## 🐛 Troubleshooting

### Common Issues

**WebSocket connection errors:**
- Try CLI mode: `adk run pod "your request"`
- Restart the web server: `adk web`

**Google Search not working:**
- Verify API key in `.env` file
- Check internet connection
- Try without callbacks if issues persist

**No financial data:**
- Some companies may not have public tickers
- Private companies will show "N/A" - this is expected

