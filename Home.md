<html><head></head><body><h1>🎮 MMO_RPG: Вики</h1>
<p>Добро пожаловать в <strong>MMO_RPG</strong> — текстовую ролевую игру на Python! 🌟 Создавайте персонажей, сражайтесь с монстрами, выполняйте квесты, торгуйте на маркетплейсе и открывайте кейсы с сокровищами. Прогресс сохраняется в JSON-файлах, а редактор данных позволяет легко добавлять предметы, монстров, квесты и новые категории. Игра идеальна для начинающих разработчиков и любителей текстовых RPG! 🎭</p>
<hr>
<h2>📋 Содержание</h2>
<ul>
<li><a href="#%D0%BE%D0%B1%D0%B7%D0%BE%D1%80">🚀 Обзор</a></li>
<li><a href="#%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0">🛠️ Установка</a></li>
<li><a href="#%D0%B8%D0%B3%D1%80%D0%BE%D0%B2%D0%BE%D0%B9-%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81">🎲 Игровой процесс</a></li>
<li><a href="#%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0">📂 Структура проекта</a></li>
<li><a href="#%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85">💾 Формат данных</a></li>
<li><a href="#%D1%80%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%BE%D1%80-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85">🖌️ Редактор данных</a></li>
<li><a href="#%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BD%D0%BE%D0%B2%D1%8B%D1%85-%D1%84%D1%83%D0%BD%D0%BA%D1%86%D0%B8%D0%B9">✨ Добавление новых функций</a></li>
<li><a href="#%D0%BF%D0%BB%D0%B0%D0%BD-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8">📅 План разработки</a></li>
<li><a href="#%D1%83%D1%87%D0%B0%D1%81%D1%82%D0%B8%D0%B5-%D0%B2-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B5">🤝 Участие в разработке</a></li>
<li><a href="#%D0%BA%D0%BE%D0%BD%D1%82%D0%B0%D0%BA%D1%82%D1%8B">📬 Контакты</a></li>
</ul>
<hr>
<h2>🚀 Обзор</h2>
<p><strong>MMO_RPG</strong> — это консольная RPG, где вы:</p>
<ul>
<li>Создаёте персонажа с характеристиками (здоровье, урон, золото, уровень, инвентарь, квесты).</li>
<li>Сражаетесь с <strong>монстрами</strong> (гоблины, волки, драконы) с уникальными характеристиками и наградами.</li>
<li>Выполняете <strong>квесты</strong> (убийство монстров, сбор предметов) за золото и предметы.</li>
<li>Покупаете предметы в магазине или торгуете на <strong>маркетплейсе</strong>.</li>
<li>Управляете инвентарем, используя предметы или открывая кейсы.</li>
<li>Используете <strong>редактор данных</strong> для добавления или изменения предметов, монстров, квестов и категорий.</li>
</ul>
<p>Все данные хранятся в JSON, что упрощает расширение игры. Редактор <code>editor.py</code> делает настройку контента удобной и безопасной.</p>
<hr>
<h2>🛠️ Установка</h2>
<h3>Требования</h3>
<ul>
<li><strong>Python 3.x</strong> 🐍</li>
<li>Текстовый редактор или IDE (например, <em>VS Code</em>, <em>PyCharm</em>)</li>
<li>Внешние библиотеки не нужны — только стандартная библиотека Python.</li>
</ul>
<h3>Шаги установки</h3>
<ol>
<li>Склонируйте репозиторий:<pre><code class="language-bash">git clone &lt;URL-репозитория&gt;
</code></pre>
</li>
<li>Перейдите в папку проекта:<pre><code class="language-bash">cd mmo_rpg
</code></pre>
</li>
<li>Проверьте наличие файлов:
Файл | Описание
-- | --
main.py | Основной игровой цикл
txt_database.py | Класс для работы с JSON
game_items.json | Данные о предметах, монстрах, квестах
base.json | Данные игроков и маркетплейса
editor.py | Редактор данных для game_items.json
README.txt | Базовая документация


