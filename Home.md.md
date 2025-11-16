Добро пожаловать в KoteLoader! Это руководство поможет вам создать ваш первый модуль.

## 📦 Ваш первый модуль: "Hello, World!"

**Шаг 1: Создайте файл**
В папке `modules/` вашего юзербота создайте файл `my_ping.py`.

**Шаг 2: Напишите код**
```python
# modules/my_ping.py

"""
<manifest>
version: "1.0.0"
source: "local"
author: "Ваше Имя"

• pingme - Простая пинг-команда
</manifest>
"""

# 1. Импортируем 'register' из ядра
from core import register

# 2. Импортируем 'build_and_edit' для отправки сообщений
from utils.message_builder import build_and_edit
from telethon.tl.types import MessageEntityBold

# 3. Регистрируем команду
@register("pingme")
async def ping_handler(event):
    """Отвечает 'Pong!' на команду .pingme"""
    
    # 4. Отправляем/редактируем сообщение
    # Используем 'parts' для поддержки премиум-эмодзи и форматирования
    parts = [
        {"text": "🏓 "},
        {"text": "Pong!", "entity": MessageEntityBold}
    ]
    await build_and_edit(event, parts)

Шаг 3: Загрузите модуль

Убедитесь, что KoteLoader запущен.

В любом чате (например, в "Избранном") напишите команду .load my_ping.

Бот должен сообщить об успешной загрузке.

Напишите .pingme.

Ваше сообщение должно измениться на "🏓 Pong!".

Поздравляем! Вы готовы к изучению более продвинутых функций.