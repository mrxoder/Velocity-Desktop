# Velocity
Velocity is an AI-powered trading analysis assistant. It analyzes market data from Deriv, applies your strategy, and proposes trade entries.

### Features
- **AI analysis:** get proposed entries based on Deriv price data.
- **Your own strategy:** write it in the Strategy tab and include it in your chat session.
- **Deriv account connection:** let the AI see all your positions and propose entries with them in view.

### Supported AI Providers
- HnuPhoton
- Anthropic
- OpenAI
- DeepSeek

### Connect Your Deriv Account
1. Create an API token and App ID from your Deriv developer account.
2. Add them in Velocity.
3. The AI can now see your positions and propose entries.

A **Deriv demo account is recommended**, especially while testing a new strategy.

### Using a Strategy

For the best results, add your own strategy in the **Strategy** tab, include it in your chat session, and then ask the AI to analyze the market. The AI will follow your strategy when proposing entries. If you don't provide one, it uses its own, so adding yours is recommended.

### Disclaimer

Velocity is an analysis tool, not financial advice. AI proposals can be wrong, and trading carries a risk of loss. You are responsible for your own trading decisions.

# Linux Installation Guide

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
