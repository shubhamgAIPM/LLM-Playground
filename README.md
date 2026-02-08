# LLM Fine-Tuning Learning Playground

An interactive learning tool that demonstrates how inference controls (temperature, top-p, top-k) work with large language models. This playground helps you understand the difference between **inference tuning** and **real fine-tuning**.

## Overview

This HTML-based application provides a hands-on way to experiment with LLM inference parameters using the **Google Gemini API**. It's designed for learners who want to understand how different model controls affect AI responses.

## Features

### 🔐 API Key Management
- Secure API key input with validation
- Connection to Google Gemini API
- Links to obtain a free API key from Google AI Studio

### 🎭 Response Style Presets
Choose from predefined personality modes:
- **Innovative Thinker** - Creative and explorative responses
- **Factual & Precise** - Data-driven, accurate information
- **Funny Kid (8-10 yo)** - Fun, child-friendly explanations
- **Product Manager** - Business-focused perspective
- **No-Nonsense Facts** - Direct, structured information
- **Custom** - Define your own behavior

### 🎛️ Inference Controls
Fine-tune model behavior with real-time parameter adjustment:

| Parameter | Range | Purpose |
|-----------|-------|---------|
| **Temperature** | 0.0 - 1.5 | Controls creativity and randomness (0 = deterministic, 1.5 = highly creative) |
| **Top-P** | 0.0 - 1.0 | Nucleus sampling; controls vocabulary diversity |
| **Top-K** | 1 - 100 | Limits selection to K most likely words |
| **Max Output Tokens** | 50 - 2048 | Sets maximum response length |

### 📚 Educational Content
Includes built-in explanations of:
- How inference parameters work
- Difference between inference tuning and fine-tuning
- Three approaches to model adaptation (Prompt Engineering, Inference Tuning, Fine-Tuning)
- API key security best practices

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A [Google Gemini API key](https://aistudio.google.com/app/apikey) (free tier available)

### How to Use

1. **Open the file** - Double-click `LLM PG Claude.html` to open in your default browser

2. **Validate API Key**
   - Navigate to [Google AI Studio](https://aistudio.google.com/app/apikey)
   - Create or copy your API key
   - Paste it in the "API Key Setup" section
   - Click "Validate API Key"

3. **Select a Model**
   - After validation, choose from available Gemini models

4. **Choose a Response Style**
   - Select a preset personality or create a custom one

5. **Adjust Inference Controls**
   - Use sliders to control Temperature, Top-P, Top-K, and Max Output Tokens
   - See descriptions below each slider for guidance

6. **Enter Your Prompts**
   - Set a System/Instruction Prompt (optional) to guide behavior
   - Enter your User Prompt (your actual question)

7. **Run & Observe**
   - Click "Run Prompt" to send your request
   - View the model's response and experiment with different parameter combinations

## Key Concepts Explained

### Temperature
- **Low (0.0-0.3)**: Deterministic, factual, consistent responses
- **Medium (0.7)**: Balanced creativity and consistency (default)
- **High (1.0+)**: Creative, diverse, unpredictable responses

### Top-P (Nucleus Sampling)
Dynamically selects words until reaching P% probability:
- **Low (0.1-0.3)**: Focused, limited vocabulary
- **Medium (0.9)**: Good balance (default)
- **High (1.0)**: Includes all possible words

### Top-K
Restricts selection to K most likely next words:
- **Low (5-10)**: Very predictable output
- **Medium (40)**: Balanced diversity (default)
- **High (100+)**: More varied responses

### Inference vs. Fine-Tuning
This playground demonstrates **inference tuning** - adjusting how the model generates responses without changing its internal weights. This differs from real fine-tuning, which modifies the model through additional training.

## 🔒 Security Best Practices

⚠️ **Important:** Never share your API key publicly. Treat it like a password.

- ✅ Keep keys private
- ❌ Don't commit keys to version control (Git, GitHub)
- ✅ Set usage limits in your Google Cloud account
- ✅ Use this only on personal, secure devices
- ✅ Rotate keys periodically

## Technical Details

- **Language**: HTML5 with embedded CSS and JavaScript
- **API**: Google Gemini API
- **Browser**: Requires modern JavaScript support (ES6+)
- **Storage**: Local browser storage (no server required)

## Tips for Effective Learning

1. **Start Conservative** - Begin with default temperature and adjust gradually
2. **Compare Results** - Try the same prompt with different parameters
3. **Read Explanations** - Review the educational footer sections
4. **Experiment** - Test different preset personalities for the same question
5. **Document Findings** - Note which parameter combinations work best for your use cases

## Troubleshooting

### API Key Validation Fails
- Ensure your API key is correct (get it from [Google AI Studio](https://aistudio.google.com/app/apikey))
- Check your internet connection
- Verify the key has appropriate permissions

### No Models Available
- Validate your API key first
- Ensure your Gemini API is enabled in Google Cloud Console

### Responses Are Too Long/Short
- Adjust the "Max Output Tokens" slider
- Lower values = shorter responses, higher values = longer responses

## File Structure

```
LLM Playground/
├── LLM PG Claude.html    (Main application)
└── README.md             (This file)
```

## Credits

This playground was built as an educational tool to help learners understand LLM inference controls and differentiate them from actual fine-tuning.

## License

This is a learning tool. Feel free to modify and adapt for educational purposes.

---

**Last Updated**: February 2026  
**Version**: 1.0
