Welcome to the telegram-chat-bot wiki!

```python
import asyncio
import telegram

# Replace <bot_token> with your actual bot token
bot = telegram.Bot(<token>)

async def send_message(chat_id, text):
    await bot.send_message(chat_id, text)

# Replace <chat_id> with the actual chat ID
chat_id = <chat-id>

# Replace 'Test Message' with the actual message you want to send
text = 'Test Message'

# Call the send_message coroutine and await the result
asyncio.run(send_message(chat_id, text))
```