# Velocity
Velocity is an AI-powered trading analysis assistant. It analyzes market data from Deriv, applies your strategy, and proposes trade entries.

### Features
- **AI market analysis:** when you ask the AI agent to analyze the market, it uses all the strategies included in your chat session.
- **Chart drawing:** both you and the AI agent can draw on the chart.
- **Deriv account sync:** view the open positions in your connected Deriv account.
- **Trade proposals:** the AI agent proposes entries, and when you accept one, it places the trade with a fixed stake of 1 USD, always with Take Profit (TP) and Stop Loss (SL). This feature is intended for demo accounts only.
- **Password protection:** on first launch, the app asks you to set a password, which is used to encrypt sensitive information such as AI API keys in the app database.

### Supported AI Providers

The AI agent(chat) cannot work without an AI provider, so set up at least one of the following in the **AI Models** section of the app settings.

- **HnuPhoton:** no API key needed. Sign in from the **AI Models** section, which opens OAuth login in your browser, then top up your credit. It is pay-as-you-go.
- **Anthropic:** get an API key from the [Claude Console](https://console.anthropic.com/) and add it in the app.
- **OpenAI:** get an API key from the [OpenAI Platform](https://platform.openai.com/api-keys) and add it in the app.
- **DeepSeek:** get an API key from the [DeepSeek Platform](https://platform.deepseek.com/) and add it in the app.

API usage on Anthropic, OpenAI and DeepSeek is billed by each provider.
  
### Connect Your Deriv Account

1. Go to [developers.deriv.com](https://developers.deriv.com/) and sign in, or create an account.
2. Create an **API token** (starts with `PAT_`) with permission to trade, and an **App ID**.
3. Copy your **account ID** from your Deriv account. Demo account IDs start with `DOT`, and real account IDs start with `ROT`.
4. In Velocity, open **Settings**, go to the **Deriv Account** section, and add your API token, App ID and account ID.
5. The AI can now see your open positions and propose entries.

**Use a demo account (`DOT`).** Real accounts (`ROT`) are not recommended, because accepting a proposal places an actual trade and you could lose money. Never share your API token.
A **Deriv demo account is recommended**, especially while testing a new strategy.


### Using a Strategy

For the best results, add your own strategy in the **Strategy** tab, include it in your chat session, and then ask the AI to analyze the market. The AI will follow your strategy when proposing entries. If you don't provide one, it uses its own, so adding yours is recommended.

# Disclaimer

Velocity is an analysis tool, not financial advice. AI proposals can be wrong, and trading carries a risk of loss. You are responsible for your own trading decisions.



## Linux Installation Guide

Follow these steps to install **Velocity** on your Linux system.

## 1. Download

Go to the [Velocity Releases](https://github.com/mrxoder/Velocity-Desktop/releases/latest) page and download the latest Linux ZIP package.

For example:

- `Velocity-linux-amd64-v2.0.0.zip` – 64-bit Intel/AMD systems.

## 2. Extract the ZIP file

Open your terminal in the directory where you downloaded the ZIP file and extract it:

```bash
unzip Velocity-linux-amd64-v2.0.0.zip
```

Navigate into the extracted directory:

```bash
cd Velocity-linux-amd64-v2.0.0
```

## 3. Install Velocity

Run the installation script with administrator privileges:

```bash
sudo ./install.sh
```

Follow the installation process and wait until it completes.

## 4. Launch Velocity

Once installation is complete, you can launch Velocity in either of two ways:

**Option 1 – Application Menu**

1. Press the **Windows/Super key** on your keyboard.
2. Open the application launcher.
3. Search for **Velocity**.
4. Click the application to launch it.

**Option 2 – Terminal**

Simply open a terminal and execute:

```bash
Velocity
```
