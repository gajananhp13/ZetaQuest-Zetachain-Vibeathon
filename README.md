# 🚀 ZetaChain Quest

Educational blockchain app built with Streamlit that teaches ZetaChain omnichain technology while rewarding users with ZETA testnet tokens.

## 🌐 Live Demo

**Try the app live:** `[deployment link pending]`

**Watch the demo:** `[YouTube link pending]`

## 🎯 Features

- **Interactive Learning**: 5 comprehensive lessons covering ZetaChain fundamentals to omnichain development
- **AI-Powered Quizzes**: Dynamic quiz generation using Groq AI for personalized learning
- **Gamification**: XP system, level progression, achievements, and token rewards
- **Wallet Integration**: Connect ZetaHub/MetaMask to receive ZETA testnet tokens
- **Modern UI**: Beautiful interface with gradient backgrounds and interactive charts

## 🛠️ Technology Stack

- **Frontend**: Streamlit
- **AI Integration**: Groq API
- **Data Visualization**: Plotly
- **Data Processing**: Pandas
- **Blockchain**: ZetaChain Athens Testnet Integration

## 🚀 Quick Start

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/gajanan-labs/ZetaChain-Quest.git
   cd zetachain-quest
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Add ZetaChain Athens testnet to MetaMask**
   - Network Name: ZetaChain Athens Testnet
   - New RPC URL: https://zetachain-athens-evm.blockpi.network/v1/rpc/public
   - Chain ID: 7001
   - Currency Symbol: ZETA
   - Block Explorer: https://explorer.zetachain.com?network=athens

4. **Set up environment variables**
   Create a `.streamlit/secrets.toml` file:
   ```toml
   GROQ_API_KEY = "your_groq_api_key_here"
   ```

5. **Run the application**
   ```bash
   streamlit run enhanced.py
   ```

The app will be available at `http://localhost:8501`

## 📋 Prerequisites

- Python 3.8+
- Streamlit
- Groq API key (for AI features)

## 🔧 Configuration

### Environment Variables
- `GROQ_API_KEY`: Required for AI-powered quiz generation

### Get ZETA Testnet Tokens
1. Visit the ZetaChain faucet: https://faucet.zetachain.com
2. Connect your wallet (MetaMask/ZetaHub)
3. Request testnet ZETA
4. Confirm receipt on the explorer: https://explorer.zetachain.com?network=athens

### Getting a Groq API Key
1. Visit [Groq Console](https://console.groq.com/)
2. Sign up for a free account
3. Generate an API key
4. Add it to your Streamlit secrets

## 📁 Project Structure

```
zetachain-quest/
├── enhanced.py              # Main application file
├── requirements.txt         # Python dependencies
├── README.md              # Project documentation
└── .streamlit/
    └── secrets.toml.example # Template for secrets
```

## 🌟 Key Features

### Learning System
- **Progressive Lessons**: From blockchain basics to ZetaChain omnichain concepts
- **Interactive Content**: Rich markdown content with code examples
- **Difficulty Levels**: Beginner, Intermediate, and Advanced lessons
- **Token Rewards**: Earn ZETA tokens for each completed lesson

### Quiz System
- **AI-Generated Questions**: Dynamic quiz creation using Groq AI
- **Multiple Difficulty Levels**: Questions adapt to your skill level
- **Instant Feedback**: Immediate scoring and explanations
- **Progressive Rewards**: Higher scores earn more tokens

### Gamification
- **XP System**: Earn experience points for completing lessons and quizzes
- **Level Progression**: Level up as you learn with increasing rewards
- **Achievement Badges**: Unlock special achievements for milestones
- **Leaderboard**: Compete with other learners

## 🎨 UI Features

- Modern gradient backgrounds
- Smooth hover animations
- Professional typography with Google Fonts
- Responsive card layouts
- Interactive charts and visualizations

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🌐 Links

- **ZetaChain Website**: https://www.zetachain.com
- **Documentation**: https://docs.zetachain.com
- **Testnet Faucet**: https://faucet.zetachain.com
- **Explorer (Athens)**: https://explorer.zetachain.com?network=athens
- **Community**: https://discord.gg/zetachain

## 🙏 Acknowledgments

- ZetaChain community and contributors
- Streamlit for the amazing web app framework
- Groq for AI-powered features
- The open-source community for inspiration

---

**Learn • Earn • Build omnichain apps on ZetaChain** 🚀 
