# AutoClick
# meta developer: @ogoez1
from .. import loader, utils

@loader.tds
class AutoClickerMod(loader.Module):
    """Авто-кликер для кнопок 'Клик'"""
    strings = {"name": "AutoClicker"}

    async def client_ready(self, client, db):
        self.db = db
        # Достаем список чатов из базы данных, если его нет - создаем пустой
        self.active_chats = self.db.get("AutoClicker", "chats", [])

    @loader.command()
    async def clickchat(self, message):
        """/clickchat (id) - Включить/выключить авто-клик в чате"""
        args = utils.get_args_raw(message)
        if not args:
            chat_id = message.chat_id
        else:
            try:
                chat_id = int(args)
            except ValueError:
                return await message.edit("<b>ID чата должен быть числом!</b>")

        if chat_id in self.active_chats:
            self.active_chats.remove(chat_id)
            action = "деактивирован"
        else:
            self.active_chats.append(chat_id)
            action = "активирован"

        self.db.set("AutoClicker", "chats", self.active_chats)
        await message.edit(f"<b>[AutoClicker]</b> Режим {action} для чата <code>{chat_id}</code>")

    @loader.watcher(only_messages=True)
    async def watcher(self, message):
        if message.chat_id not in self.active_chats:
            return

        # Ищем кнопки в сообщении
        if message.buttons:
            for row in message.buttons:
                for button in row:
                    if "Клик" in button.button.text:
                        try:
                            # Нажимаем на кнопку
                            await button.click()
                        except Exception:
                            pass
