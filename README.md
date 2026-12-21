<p align="right"><a href="README.en.md">English</a></p>

# Валерий · игровая студия «Пятница»

Делаю браузерные игры. Начинаю с вопроса, интересно ли сделать первый ход, и веду проект до публикации и следующих обновлений. С ИИ-агентами собираю прототип и релизную версию, сам задаю механику и принимаю сборку, которую увидят игроки.

**[Ролики игр](https://vanatat.ru/portfolio/) · [Сайт студии](https://vanatat.ru/) · [Telegram @fanatat](https://t.me/fanatat)**

<p>
  <a href="https://vanatat.ru/portfolio/"><img src="https://vanatat.ru/portfolio/media/game7.webp" width="49%" alt="Зомби Ленд"></a>
  <a href="https://vanatat.ru/portfolio/"><img src="https://vanatat.ru/portfolio/media/game4-fork1.webp" width="49%" alt="Последний конвой"></a>
  <a href="https://vanatat.ru/portfolio/"><img src="https://vanatat.ru/portfolio/media/game4.webp" width="49%" alt="Две крепости"></a>
  <a href="https://vanatat.ru/portfolio/"><img src="https://vanatat.ru/portfolio/media/game12-fork1.webp" width="49%" alt="Свалка на миллион"></a>
</p>

На [странице с роликами](https://vanatat.ru/portfolio/) каждая игра показана за полминуты: всё, что в кадре, снято в живой сборке.

## Игры студии

В каталоге ВК **11 игр**, ещё две ожидают модерации. Статусы сверены с реестром студии 21 декабря 2026 года. Adventure Poo для Steam в разработке.

- **Словоход** · [играть в браузере](https://play.vanatat.ru/slovokhod/) · [VK](https://vk.com/app54674073)
- **Картинки по числам** · [играть в браузере](https://play.vanatat.ru/catnonogram/) · [VK](https://vk.com/app54676906)
- **Сортировка: Цвет и Форма** · [играть в браузере](https://play.vanatat.ru/color-sort/) · [VK](https://vk.com/app54683949)
- **Две крепости** · [играть в браузере](https://play.vanatat.ru/lane-battle/) · [VK](https://vk.com/app54759696)
- **Последний конвой** · [играть в браузере](https://play.vanatat.ru/last-convoy/) · [VK](https://vk.com/app54817575)
- **Королевская Косынка** · [играть в браузере](https://play.vanatat.ru/royal-solitaire/) · [VK](https://vk.com/app54761886)
- **Зомби Ленд** · [играть в браузере](https://play.vanatat.ru/game7-vk/) · [VK](https://vk.com/app54810948)
- **Коп Ленд** · [играть в браузере](https://play.vanatat.ru/cop-land/) · [VK](https://vk.com/app54814584)
- **Планетки** · [играть в браузере](https://play.vanatat.ru/game10/) · [VK](https://vk.com/app54860206)
- **Подземелье d20** · [играть в браузере](https://play.vanatat.ru/game11/) · [VK](https://vk.com/app54877461)
- **Кот Тыгыдык** · [играть в браузере](https://play.vanatat.ru/game15/) · [VK](https://vk.com/app54885270)

Между прототипом и каталогом есть работа, которую игрок обычно не видит: проверить сохранения и SDK, собрать промо и карточку, пройти модерацию. После выпуска разбираю игровые события и проверяю изменения на живых сборках. Следующий шаг для витрины студии — публичный журнал релизов, где можно будет проследить изменения от сборки к сборке.

## Автоматизация, которую я собрал

### Отчётность и база знаний

Сценарии n8n собирают статистику игр, состояние сервера и ошибки. Показатели рассчитывает код, модель формулирует сводку по этим числам, а отчёт приходит в Telegram. Для поиска по рабочим документам использую Qdrant и контрольные вопросы для проверки ответов. [Схемы студии](https://github.com/Fanatat/studio-director/tree/main/examples).

### Линда · отбор вакансий

Правила профиля и две модели последовательно фильтруют поток и оценивают вакансии. Спорные случаи уходят на ручную проверку. Если площадка меняет разметку, исправление парсера готовится в песочнице и проходит тесты перед приёмкой.

![Поток проверки на тестовой вакансии](assets/demo-linda.gif)

### Медиаконвейер

Из темы собираются сценарий, материалы, озвучка, субтитры и черновой монтаж. Решение о выпуске остаётся за человеком.

### All in · исследовательский проект

Несколько месяцев собираю эмпирические данные по рынку и портфелю. Периодически пересчитываю метрики и проверяю гипотезы на накопленных наблюдениях.

## Попробовать новые проекты

- **[RUST RUN](https://github.com/Fanatat/rust-run)** — автомобильная аркада. Доберитесь до блокпоста, пока есть топливо, и улучшайте машину между заездами. [Играть](https://fanatat.github.io/rust-run/).
- **[TaskFlow](https://github.com/Fanatat/taskflow)** — доска задач для команды. Перемещайте карточки, обсуждайте работу и сравните права участника и администратора. [Открыть демо](https://fanatat.github.io/taskflow/).
- **[Кабинет покупателя](https://github.com/Fanatat/buyer-cabinet)** — страница заявки для клиента торговой компании: статусы обработки и оплаты, подобранные товары, итог и счёт в PDF. React и TypeScript, учебные данные. [Открыть демо](https://fanatat.github.io/buyer-cabinet/).
- **[Отдел продаж: свой или аутсорс](https://github.com/Fanatat/novaskill-sales-dashboard)** — интерактивный отчёт для коммерческого директора (расчёт штата, воронка, нагрузка) и Telegram-бот, который складывает e-mail в Google Таблицу. TypeScript, Python, учебные данные. [Открыть демо](https://fanatat.github.io/novaskill-sales-dashboard/).

## Публичный код

- [Объединение записей CRM и 1С](https://github.com/Fanatat/crm-erp-client-merge) — Python, нормализация и дедупликация записей, тесты и Docker.
- [Демо автоматизации студии](https://github.com/Fanatat/studio-director/tree/main/examples) — процессы n8n и отчётность.

В рабочих проектах использую JavaScript, TypeScript, Three.js, Pixi.js, Unity, Python, n8n, Qdrant и Docker. Репозитории действующих систем закрыты. Публичные материалы показывают архитектуру, сценарии и способы проверки.

[Написать в Telegram](https://t.me/fanatat) · [Посмотреть ролики игр](https://vanatat.ru/portfolio/)
