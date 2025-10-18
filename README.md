# Depression Helper Bot

A Telegram bot that conducts a 15-question mental health assessment using standard screening questions. The bot provides immediate feedback and recommendations based on the user's responses.

## Features

- 15-question mental health assessment
- Multiple choice answers via Telegram's reply keyboard
- Score-based feedback and recommendations
- Clear disclaimer about non-diagnostic nature
- Support for both local development (polling) and cloud deployment (webhooks)

## Local Development

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set your Telegram bot token:
```bash
# Windows PowerShell
$env:TELEGRAM_BOT_TOKEN = 'your-bot-token'

# Linux/macOS
export TELEGRAM_BOT_TOKEN='your-bot-token'
```

3. Run the bot:
```bash
python depression_bot.py
```

The bot will start in polling mode when run locally.

## Deployment to Render

1. Fork/push this repository to GitHub/GitLab

2. Create a new Web Service on Render:
   - Connect your repository
   - Choose Python environment
   - Leave build command empty (or customize if needed)
   - Start command: `python depression_bot.py`

3. Add environment variables in Render dashboard:
   - `TELEGRAM_BOT_TOKEN`: Your bot's API token (required)
   - `WEBHOOK_PATH`: Custom path for webhook endpoint (optional, defaults to 'telegram-webhook')
   - `PORT`: Set automatically by Render
   - `PUBLIC_URL`: Optional, defaults to Render's URL

4. Deploy the service. The bot will automatically:
   - Start in webhook mode when deployed to Render
   - Configure the webhook URL with Telegram
   - Listen for updates on the specified port

## Security Notes

- Never commit your bot token to the repository
- Use environment variables for sensitive values
- The .gitignore file excludes .env and virtual environment folders

## Disclaimer

This bot is for educational and demonstration purposes only. It is not a diagnostic tool and should not be used as a substitute for professional medical advice, diagnosis, or treatment.

## Development Status

The bot is complete and ready for both local testing and cloud deployment. It includes:
- Error handling and logging
- Environment-based configuration
- Support for both polling and webhook modes
- Production-ready webhook support for cloud platforms