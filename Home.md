### CREATING SRT FILES USING AWS TRANSCRIBE AND INTEGRATION WITH TELEGRAM

## Telegram Bot Python Code

```python
from telegram.ext import Updater, CommandHandler, MessageHandler, Filters
import requests
import os

TOKEN = 'YOUR_TELEGRAM_BOT_TOKEN'  # Replace with your actual bot token

def start(update, context):
    context.bot.send_message(chat_id=update.effective_chat.id, text="Hello! Send me an audio file in WAV format to upload.")

def handle_audio(update, context):
    if update.message.document and update.message.document.mime_type == "audio/vnd.wave":
        try:
            # Get the file ID of the audio
            file_id = update.message.document.file_id
            # Get the file path from Telegram servers
            file_path = context.bot.get_file(file_id).file_path

            # Download the audio file
            audio_url = file_path
            filename = str(update.effective_chat.id) + '---' + os.path.basename(audio_url)
            audio_file = requests.get(audio_url)
            audio_file.raise_for_status()  # Raise an exception for non-2xx status codes from Telegram API

            # Prepare the PUT request to upload to S3
            bucket = 'transcribe-input267'
            api_url = f'https://i2f85bbr84.execute-api.ap-south-1.amazonaws.com/prod/{bucket}/{filename}'

            try:
                response = requests.put(api_url, data=audio_file.content)
                response.raise_for_status()  # Raise an exception for non-2xx status codes

                # Handle successful upload
                context.bot.send_message(chat_id=update.effective_chat.id, text='Audio uploaded successfully!\nPlease wait while it gets processed....')
            except requests.exceptions.RequestException as e:
                # Handle errors from API request
                context.bot.send_message(chat_id=update.effective_chat.id, text=f'An error occurred while uploading the audio: {e}')

        except Exception as e:  # Catch any other exceptions (e.g., from Telegram API calls)
            context.bot.send_message(chat_id=update.effective_chat.id, text=f'An unexpected error occurred: {e}')
    else:
        context.bot.send_message(chat_id=update.effective_chat.id, text='Please send an audio file in WAV format.')
        

def main():
    updater = Updater(token=TOKEN, use_context=True)
    dp = updater.dispatcher

    dp.add_handler(CommandHandler("start", start))
    dp.add_handler(MessageHandler(Filters.all, handle_audio))

    updater.start_polling()
    updater.idle()

if __name__ == '__main__':
    main()