<hr>
<h2>💾 Формат данных</h2>
<h3>base.json</h3>
<p>Хранит данные игроков и маркетплейс. Пример:</p>
<pre><code class="language-json">{
  "1": {
    "username": "Игрок1",
    "gold": 50,
    "damage": 15,
    "lvl": 2,
    "health": 95,
    "inventory": ["Лекарство", "Кейс"],
    "quests": {
      "quest1": {
        "progress": 2,
        "completed": false
      }
    }
  },
  "marketplace": [
    {
      "slot_id": 1,
      "item": "Бинт",
      "seller_id": "1",
      "price": 5,
      "buyer_id": null
    }
  ]
}
</code></pre>
<h3>game_items.json</h3>
<p>Описывает предметы, монстров и квесты. Пример:</p>
<pre><code class="language-json">{
  "SHOP": {
    "Лекарство": 20,
    "Бинт": 10
  },
  "HEALTH_ITEMS": {
    "Лекарство": 10,
    "Бинт": 5
  },
  "DAMAGE_ITEMS": {
    "Чистка_Оружия": 3,
    "Автомат_Ак-47": 15
  },
  "TREASURES": {
    "Сокровище_1": 200
  },
  "MONSTERS": {
    "Гоблин": {
      "base_health": 50,
      "base_damage": 5,
      "gold_reward": 10,
      "item_drops": [
        {"item": "Бинт", "chance": 0.3},
        {"item": "Мусор", "chance": 0.7}
      ],
      "description": "Маленький, но хитрый гоблин!"
    }
  },
  "QUESTS": {
    "quest1": {
      "description": "Очисти лес от гоблинов!",
      "type": "kill_monster",
      "target": "Гоблин",
      "amount": 5,
      "rewards": {
        "gold": 50,
        "items": ["Лекарство"]
      }
    }
  }
}
</code></pre>
<hr>
<h2>🖌️ Редактор данных</h2>
<p>Файл <code>editor.py</code> позволяет управлять содержимым <code>game_items.json</code>. Используйте его для добавления или редактирования предметов, монстров, квестов и создания новых категорий (например, <code>LOCATIONS</code>).</p>
<h3>Запуск редактора</h3>
<pre><code class="language-bash">python3 editor.py
</code></pre>
<h3>Возможности</h3>
<ul>
<li><strong>Добавление предметов</strong>: В категории <code>SHOP</code>, <code>HEALTH_ITEMS</code>, <code>DAMAGE_ITEMS</code>, <code>TREASURES</code>. Показывает существующие предметы и проверяет уникальность.</li>
<li><strong>Добавление монстров</strong>: Указывайте здоровье, урон, награды, дроп и описание. Проверяет уникальность имени.</li>
<li><strong>Добавление квестов</strong>: Указывайте ID, описание, тип (<code>kill_monster</code>, <code>collect_item</code>), цель, количество и награды. Проверяет уникальность ID.</li>
<li><strong>Редактирование</strong>: Изменяйте существующие предметы, монстров, квесты.</li>
<li><strong>Создание категорий</strong>: Добавляйте новые категории (например, <code>LOCATIONS</code>) для будущих механик.</li>
<li><strong>Добавление/редактирование данных в категориях</strong>: Вводите данные в формате JSON.</li>
<li><strong>Просмотр данных</strong>: Отображение всех категорий и элементов.</li>
</ul>
<h3>Пример использования</h3>
<pre><code>--- Редактор данных MMO_RPG ---
Текущие категории: SHOP, HEALTH_ITEMS, DAMAGE_ITEMS, TREASURES, MONSTERS, QUESTS
1. Добавить предмет
2. Редактировать предмет
3. Добавить монстра
4. Редактировать монстра
5. Добавить квест
6. Редактировать квест
7. Создать новую категорию
8. Добавить данные в категорию
9. Редактировать данные в категории
10. Показать все данные
0. Сохранить и выйти
Выбор: 5
Текущие квесты:
- quest1: {'description': 'Очисти лес от гоблинов!', ...}
Введите ID квеста: quest4
Введите описание квеста: Собери бинты
Введите тип квеста: collect_item
Введите цель: Бинт
Введите количество: 3
Введите награду в золоте: 30
Добавить предмет в награду? (да/нет): да
Название предмета: Лекарство
Добавить предмет в награду? (да/нет): нет
Квест quest4 добавлен
</code></pre>
<h3>Советы</h3>
<ul>
<li>Вводите корректные числа (положительные для цен, здоровья, урона).</li>
<li>Сумма вероятностей дропа монстров должна быть равна 1.</li>
<li>Используйте опцию "10" для просмотра всех данных перед редактированием.</li>
<li>Подтверждайте сохранение изменений (да/нет).</li>
</ul>
<hr>
<h2>✨ Добавление новых функций</h2>
<h3>Новые предметы, монстры, квесты</h3>
<ol>
<li>Запустите <code>editor.py</code>:<pre><code class="language-bash">python3 editor.py
</code></pre>
</li>
<li>Выберите опцию для добавления/редактирования:<ul>
<li><strong>Предметы</strong>: В <code>SHOP</code> (цена), <code>HEALTH_ITEMS</code>/<code>DAMAGE_ITEMS</code> (эффект), <code>TREASURES</code> (ценность).</li>
<li><strong>Монстры</strong>: В <code>MONSTERS</code> (здоровье, урон, награды, дроп, описание).</li>
<li><strong>Квесты</strong>: В <code>QUESTS</code> (ID, описание, тип, цель, количество, награды).</li>
</ul>
</li>
<li>Пример нового квеста:<pre><code class="language-json">"quest4": {
  "description": "Собери бинты для лекаря!",
  "type": "collect_item",
  "target": "Бинт",
  "amount": 3,
  "rewards": {
    "gold": 30,
    "items": ["Лекарство"]
  }
}
</code></pre>
</li>
</ol>
<h3>Изменение механик</h3>
<ul>
<li><strong>Квесты</strong>: Добавьте новые типы (например, <code>visit_location</code>) в <code>check_quest_progress()</code>.</li>
<li><strong>Сражения</strong>: Включите критические удары в <code>battle()</code>.</li>
<li><strong>Маркетплейс</strong>: Добавьте аукционы или торг.</li>
</ul>
<blockquote>
<p>💡 <strong>Совет</strong>: Используйте <code>editor.py</code> для безопасного редактирования <code>game_items.json</code>.</p>
</blockquote>
<hr>
<h2>📅 План разработки</h2>
<p>✅ <strong>Разнообразие монстров</strong> и <strong>квесты</strong> реализованы!</p>
<h3>🥇 Высокий приоритет</h3>
<ol>
<li><strong>Система локаций</strong> 🗺️<ul>
<li>Хранить локации в <code>game_items.json</code> (раздел <code>LOCATIONS</code>).</li>
<li>Реализовать перемещение по сетке 5x5 с уникальными монстрами и событиями.</li>
<li>Добавить квесты типа <code>visit_location</code>.</li>
</ul>
</li>
<li><strong>Система опыта (XP)</strong> 🌟<ul>
<li>Очки опыта за бои (<code>monster_health // 2</code>).</li>
<li>Пороги для уровней (<code>100 * lvl</code>).</li>
</ul>
</li>
</ol>
<h3>🥈 Средний приоритет</h3>
<ol start="3">
<li><strong>Статусные эффекты</strong> ☠️<ul>
<li>Эффекты ("Яд": -2 здоровья за 3 хода) в <code>battle()</code>.</li>
</ul>
</li>
<li><strong>Система крафта</strong> ⚒️<ul>
<li>Рецепты (<code>Супер_Зелье: ["Лекарство", "Лекарство"]</code>).</li>
</ul>
</li>
<li><strong>Случайные события</strong> 🎲<ul>
<li>События вне боёв (ловушка, находка) с 20% шансом.</li>
</ul>
</li>
</ol>
<h3>🥉 Низкий приоритет</h3>
<ol start="6">
<li><strong>Графический интерфейс (GUI)</strong> 🖥️<ul>
<li>Переход на <code>tkinter</code>.</li>
</ul>
</li>
<li><strong>Система торговли</strong> 💰<ul>
<li>Улучшение маркетплейса (аукционы).</li>
</ul>
</li>
<li><strong>Локализация</strong> 🌍<ul>
<li>Тексты в словаре, выбор языка.</li>
</ul>
</li>
<li><strong>Достижения</strong> 🏆<ul>
<li>Отслеживание в <code>base.json</code>.</li>
</ul>
</li>
<li><strong>Прочность предметов</strong> 🔧<ul>
<li>Счётчик использований.</li>
</ul>
</li>
<li><strong>Звуковые эффекты</strong> 🎵<ul>
<li>Звуки через <code>pygame</code>.</li>
</ul>
</li>
</ol>
<hr>
<h2>🤝 Участие в разработке</h2>
<p>Присоединяйтесь! 🚀</p>
<ol>
<li>Сделайте форк репозитория.</li>
<li>Создайте ветку: <code>git checkout -b feature/ваша-фича</code>.</li>
<li>Внесите и протестируйте изменения.</li>
<li>Зафиксируйте: <code>git commit -m "Добавлена система локаций"</code>.</li>
<li>Отправьте: <code>git push origin feature/ваша-фича</code>.</li>
<li>Откройте pull request.</li>
</ol>
<p><strong>Требования</strong>:</p>
<ul>
<li>Следуйте PEP 8.</li>
<li>Обновляйте документацию (<code>README.txt</code>, вики).</li>
<li>Сохраняйте валидность JSON.</li>
<li>Тестируйте изменения.</li>
</ul>
<p>Ошибки и идеи — через GitHub Issues.</p>
<hr>
<h2>📬 Контакты</h2>
<ul>
<li><strong>Разработчик</strong>: GNOMIK</li>
<li><strong>GitHub</strong>: Используйте Issues.</li>
<li><strong>Email</strong>: Указан в <code>README.txt</code>.</li>
</ul>
<p>Спасибо за интерес к <strong>MMO_RPG</strong>! 🎉</p></body></html>🎮 MMO_RPG: Вики
Добро пожаловать в MMO_RPG — текстовую ролевую игру на Python! 🌟 Создавайте персонажей, сражайтесь с монстрами, выполняйте квесты, торгуйте на маркетплейсе и открывайте кейсы с сокровищами. Прогресс сохраняется в JSON-файлах, а редактор данных позволяет легко добавлять предметы, монстров, квесты и новые категории. Игра идеальна для начинающих разработчиков и любителей текстовых RPG! 🎭

📋 Содержание

[🚀 Обзор](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D0%BE%D0%B1%D0%B7%D0%BE%D1%80)
[🛠️ Установка](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0)
[🎲 Игровой процесс](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D0%B8%D0%B3%D1%80%D0%BE%D0%B2%D0%BE%D0%B9-%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81)
[📂 Структура проекта](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)
[💾 Формат данных](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)
[🖌️ Редактор данных](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D1%80%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%BE%D1%80-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)
[✨ Добавление новых функций](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BD%D0%BE%D0%B2%D1%8B%D1%85-%D1%84%D1%83%D0%BD%D0%BA%D1%86%D0%B8%D0%B9)
[📅 План разработки](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D0%BF%D0%BB%D0%B0%D0%BD-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8)
[🤝 Участие в разработке](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D1%83%D1%87%D0%B0%D1%81%D1%82%D0%B8%D0%B5-%D0%B2-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B5)
[📬 Контакты](https://github.com/GNOMIKo/MMO_RPG/wiki/Home/_edit#%D0%BA%D0%BE%D0%BD%D1%82%D0%B0%D0%BA%D1%82%D1%8B)