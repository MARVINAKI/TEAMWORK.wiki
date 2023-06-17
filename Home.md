Welcome to the TEAMWORK wiki!
# Java Telegram Bot API
Java-библиотека для взаимодействия с [Telegram Bot API](https://core.telegram.org/bots/api)
* Полная поддержка всех методов Bot API 6.5
* Telegram [инструкции](https://core.telegram.org/passport) и описание API
## Описание
Это SpringBoot приложение для telegram bot, использующее Fraemwork Maven

## Зависимость
Для Maven:
```
<dependency>
    <groupId>com.github.pengrad</groupId>
    <artifactId>java-telegram-bot-api</artifactId>
    <version>6.5.0</version>
</dependency>
```
[Все зависимости расположены на странице релиза](https://github.com/pengrad/java-telegram-bot-api/releases)

## Документация
* [Создание бота](https://github.com/MARVINAKI/TEAMWORK/wiki/_new#Создание-бота)
* [Сообщения](https://github.com/MARVINAKI/TEAMWORK/wiki/_new#Сообщения)
* [Проверка и реализация](https://github.com/MARVINAKI/TEAMWORK/wiki/_new#Проверка-и-реализация)

## Создание бота
```
TelegramBot bot = new TelegramBot("BOT_TOKEN");
```
В проекте явно не указываем `BOT_TOKEN` из соображений безопасности. Для этого используем конфигурационный класс и передаём параметры бота через свойства конфигураций **IDE IntelliJ IDEA** в разделе **Build and run** через добавление **VM Options**: `-Dtelegram.bot.token="Здесь находится токен вашего бота"`
```
@Configuration
public class TelegramBotConfiguration {

	@Bean
	public TelegramBot telegramBot(@Value("${telegram.bot.token}") String token) {
		return new TelegramBot(token);
	}
}
```

## Сообщения
Telegram принимает сообщения от пользователя в виде объекта обновления **Update**
```
class Update {
    Integer updateId();
    Message message();
    Message editedMessage();
    InlineQuery inlineQuery();
    ChosenInlineResult chosenInlineResult();
    CallbackQuery callbackQuery();
}
```

## Проверка и реализация
Наш telegram бот построен на выборе пользователем предоставленных пунктов (кнопок обработчиков). При выборе определенного пункта происходит поиск соответствующего обработчика (handler/хендлер) и запуск его метода реализации. Поиск, проверка и реализация запускается в основном методе класса `TelegramBotUpdatesListener` в методе `process`
```
@Override
	public int process(List<Update> updates) {
		updates.stream()
				.filter(update -> update.message() != null || update.callbackQuery() != null)
				.forEach(update -> {
					realizationButtonHandlers(update);
					realizationMessageHandlers(update);
				});
		return UpdatesListener.CONFIRMED_UPDATES_ALL;
	}
```
Проверка соответствия и реализация описана в самих классах хендлерах
```
@Override
	public boolean checkButton(Update update) {
		return update.callbackQuery() != null && update.callbackQuery().data().equals("/catShelterRules");
	}

@SneakyThrows
	@Override
	public void realizationButton(Update update) {
		File file = ResourceUtils.getFile(pathToFile + "Правила по кошачьему приюту.docx");
		SendDocument sendDocument = new SendDocument(update.callbackQuery().from().id(), file);
		InlineKeyboardMarkup keyboardMarkup = new InlineKeyboardMarkup();
		keyboardMarkup.addRow(new InlineKeyboardButton("Вернуться назад").callbackData("/howToAdoptCat"));
		this.telegramBot.execute(sendDocument.replyMarkup(keyboardMarkup));
	}
```