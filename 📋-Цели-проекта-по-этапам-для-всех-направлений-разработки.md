> [!NOTE]
> Обновлено 06.03.2026

![Версия](https://img.shields.io/badge/версия-0.0.1-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![css-3](https://img.shields.io/badge/css-3-blue)
![html-5](https://img.shields.io/badge/html-5-orange)

<details> <summary><strong>📁 Часть 1: Работа с фундаментом проекта</strong></summary>

> # "Каждая команда создаёт ветку для своего задания. Называем её по правилу: `feature_команда_что-делаем`. Например: `feature_core_hello`."
>
> ### Если в команде несколько участников - нужно совершить целенаправленные действия по заданию вместе - каждый в своем аккаунте, для того что бы `commit` был за каждым кто работает. 
> ### Пока это важно, по этому поделите полномочия так, что бы выполнить задачу в несколько коммитов!
>
**Теперь открываем редактор кода (VS Code) и делаем то, что написано в задании для вашей команды.**

<details> <summary><strong>Команда 🔰 Core Mechanics</strong></summary>

**Файл:** `js/core.js`
**Код:**
```javascript
function helloCore() {
    console.log("Core Mechanics ready");
}
```
**Действия:**
1. Создать папку `js`, если её нет
2. Создать файл `core.js` внутри `js`
3. Вставить код
4. Открыть `index.html` и после строки `<script src="js/main.js"></script>` добавить:
   ```html
   <script src="js/core.js"></script>
   ```
5. Открыть `js/main.js` и в самом конце добавить:
   ```javascript
   helloCore();
   ```
</details>

<details> <summary><strong>Команда 📈 Game State & UI</strong></summary>

**Файл:** `js/ui.js`
**Код:**
```javascript
function helloUI() {
    console.log("UI ready");
}
```
**Действия:**
1. Создать файл `js/ui.js`
2. Вставить код
3. В `index.html` подключить `ui.js` **после** `main.js`
4. В `main.js` вызвать `helloUI();`


</details>

<details> <summary><strong>Команда 🤖 AI & Balance</strong></summary>

**Файл:** `js/ai.js`
**Код:**
```javascript
function helloAI() {
    console.log("AI ready");
}
```
**Действия:**
1. Создать файл `js/ai.js`
2. Вставить код
3. В `index.html` подключить `ai.js`
4. В `main.js` вызвать `helloAI();`


</details>

<details> <summary><strong>Команда 🎨 Assets & Graphics</strong></summary>

**Задание:** Создать заглушку для графики
**Действия:**
1. Создать папку `assets/images/`
2. Создать простую картинку (можно в Paint нарисовать квадрат 64x64) или скачать любую иконку
3. Сохранить как `placeholder.png` в `assets/images/`
4. В `index.html` после скриптов добавить:
   ```html
   <img src="assets/images/placeholder.png" alt="placeholder" style="display:none;" id="testImage">
   ```
5. Создать файл `js/graphics.js` с функцией:
   ```javascript
   function helloGraphics() {
       const img = document.getElementById('testImage');
       if (img.complete) {
           console.log("Assets & Graphics ready 🖼️ (изображение загружено)");
       } else {
           console.log("Assets & Graphics ready 🖼️");
       }
   }
   ```
6. Подключить `graphics.js` в `index.html` и вызвать `helloGraphics()` в `main.js`

</details>

<details> <summary><strong>Команда 🎼 Sound & Effects</strong></summary>

**Задача:** Создать структуру для звуков и проверить загрузку аудио.

**Детали:**
1. Создать папку `assets/sounds/`
2. Найти любой бесплатный короткий звук (можно с freesound.org) и сохранить как `click.mp3` в созданную папку
3. В `index.html` добавить скрытый аудиоэлемент:
   ```html
   <audio id="testSound" src="assets/sounds/click.mp3" preload="auto"></audio>
   ```
4. Создать файл `js/sound.js` с функцией:
   ```javascript
   function helloSound() {
       const audio = document.getElementById('testSound');
       console.log("Sound & Effects ready 🔊 (звук загружен: " + !!audio + ")");
   }
   ```
5. Подключить `sound.js` в `index.html` и вызвать `helloSound()` в `main.js`
</details>

<details> <summary><strong>Команда 💼 Integration & QA</strong></summary>

**Задание:** Координация и проверка
**Действия:**
1. Создать в папке `js` еще 3 папки - `core`, `config`, `ui`, 
2. Создать файл `README.md` (в папке `js` и в каждой пустой новой папке)
3. Заполнить `README.md` в каждой из папок > `core` - `core.js`, `ai.js` > `ui` - `ui.js`
3. Объявить другим командам (лидам команд) о том что нужно перенести новые их файлы в эти папки
3. Убедиться, что все задания выполнены и не вызывают ошибок
4. После выполнения всех задач проверить в браузере, что в консоли (F12) видны все 6 приветствий
5. Создать файл `js/qa.js` с функцией:
   ```javascript
   function helloQA() {
       console.log("Integration & QA ready ✅");
   }
   ```
   Подключить и вызвать его последним в `main.js`

</details>
</details>


---

> [!NOTE]
> Обновлено [09.03.2026]

![Версия](https://img.shields.io/badge/версия-0.0.2-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-blue)
![git](https://img.shields.io/badge/git-flow-orange)

<details>
<summary><strong>📁 Часть 2: Первые рисунки на canvas</strong></summary>

> # "Сегодня каждый нарисует свой первый элемент игры на canvas. Мы создадим общую сцену, где появятся игрок, деревья, враги и интерфейс."

> ### В этот раз у каждой команды будет несколько маленьких задач, чтобы каждый участник сделал свой коммит. Работаем строго по принципу: одна ветка — один участник — одна функция!
>
> **Важно:** Перед началом работы обязательно обновляем `develop`!


**Теперь открываем редактор кода (VS Code) и выполняем задания для своей команды.**

<details>
<summary><strong>Команда 🔰 Core Mechanics</strong></summary>

**Файл:** `js/core.js`

### Задания для команды (2-3 человека):

#### Участник 1: Тело игрока
**Файл:** `js/core.js`
**Код для добавления:**
```javascript
// Функция для рисования тела игрока (жёлтый круг)
window.drawPlayerBody = function(ctx, x, y) {
    // TODO: Жёлтый круг радиусом 15 в точке (x, y)
    // Используй: fillStyle = 'yellow', beginPath, arc, fill
    // 👇 Твой код здесь
    
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-player-body`
2. Добавить функцию в `core.js`
3. Проверить, добавив временный вызов в консоли или в `main.js`
4. Закоммитить и открыть PR

#### Участник 2: Глаза игрока
**Файл:** `js/core.js`
**Код для добавления:**
```javascript
// Функция для рисования глаз игрока
window.drawPlayerEyes = function(ctx, x, y) {
    // TODO: Два белых круга радиусом 3 на (x-5, y-5) и (x+5, y-5)
    // TODO: Два чёрных круга радиусом 1.5 внутри них
    // 👇 Твой код здесь
    
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-player-eyes`
2. Добавить функцию в `core.js`
3. Проверить работу
4. Закоммитить и открыть PR

#### Участник 3: Полный игрок (если 3 человека)
**Файл:** `js/core.js`
**Код для добавления:**
```javascript
// Функция для рисования полного игрока
window.drawPlayer = function(ctx, x, y) {
    // TODO: Вызвать drawPlayerBody и drawPlayerEyes
    window.drawPlayerBody(ctx, x, y);
    window.drawPlayerEyes(ctx, x, y);
    
    // Бонус: добавить улыбку
    // ctx.beginPath();
    // ctx.arc(x, y+5, 8, 0.1, Math.PI - 0.1);
    // ctx.strokeStyle = 'black';
    // ctx.stroke();
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-player-complete`
2. Добавить функцию в `core.js`
3. Проверить, что игрок рисуется целиком
4. Закоммитить и открыть PR

</details>

<details>
<summary><strong>Команда 📈 Game State & UI</strong></summary>

**Файл:** `js/ui.js`

### Задания для команды (2-3 человека):

#### Участник 1: Полоска здоровья
**Файл:** `js/ui.js`
**Код для добавления:**
```javascript
// Функция для рисования полоски здоровья
window.drawHealthBar = function(ctx, x, y, healthPercent) {
    const barWidth = 200;
    const barHeight = 20;
    const fillWidth = (healthPercent / 100) * barWidth;
    
    // TODO: Нарисовать красный прямоугольник шириной fillWidth
    // TODO: Нарисовать чёрную обводку вокруг всей полоски
    // 👇 Твой код здесь
    ctx.fillStyle = 'red';
    ctx.fillRect(x, y, fillWidth, barHeight);
    
    ctx.strokeStyle = 'black';
    ctx.strokeRect(x, y, barWidth, barHeight);
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-health-bar`
2. Добавить функцию в `ui.js`
3. Проверить: `drawHealthBar(ctx, 10, 10, 75)`
4. Закоммитить и открыть PR

#### Участник 2: Полоска голода
**Файл:** `js/ui.js`
**Код для добавления:**
```javascript
// Функция для рисования полоски голода
window.drawHungerBar = function(ctx, x, y, hungerPercent) {
    const barWidth = 200;
    const barHeight = 20;
    const fillWidth = (hungerPercent / 100) * barWidth;
    
    // TODO: Нарисовать зелёный прямоугольник шириной fillWidth
    // TODO: Нарисовать чёрную обводку вокруг всей полоски
    // 👇 Твой код здесь
    ctx.fillStyle = 'green';
    ctx.fillRect(x, y, fillWidth, barHeight);
    
    ctx.strokeStyle = 'black';
    ctx.strokeRect(x, y, barWidth, barHeight);
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-hunger-bar`
2. Добавить функцию в `ui.js`
3. Проверить: `drawHungerBar(ctx, 10, 35, 60)`
4. Закоммитить и открыть PR

#### Участник 3: Текст и объединение
**Файл:** `js/ui.js`
**Код для добавления:**
```javascript
// Функция для подписей
window.drawBarText = function(ctx, x, y, label, value) {
    // TODO: Написать текст вида "HP: 75" справа от полоски
    ctx.font = '14px Arial';
    ctx.fillStyle = 'black';
    ctx.fillText(`${label}: ${value}`, x + 210, y + 15);
}

// Общая функция для интерфейса
window.drawHungerHealth = function(ctx, hunger, health) {
    const startX = 10;
    const startY = 10;
    const barHeight = 20;
    
    // Рисуем здоровье
    window.drawHealthBar(ctx, startX, startY, health);
    window.drawBarText(ctx, startX, startY, 'HP', health);
    
    // Рисуем голод
    window.drawHungerBar(ctx, startX, startY + barHeight + 5, hunger);
    window.drawBarText(ctx, startX, startY + barHeight + 5, 'Hunger', hunger);
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-ui-complete`
2. Добавить функции в `ui.js`
3. Проверить: `drawHungerHealth(ctx, 75, 60)`
4. Закоммитить и открыть PR

</details>

<details>
<summary><strong>Команда 🤖 AI & Balance</strong></summary>

**Файл:** `js/ai.js`

### Задания для команды (2-3 человека):

#### Участник 1: Паук
**Файл:** `js/ai.js`
**Код для добавления:**
```javascript
// Функция для рисования паука
window.drawSpider = function(ctx, x, y) {
    // TODO: Красный круг радиусом 15 в точке (x, y)
    // 👇 Твой код здесь
    ctx.fillStyle = 'red';
    ctx.beginPath();
    ctx.arc(x, y, 15, 0, Math.PI * 2);
    ctx.fill();
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-spider`
2. Добавить функцию в `ai.js`
3. Проверить: `drawSpider(ctx, 300, 200)`
4. Закоммитить и открыть PR

#### Участник 2: Гончая
**Файл:** `js/ai.js`
**Код для добавления:**
```javascript
// Функция для рисования гончей
window.drawHound = function(ctx, x, y) {
    // TODO: Коричневый круг радиусом 15 в точке (x, y)
    // 👇 Твой код здесь
    ctx.fillStyle = 'brown';
    ctx.beginPath();
    ctx.arc(x, y, 15, 0, Math.PI * 2);
    ctx.fill();
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-hound`
2. Добавить функцию в `ai.js`
3. Проверить: `drawHound(ctx, 600, 350)`
4. Закоммитить и открыть PR

#### Участник 3: Глаза для врагов
**Файл:** `js/ai.js`
**Код для добавления:**
```javascript
// Функция для рисования глаз врага
window.drawEnemyEyes = function(ctx, x, y) {
    // TODO: Два белых круга радиусом 4 на (x-5, y-5) и (x+5, y-5)
    // TODO: Два чёрных круга радиусом 2 внутри них
    // 👇 Твой код здесь
    
}

// Общая функция для врагов
window.drawEnemy = function(ctx, x, y, type) {
    if (type === 'spider') {
        window.drawSpider(ctx, x, y);
    } else if (type === 'hound') {
        window.drawHound(ctx, x, y);
    }
    window.drawEnemyEyes(ctx, x, y);
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-enemy-eyes`
2. Добавить функции в `ai.js`
3. Проверить оба типа врагов
4. Закоммитить и открыть PR

</details>

<details>
<summary><strong>Команда 🎨 Assets & Graphics</strong></summary>

**Файл:** `js/graphics.js`

### Задания для команды (2-3 человека):

#### Участник 1: Ствол дерева
**Файл:** `js/graphics.js`
**Код для добавления:**
```javascript
// Функция для рисования ствола дерева
window.drawTreeTrunk = function(ctx, x, y) {
    // TODO: Коричневый прямоугольник 10x40
    // Подсказка: ствол должен быть центрирован по x, поэтому x-5
    // 👇 Твой код здесь
    ctx.fillStyle = 'brown';
    ctx.fillRect(x - 5, y - 20, 10, 40);
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-tree-trunk`
2. Добавить функцию в `graphics.js`
3. Проверить: `drawTreeTrunk(ctx, 200, 300)`
4. Закоммитить и открыть PR

#### Участник 2: Верхушка кроны
**Файл:** `js/graphics.js`
**Код для добавления:**
```javascript
// Функция для рисования верхушки кроны
window.drawTreeTop = function(ctx, x, y) {
    // TODO: Зелёный круг радиусом 15 в точке (x, y-30)
    // 👇 Твой код здесь
    ctx.fillStyle = 'green';
    ctx.beginPath();
    ctx.arc(x, y - 30, 15, 0, Math.PI * 2);
    ctx.fill();
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-tree-top`
2. Добавить функцию в `graphics.js`
3. Проверить: `drawTreeTop(ctx, 200, 300)`
4. Закоммитить и открыть PR

#### Участник 3: Боковые части кроны
**Файл:** `js/graphics.js`
**Код для добавления:**
```javascript
// Функция для рисования боковых частей кроны
window.drawTreeSides = function(ctx, x, y) {
    // TODO: Два зелёных круга радиусом 12
    // Левый: (x-10, y-20)
    // Правый: (x+10, y-20)
    // 👇 Твой код здесь
    ctx.fillStyle = 'green';
    
    ctx.beginPath();
    ctx.arc(x - 10, y - 20, 12, 0, Math.PI * 2);
    ctx.fill();
    
    ctx.beginPath();
    ctx.arc(x + 10, y - 20, 12, 0, Math.PI * 2);
    ctx.fill();
}

// Общая функция для дерева
window.drawTree = function(ctx, x, y) {
    window.drawTreeTrunk(ctx, x, y);
    window.drawTreeTop(ctx, x, y);
    window.drawTreeSides(ctx, x, y);
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-tree-sides`
2. Добавить функции в `graphics.js`
3. Проверить полное дерево
4. Закоммитить и открыть PR

</details>

<details>
<summary><strong>Команда 🎼 Sound & Effects</strong></summary>

**Файл:** `js/effects.js`

### Задания для команды (2-3 человека):

#### Участник 1: Вертикальные искры
**Файл:** `js/effects.js`
**Код для добавления:**
```javascript
// Функция для рисования вертикальных искр
window.drawVerticalSparks = function(ctx, x, y) {
    // TODO: Две жёлтые линии: вверх и вниз от точки
    // Толщина линий: 2px
    // 👇 Твой код здесь
    ctx.strokeStyle = 'yellow';
    ctx.lineWidth = 2;
    
    // Вверх
    ctx.beginPath();
    ctx.moveTo(x, y);
    ctx.lineTo(x, y - 20);
    ctx.stroke();
    
    // Вниз
    ctx.beginPath();
    ctx.moveTo(x, y);
    ctx.lineTo(x, y + 20);
    ctx.stroke();
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-vertical-sparks`
2. Добавить функцию в `effects.js`
3. Проверить: `drawVerticalSparks(ctx, 450, 250)`
4. Закоммитить и открыть PR

#### Участник 2: Горизонтальные искры
**Файл:** `js/effects.js`
**Код для добавления:**
```javascript
// Функция для рисования горизонтальных искр
window.drawHorizontalSparks = function(ctx, x, y) {
    // TODO: Две жёлтые линии: влево и вправо от точки
    // Толщина линий: 2px
    // 👇 Твой код здесь
    ctx.strokeStyle = 'yellow';
    ctx.lineWidth = 2;
    
    // Влево
    ctx.beginPath();
    ctx.moveTo(x, y);
    ctx.lineTo(x - 20, y);
    ctx.stroke();
    
    // Вправо
    ctx.beginPath();
    ctx.moveTo(x, y);
    ctx.lineTo(x + 20, y);
    ctx.stroke();
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-horizontal-sparks`
2. Добавить функцию в `effects.js`
3. Проверить: `drawHorizontalSparks(ctx, 450, 250)`
4. Закоммитить и открыть PR

#### Участник 3: Общий эффект
**Файл:** `js/effects.js`
**Код для добавления:**
```javascript
// Функция для полного эффекта подбора
window.drawPickupEffect = function(ctx, x, y) {
    // TODO: Вызвать обе функции искр
    window.drawVerticalSparks(ctx, x, y);
    window.drawHorizontalSparks(ctx, x, y);
    
    // Бонус: добавить маленькие кружки на концах
    ctx.fillStyle = 'yellow';
    for (let i = 0; i < 4; i++) {
        const angle = (i * Math.PI / 2);
        const sparkX = x + Math.cos(angle) * 20;
        const sparkY = y + Math.sin(angle) * 20;
        
        ctx.beginPath();
        ctx.arc(sparkX, sparkY, 3, 0, Math.PI * 2);
        ctx.fill();
    }
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-pickup-effect`
2. Добавить функцию в `effects.js`
3. Проверить полный эффект
4. Закоммитить и открыть PR

</details>

<details>
<summary><strong>Команда 💼 Integration & QA</strong></summary>

**Файлы:** `js/main.js`, `index.html`

### Задания для команды (2-3 человека):

#### Участник 1: Canvas и основа
**Файл:** `index.html` и `js/main.js`
**Код для добавления в `index.html`:**
```html
<!-- Добавить canvas перед подключением скриптов -->
<canvas id="gameCanvas" width="800" height="600" style="border:1px solid black; display: block; margin: 0 auto;"></canvas>
```

**Код для добавления в `js/main.js`:**
```javascript
// Получаем canvas и контекст
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

// Игровой цикл
function gameLoop() {
    // Очищаем canvas
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    
    // Здесь будут вызовы функций отрисовки
    
    requestAnimationFrame(gameLoop);
}

// Запускаем игру
gameLoop();
```
**Действия:**
1. Создать ветку `feature/вашеимя-canvas-setup`
2. Добавить canvas в `index.html`
3. Добавить основу в `main.js`
4. Проверить, что canvas отображается
5. Закоммитить и открыть PR

#### Участник 2: Сборка сцены (часть 1)
**Файл:** `js/main.js`
**Код для добавления в `gameLoop`:**
```javascript
function gameLoop() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    
    // Рисуем задний план (деревья)
    drawTree(ctx, 200, 300);
    drawTree(ctx, 500, 400);
    
    // Рисуем игрока
    drawPlayer(ctx, 400, 300);
    
    requestAnimationFrame(gameLoop);
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-scene-part1`
2. Обновить `main.js`
3. Проверить, что деревья и игрок рисуются
4. Закоммитить и открыть PR

#### Участник 3: Сборка сцены (часть 2)
**Файл:** `js/main.js`
**Код для добавления в `gameLoop`:**
```javascript
function gameLoop() {
    // ... 
    
    // Рисуем врагов
    drawEnemy(ctx, 300, 200, 'spider');
    drawEnemy(ctx, 600, 350, 'hound');
    
    // Рисуем эффекты
    drawPickupEffect(ctx, 450, 250);
    
    // Рисуем интерфейс ПОВЕРХ всего
    drawHungerHealth(ctx, 75, 60);
    
    requestAnimationFrame(gameLoop);
}
```
**Действия:**
1. Создать ветку `feature/вашеимя-scene-part2`
2. Обновить `main.js`
3. Проверить полную сцену
4. Закоммитить и открыть PR

#### Дополнительные задачи для команды QA:
- Проверить все PR других команд на работоспособность
- Убедиться, что функции используют `window.`
- Помочь с Git при возникновении конфликтов
- После мержа всех PR проверить финальную версию

</details>

</details>

---

> [!NOTE]
> Обновлено 22.03.2026

![Версия](https://img.shields.io/badge/версия-0.0.3-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![css-3](https://img.shields.io/badge/css-3-blue)
![html-5](https://img.shields.io/badge/html-5-orange)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![git](https://img.shields.io/badge/git-flow-white)

<details> <summary><strong>📁 Часть 3: Работа с формированием проекта</strong></summary>

---
# 📋 **Новый этап: Формирование структуры проекта**

## **Общая структура проекта**

```
Don-t-Starve/
├── index.html
├── assets/
│   ├── images/          # PNG картинки для игры
│   └── audio/
│       ├── sounds/      # Звуковые эффекты
│       └── music/       # Музыка
├── js/
│   ├── config/
│   ├── core/
│   ├── state/
│   ├── ui/
│   ├── tests/
│   └── audio/
└── .github/
    └── ISSUE_TEMPLATE/
        └── task_completion.md
```

---

<details>
<summary><strong>📁 Команда 🔰 Core Mechanics (3 человека)</strong></summary>

**Задача:** Создать базовую структуру для игровой логики

**Файл:** `js/core/core.js`

**Код:**
```javascript
function helloCore() {
    console.log("⚙️ Core Mechanics ready");
    return { status: "ready", module: "core" };
}

// Функция для игрового цикла (заглушка)
window.startGameLoop = function() {
    console.log("🎮 Game loop initialized");
    return true;
};

// Функция для обновления игрового состояния
window.updateGame = function(deltaTime) {
    console.log("🔄 Game update: " + deltaTime);
};
```

**Действия для каждого участника:**

| Участник | Задача | Файлы для изменения |
|----------|--------|---------------------|
| **Участник 1** | Создать папку `js/core/`, создать файл `core.js`, вставить код | Создать: `js/core/core.js` |
| **Участник 2** | В `index.html` добавить подключение скрипта | Изменить: `index.html` |
| **Участник 3** | В `js/main.js` добавить вызов функций | Изменить: `js/main.js` |

**Подключение в `index.html`:**
```html
<script src="js/core/core.js"></script>
```

**Вызов в `js/main.js`:**
```javascript
helloCore();
window.startGameLoop();
```

**📝 Коммит:** `feat(core): add core mechanics structure`

</details>

---

<details>
<summary><strong>📁 Команда 📈 Game State (2-3 человека)</strong></summary>

**Задача:** Создать систему состояний игры

**Файл:** `js/state/state.js`

**Код:**
```javascript
function helloState() {
    console.log("📊 Game State ready");
}

// Начальное состояние игры
window.GameState = {
    isRunning: false,
    score: 0,
    level: 1,
    
    init: function() {
        this.isRunning = true;
        console.log("🎯 State initialized");
        return this;
    },
    
    getState: function() {
        return {
            running: this.isRunning,
            score: this.score,
            level: this.level
        };
    },
    
    updateScore: function(points) {
        this.score += points;
        console.log(`📈 Score updated: ${this.score}`);
    }
};

helloState();
```

**Действия для каждого участника:**

| Участник | Задача | Файлы для изменения |
|----------|--------|---------------------|
| **Участник 1** | Создать папку `js/state/`, создать файл `state.js`, вставить код | Создать: `js/state/state.js` |
| **Участник 2** | В `index.html` добавить подключение скрипта | Изменить: `index.html` |
| **Участник 3** | В `main.js` инициализировать состояние и добавить тестовый вызов | Изменить: `js/main.js` |

**Подключение в `index.html`:**
```html
<script src="js/state/state.js"></script>
```

**Вызов в `js/main.js`:**
```javascript
window.GameState.init();
console.log("Game state:", window.GameState.getState());
window.GameState.updateScore(10);
```

**📝 Коммит:** `feat(state): add game state management`

</details>

---

<details>
<summary><strong>📁 Команда 🎨 Graphics & Assets (2-3 человека)</strong></summary>

**Задача:** Настроить загрузку графических ресурсов и найти PNG файлы

**Файл:** `js/ui/graphics/assets.js`

**Код:**
```javascript
function helloGraphics() {
    console.log("🎨 Graphics & Assets ready");
}

// Загрузчик изображений
window.AssetLoader = {
    images: {},
    loadedCount: 0,
    totalImages: 0,
    
    registerImage: function(name, path) {
        this.totalImages++;
        const img = new Image();
        img.onload = () => {
            this.loadedCount++;
            console.log(`✅ Loaded: ${name} (${this.loadedCount}/${this.totalImages})`);
            if(this.loadedCount === this.totalImages) {
                console.log("🎉 All assets loaded!");
                if(this.onComplete) this.onComplete();
            }
        };
        img.onerror = () => {
            console.error(`❌ Failed to load: ${name} from ${path}`);
            this.loadedCount++;
        };
        img.src = path;
        this.images[name] = img;
    },
    
    getImage: function(name) {
        return this.images[name];
    },
    
    onComplete: null
};

helloGraphics();
```

**Поиск PNG файлов для каждого участника:**

| Участник | Задача | Источники | Имена файлов |
|----------|--------|-----------|--------------|
| **Участник 1** | Найти PNG иконки персонажей | [OpenGameArt](https://opengameart.org/)<br>[Itch.io](https://itch.io/game-assets/free)<br>[Kenney](https://kenney.nl/assets) | `player.png`<br>`enemy.png` |
| **Участник 2** | Найти PNG для объектов мира | [OpenGameArt](https://opengameart.org/)<br>[Craftpix](https://craftpix.net/freebies/) | `tree.png`<br>`berry.png`<br>`ground.png` |
| **Участник 3** | Найти PNG для UI элементов | [Flaticon](https://www.flaticon.com/)<br>[GameIcons](https://game-icons.net/) | `button.png`<br>`panel.png`<br>`icon_health.png` |

**Создать структуру:**
```
assets/images/
├── player.png      # 32x32 или 64x64
├── enemy.png       # 32x32
├── tree.png        # 48x48
├── berry.png       # 32x32
├── ground.png      # 800x600 (тайл или текстура)
├── button.png      # 90x35
└── panel.png       # 800x60
```

**Действия:**

| Участник | Задача | Файлы для изменения |
|----------|--------|---------------------|
| **Участник 1** | Создать папки `assets/images/`, добавить свои PNG | Создать: `assets/images/player.png`, `assets/images/enemy.png` |
| **Участник 2** | Добавить PNG окружения, создать `assets.js` | Создать: `js/ui/graphics/assets.js`<br>Добавить: `assets/images/tree.png`, `berry.png`, `ground.png` |
| **Участник 3** | Добавить UI PNG, подключить скрипт в `index.html` | Добавить: `assets/images/button.png`, `panel.png`<br>Изменить: `index.html` |

**Подключение в `index.html`:**
```html
<script src="js/ui/graphics/assets.js"></script>
```

**Вызов в `js/main.js`:**
```javascript
window.AssetLoader.registerImage('player', 'assets/images/player.png');
window.AssetLoader.registerImage('tree', 'assets/images/tree.png');
window.AssetLoader.onComplete = () => console.log('Ready to render!');
```

**📝 Коммит:** `feat(graphics): add asset loader and placeholder images`

</details>

---

<details>
<summary><strong>📁 Команда 🎼 Sound & Effects (2-3 человека)</strong></summary>

**Задача:** Настроить аудио систему и найти звуковые файлы

**Файл:** `js/audio/sound.js`

**Код:**
```javascript
function helloSound() {
    console.log("🔊 Sound & Effects ready");
}

window.SoundManager = {
    sounds: {},
    loadedCount: 0,
    totalSounds: 0,
    
    registerSound: function(name, path) {
        this.totalSounds++;
        const audio = new Audio();
        audio.addEventListener('canplaythrough', () => {
            this.loadedCount++;
            console.log(`✅ Sound loaded: ${name} (${this.loadedCount}/${this.totalSounds})`);
        });
        audio.src = path;
        audio.load();
        this.sounds[name] = audio;
        console.log(`🔊 Sound registered: ${name}`);
    },
    
    play: function(name) {
        if(this.sounds[name]) {
            this.sounds[name].currentTime = 0;
            this.sounds[name].play().catch(e => console.log("Audio error:", e));
        } else {
            console.warn(`⚠️ Sound not found: ${name}`);
        }
    },
    
    setVolume: function(name, volume) {
        if(this.sounds[name]) {
            this.sounds[name].volume = Math.max(0, Math.min(1, volume));
        }
    }
};

helloSound();
```

**Поиск звуков для каждого участника:**

| Участник | Задача | Источники | Имена файлов |
|----------|--------|-----------|--------------|
| **Участник 1** | Найти звуки действий | [Freesound](https://freesound.org/)<br>[Zapsplat](https://www.zapsplat.com/)<br>Фильтр: "CC0" | `click.mp3`<br>`gather.mp3` |
| **Участник 2** | Найти звуки событий | [Pixabay Sound](https://pixabay.com/sound-effects/)<br>[Mixkit](https://mixkit.co/free-sound-effects/) | `hit.mp3`<br>`gameover.mp3`<br>`levelup.mp3` |
| **Участник 3** | Найти фоновую музыку | [Incompetech](https://incompetech.com/)<br>[Pixabay Music](https://pixabay.com/music/)<br>[OpenGameArt](https://opengameart.org/) | `ambient.mp3`<br>`battle.mp3` |

**Создать структуру:**
```
assets/audio/
├── sounds/
│   ├── click.mp3      # короткий (0.2-0.5 сек)
│   ├── gather.mp3     # короткий
│   ├── hit.mp3        # короткий
│   ├── gameover.mp3   # 2-3 сек
│   └── levelup.mp3    # 1-2 сек
└── music/
    ├── ambient.mp3    # фоновая, loop
    └── battle.mp3     # боевая, loop
```

**Действия:**

| Участник | Задача | Файлы для изменения |
|----------|--------|---------------------|
| **Участник 1** | Создать папки `assets/audio/sounds/`, добавить звуки действий | Создать: `assets/audio/sounds/click.mp3`, `gather.mp3` |
| **Участник 2** | Добавить звуки событий, создать `sound.js` | Добавить: `assets/audio/sounds/hit.mp3`, `gameover.mp3`, `levelup.mp3`<br>Создать: `js/audio/sound.js` |
| **Участник 3** | Добавить музыку, подключить скрипт в `index.html` | Добавить: `assets/audio/music/ambient.mp3`, `battle.mp3`<br>Изменить: `index.html` |

**Подключение в `index.html`:**
```html
<script src="js/audio/sound.js"></script>
```

**Вызов в `js/main.js`:**
```javascript
window.SoundManager.registerSound('click', 'assets/audio/sounds/click.mp3');
window.SoundManager.registerSound('gather', 'assets/audio/sounds/gather.mp3');
window.SoundManager.registerSound('hit', 'assets/audio/sounds/hit.mp3');
```

**📝 Коммит:** `feat(sound): add sound manager and audio assets`

</details>

---

<details>
<summary><strong>📁 Команда 🤖 AI & Logic (2-3 человека)</strong></summary>

**Задача:** Создать AI систему и игровую логику

**Файл:** `js/core/ai.js`

**Код:**
```javascript
function helloAI() {
    console.log("🤖 AI & Logic ready");
}

window.GameAI = {
    enemies: [],
    
    addEnemy: function(x, y, hp = 100) {
        const enemy = { 
            id: Date.now() + Math.random(),
            x: x, 
            y: y, 
            hp: hp,
            maxHp: hp
        };
        this.enemies.push(enemy);
        console.log(`👾 Enemy spawned at (${x}, ${y}) with ${hp} HP`);
        return enemy;
    },
    
    updateEnemies: function() {
        for(let i = 0; i < this.enemies.length; i++) {
            // Логика движения врагов (будет позже)
            console.log(`👾 Enemy ${i} position: (${this.enemies[i].x}, ${this.enemies[i].y})`);
        }
    },
    
    getEnemies: function() {
        return this.enemies;
    },
    
    damageEnemy: function(enemyId, damage) {
        const enemy = this.enemies.find(e => e.id === enemyId);
        if(enemy) {
            enemy.hp -= damage;
            console.log(`💥 Enemy damaged: ${enemy.hp}/${enemy.maxHp} HP`);
            if(enemy.hp <= 0) {
                this.removeEnemy(enemyId);
                return true; // enemy defeated
            }
        }
        return false;
    },
    
    removeEnemy: function(enemyId) {
        const index = this.enemies.findIndex(e => e.id === enemyId);
        if(index !== -1) {
            this.enemies.splice(index, 1);
            console.log(`☠️ Enemy defeated! Remaining: ${this.enemies.length}`);
        }
    },
    
    clearEnemies: function() {
        this.enemies = [];
        console.log("🧹 All enemies cleared");
    }
};

helloAI();
```

**Действия для каждого участника:**

| Участник | Задача | Файлы для изменения |
|----------|--------|---------------------|
| **Участник 1** | Создать папку `js/core/`, создать файл `ai.js`, вставить код | Создать: `js/core/ai.js` |
| **Участник 2** | В `index.html` добавить подключение скрипта | Изменить: `index.html` |
| **Участник 3** | В `main.js` добавить тестовых врагов и проверить работу | Изменить: `js/main.js` |

**Подключение в `index.html`:**
```html
<script src="js/core/ai.js"></script>
```

**Вызов в `js/main.js`:**
```javascript
// Тестовый спавн врагов
const enemy1 = window.GameAI.addEnemy(100, 100, 50);
const enemy2 = window.GameAI.addEnemy(300, 200, 75);
window.GameAI.updateEnemies();
console.log("Enemies count:", window.GameAI.getEnemies().length);
```

**📝 Коммит:** `feat(ai): add AI system with enemy management`

</details>

---

<details>
<summary><strong>📁 Команда 💼 Integration & QA (2 человека)</strong></summary>

**Задача:** Координация, создание issue-шаблона и проверка всех модулей

**Файл 1:** `js/tests/qa.js`

**Код:**
```javascript
function helloQA() {
    console.log("✅ Integration & QA ready");
    
    // Проверка всех модулей
    const modules = [
        { name: "Core", check: () => typeof helloCore === 'function' },
        { name: "State", check: () => typeof helloState === 'function' },
        { name: "Graphics", check: () => typeof helloGraphics === 'function' },
        { name: "Sound", check: () => typeof helloSound === 'function' },
        { name: "AI", check: () => typeof helloAI === 'function' },
        { name: "UI", check: () => typeof helloUI === 'function' }
    ];
    
    let allLoaded = true;
    modules.forEach(module => {
        if(module.check()) {
            console.log(`✅ ${module.name} module loaded`);
        } else {
            console.error(`❌ ${module.name} module missing`);
            allLoaded = false;
        }
    });
    
    if(allLoaded) {
        console.log("🎉 All systems operational!");
    }
    
    return { allLoaded, modules };
}

helloQA();
```

**Файл 2:** Добавить новый ` issues ` в спринт и проект

Создайте issue для этого этапа с названием `stage 3` и добавьте исполнителем себя - тег `documentation`, веху и проект. Пригласите участников к заполнению через общую беседу в `discutions`.

---

# 📋 **Don't Starve Mini - Этап 1: Отслеживание выполнения задач**

---
```markdown
### ✅ Чек-лист выполнения задач

#### 🔰 Команда Core Mechanics
- [ ] Создан файл `js/core/core.js` с игровым циклом
- [ ] Создан файл `js/config/config.js` с настройками
- [ ] Создан файл `js/tests/core.test.js`
- [ ] PR создан и проверен

#### 🎨 Команда Assets & Graphics
- [ ] Создана структура папок `assets/images/`
- [ ] Найдены и добавлены PNG изображения (минимум 5 файлов)
- [ ] Создан файл `js/ui/graphics/assets.js` с загрузчиком
- [ ] Создан файл `js/ui/graphics/renderer.js` с отрисовкой
- [ ] PR создан и проверен

#### 📈 Команда Game State & UI
- [ ] Создан файл `js/state/state.js` с состояниями игры
- [ ] Создан файл `js/ui/ui.js` с UI панелью
- [ ] Создан файл `js/ui/input.js` с обработкой кликов
- [ ] PR создан и проверен

#### 🤖 Команда AI & Logic
- [ ] Создан файл `js/core/ai.js` с AI противником
- [ ] Создан файл `js/config/balance.js` с настройками баланса
- [ ] Создан файл `js/tests/ai.test.js`
- [ ] PR создан и проверен

#### 🎼 Команда Sound & Effects
- [ ] Создана структура папок `assets/audio/sounds/`
- [ ] Найдены и добавлены звуковые файлы (минимум 3)
- [ ] Создан файл `js/audio/sound.js` со звуковым движком
- [ ] Создан файл `js/audio/effects.js` с визуальными эффектами
- [ ] PR создан и проверен

#### 💼 Команда Integration & QA
- [ ] Создан файл `js/tests/qa.js` с QA модулем
- [ ] Проведена интеграция всех модулей в `js/main.js`
- [ ] Запущены тесты, все модули загружаются
- [ ] Создан данный Issue для отслеживания
```
---



**Результат проверки:**
```
✅ Core module loaded
✅ State module loaded
✅ Graphics module loaded
✅ Sound module loaded
✅ AI module loaded
✅ UI module loaded
🎉 All systems operational!
```

</details>

---

## 📌 Инструкция для команд

1. Создать ветку: `feature_название_команды`
2. Выполнить задачи из чек-листа
3. Создать PR в `develop`
4. Отметить галочки ✔️ (заменить `[ ]` на `[x]`)
5. Заполнить отчет в своем `<details>` блоке
6. В комментарии к Issue написать: `Команда [название] - PR готов`

---

**Создано:** 22.03.2026  
**Автор:** Команда Integration & QA
```

**Действия для каждого участника:**

| Участник | Задача | Файлы для изменения |
|----------|--------|---------------------|
| **Участник 1 (Координатор)** | Создать папку `js/tests/`, создать файл `qa.js` с кодом, подключить в `index.html` последним | Создать: `js/tests/qa.js`<br>Изменить: `index.html` |
| **Участник 2 (Тестировщик)** | Создать папку `.github/ISSUE_TEMPLATE/`, создать файл `task_completion.md`, создать issue для всех команд | Создать: `.github/ISSUE_TEMPLATE/task_completion.md`<br>Создать: **Issue** с шаблоном для каждой команды |

**Подключение в `index.html` (должен быть последним):**
```html
<script src="js/tests/qa.js"></script>
```

**Порядок подключения всех скриптов в `index.html`:**
```html
<script src="js/config/config.js"></script>
<script src="js/state/state.js"></script>
<script src="js/ui/graphics/assets.js"></script>
<script src="js/audio/sound.js"></script>
<script src="js/core/ai.js"></script>
<script src="js/core/core.js"></script>
<script src="js/ui/ui.js"></script>
<script src="js/tests/qa.js"></script>
<script src="js/main.js"></script>
```

**Задачи для QA команды:**

1. **Создать issue для каждой команды** с шаблоном `task_completion.md`:
   - Команда Core Mechanics
   - Команда Game State
   - Команда Graphics & Assets
   - Команда Sound & Effects
   - Команда AI & Logic

2. **Сообщить всем командам** в чате/комментариях:
   ```
   🚀 Команды, созданы issue для отчетности!
   
   После завершения своей задачи:
   1. Создайте Pull Request в ветку develop
   2. Заполните issue по шаблону
   3. Отметьте галочкой ✔️ выполненные пункты в чек-листе
   4. Отчитайтесь в комментариях к issue
   
   Ссылки на issue:
   - Core: [ссылка]
   - State: [ссылка]
   - Graphics: [ссылка]
   - Sound: [ссылка]
   - AI: [ссылка]
   ```

3. **Проверить в браузере** консоль (F12):
   - Должны быть все 6 приветствий
   - Фраза "🎉 All systems operational!"
   - Нет ошибок 404 (все PNG и MP3 найдены)

4. **Создать итоговый отчет** после выполнения всех задач

**📝 Коммит:** `feat(qa): add QA module and issue template`

</details>

---

> [!NOTE]
> Обновлено 31.03.2026

![Версия](https://img.shields.io/badge/версия-0.0.4-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![assets](https://img.shields.io/badge/assets-PNG-orange)
![audio](https://img.shields.io/badge/audio-MP3-blue)


---

<details> <summary><strong>📁 Часть 4: Работа с ресурсами</strong></summary>

## 🎯 **Цель этапа**
Заменить примитивы на PNG изображения, настроить корректную отрисовку всех объектов, добавить звуковые эффекты на действия.

---

## 📁 **Общая структура проекта после этапа**

```
Don-t-Starve/
├── index.html
├── assets/
│   ├── images/
│   │   ├── player.png       # персонаж (48x48)
│   │   ├── enemy.png        # враг (48x48)
│   │   ├── tree.png         # дерево (64x64)
│   │   ├── berry.png        # ягоды (32x32)
│   │   ├── ground.png       # фон земли (800x600)
│   │   ├── heart.png        # иконка здоровья (32x32)
│   │   └── meat.png         # иконка еды (32x32)
│   └── audio/
│       └── sounds/
│           ├── click.mp3    # звук атаки/нажатия
│           ├── gather.mp3   # звук сбора ресурсов
│           ├── hit.mp3      # звук удара
│           ├── ambient.mp3  # фоновая музыка
│           └── gameover.mp3 # звук проигрыша
├── js/
│   ├── config/
│   │   ├── config.js        # основные настройки
│   │   └── balance.js       # баланс игры (новый)
│   ├── core/
│   │   ├── core.js          # игровой цикл (обновлен)
│   │   └── ai.js            # AI врагов (обновлен)
│   ├── state/
│   │   └── state.js         # состояние игры (обновлен)
│   ├── ui/
│   │   ├── graphics/
│   │   │   ├── assets.js    # загрузчик изображений (обновлен)
│   │   │   └── renderer.js  # отрисовка объектов (новый)
│   │   ├── ui.js            # интерфейс (обновлен)
│   │   └── input.js         # обработка ввода (новый)
│   ├── audio/
│   │   ├── sound.js         # звуковой движок (обновлен)
│   │   └── effects.js       # визуальные эффекты (новый)
│   ├── tests/
│   │   └── qa.js            # проверка модулей (обновлен)
│   └── main.js              # точка входа (обновлен)
```

---

## 🎨 **Команда Assets & Graphics (2-3 человека)**

<details>
<summary><strong>📁 Развернуть задание для команды Graphics</strong></summary>

### **Задача 1: Поиск PNG изображений**

| Участник | Задача | Размер | Источники |
|----------|--------|--------|-----------|
| **Участник 1** | Найти `player.png`, `enemy.png` | 48x48 | [OpenGameArt](https://opengameart.org/), [Kenney](https://kenney.nl/assets) |
| **Участник 2** | Найти `tree.png`, `berry.png`, `ground.png` | 64x64, 32x32, 800x600 | [Craftpix](https://craftpix.net/freebies/), [Itch.io](https://itch.io/game-assets/free) |
| **Участник 3** | Найти `heart.png`, `meat.png` | 32x32 | [Flaticon](https://www.flaticon.com/), [GameIcons](https://game-icons.net/) |

**Создать папки:**
```bash
mkdir -p assets/images
mkdir -p assets/audio/sounds
```

---

### **Задача 2: Обновление AssetLoader**

**Файл:** `js/ui/graphics/assets.js`

**Что изменить:** добавить метод `loadAll` для массовой загрузки

```javascript
function helloGraphics() {
    console.log("🎨 Graphics & Assets ready");
}

window.AssetLoader = {
    images: {},
    loadedCount: 0,
    totalImages: 0,
    onComplete: null,
    
    // Регистрация одного изображения
    registerImage: function(name, path) {
        this.totalImages++;
        const img = new Image();
        img.onload = () => {
            this.loadedCount++;
            console.log(`✅ Loaded: ${name} (${this.loadedCount}/${this.totalImages})`);
            if(this.loadedCount === this.totalImages && this.onComplete) {
                console.log("🎉 All assets loaded!");
                this.onComplete();
            }
        };
        img.onerror = () => {
            console.error(`❌ Failed to load: ${name} from ${path}`);
            this.loadedCount++;
            if(this.loadedCount === this.totalImages && this.onComplete) {
                this.onComplete();
            }
        };
        img.src = path;
        this.images[name] = img;
    },
    
    // НОВЫЙ МЕТОД: массовая загрузка
    loadAll: function(imagesList, callback) {
        this.onComplete = callback;
        const names = Object.keys(imagesList);
        this.totalImages = names.length;
        this.loadedCount = 0;
        
        for(let i = 0; i < names.length; i++) {
            const name = names[i];
            const path = imagesList[name];
            this.registerImage(name, path);
        }
    },
    
    // Получение загруженного изображения
    getImage: function(name) {
        return this.images[name] || null;
    }
};

helloGraphics();
```

---

### **Задача 3: Создание рендерера объектов**

**Новый файл:** `js/ui/graphics/renderer.js`

**Назначение:** отвечает за отрисовку всех игровых объектов на canvas

```javascript
window.GameRenderer = {
    ctx: null,
    
    // Инициализация с контекстом canvas
    init: function(ctx) {
        this.ctx = ctx;
        console.log("🎨 GameRenderer initialized");
    },
    
    // Отрисовка фона земли
    drawGround: function() {
        const img = AssetLoader.getImage('ground');
        if(img && img.complete) {
            this.ctx.drawImage(img, 0, 0, 800, 600);
        } else {
            // fallback если картинка не загрузилась
            this.ctx.fillStyle = "#2d5a2c";
            this.ctx.fillRect(0, 0, 800, 600);
        }
    },
    
    // Отрисовка игрока
    drawPlayer: function(x, y, hp) {
        const img = AssetLoader.getImage('player');
        if(img && img.complete) {
            this.ctx.drawImage(img, x - 24, y - 24, 48, 48);
        }
        
        // Полоска здоровья над головой
        this.ctx.fillStyle = "#aa3333";
        this.ctx.fillRect(x - 25, y - 35, 50, 6);
        this.ctx.fillStyle = "#4caf50";
        this.ctx.fillRect(x - 25, y - 35, 50 * (hp / 100), 6);
    },
    
    // Отрисовка врага
    drawEnemy: function(x, y, hp, maxHp) {
        const img = AssetLoader.getImage('enemy');
        if(img && img.complete) {
            this.ctx.drawImage(img, x - 24, y - 24, 48, 48);
        }
        
        // Полоска здоровья
        this.ctx.fillStyle = "#aa3333";
        this.ctx.fillRect(x - 25, y - 35, 50, 5);
        this.ctx.fillStyle = "#ff6666";
        this.ctx.fillRect(x - 25, y - 35, 50 * (hp / maxHp), 5);
    },
    
    // Отрисовка дерева
    drawTree: function(x, y) {
        const img = AssetLoader.getImage('tree');
        if(img && img.complete) {
            this.ctx.drawImage(img, x - 32, y - 48, 64, 64);
        }
    },
    
    // Отрисовка ягод
    drawBerry: function(x, y, count) {
        const img = AssetLoader.getImage('berry');
        if(img && img.complete) {
            this.ctx.drawImage(img, x - 16, y - 16, 32, 32);
        }
        
        // Количество ягод
        this.ctx.fillStyle = "white";
        this.ctx.font = "10px monospace";
        this.ctx.shadowBlur = 2;
        this.ctx.fillText("🍓" + count, x - 10, y - 20);
        this.ctx.shadowBlur = 0;
    },
    
    // Отрисовка UI иконок (сердце, мясо)
    drawUIcon: function(iconName, x, y, value) {
        const img = AssetLoader.getImage(iconName);
        if(img && img.complete) {
            this.ctx.drawImage(img, x, y, 28, 28);
        }
        this.ctx.fillStyle = "white";
        this.ctx.font = "bold 18px monospace";
        this.ctx.fillText(Math.floor(value), x + 35, y + 22);
    }
};
```

---

### **Задача 4: Подключение рендерера в index.html**

**Добавить в `index.html` после `assets.js`:**
```html
<script src="js/ui/graphics/renderer.js"></script>
```

**📝 Коммит:** `feat(graphics): add renderer and loadAll method`

</details>

---

## 🎼 **Команда Sound & Effects (2-3 человека)**

<details>
<summary><strong>📁 Развернуть задание для команды Sound</strong></summary>

### **Задача 1: Поиск звуковых файлов**

| Участник | Задача | Длительность | Источники |
|----------|--------|--------------|-----------|
| **Участник 1** | Найти `click.mp3`, `gather.mp3` | 0.2-0.5 сек | [Freesound](https://freesound.org/) (фильтр CC0), [Mixkit](https://mixkit.co/free-sound-effects/) |
| **Участник 2** | Найти `hit.mp3`, `gameover.mp3` | 0.3 сек, 2-3 сек | [Zapsplat](https://www.zapsplat.com/), [Pixabay](https://pixabay.com/sound-effects/) |
| **Участник 3** | Найти `ambient.mp3` | 30-60 сек (loop) | [Incompetech](https://incompetech.com/), [Pixabay Music](https://pixabay.com/music/) |

**Создать папки:**
```bash
mkdir -p assets/audio/sounds
mkdir -p assets/audio/music
```

---

### **Задача 2: Обновление SoundManager**

**Файл:** `js/audio/sound.js`

**Что изменить:** добавить массовую загрузку и фоновую музыку

```javascript
function helloSound() {
    console.log("🔊 Sound & Effects ready");
}

window.SoundManager = {
    sounds: {},
    loadedCount: 0,
    totalSounds: 0,
    onComplete: null,
    
    // Регистрация одного звука
    registerSound: function(name, path) {
        this.totalSounds++;
        const audio = new Audio();
        audio.addEventListener('canplaythrough', () => {
            this.loadedCount++;
            console.log(`✅ Sound loaded: ${name} (${this.loadedCount}/${this.totalSounds})`);
            if(this.loadedCount === this.totalSounds && this.onComplete) {
                console.log("🔊 All sounds ready!");
                this.onComplete();
            }
        });
        audio.onerror = () => {
            console.error(`❌ Failed to load sound: ${name}`);
            this.loadedCount++;
        };
        audio.src = path;
        audio.load();
        this.sounds[name] = audio;
    },
    
    // НОВЫЙ МЕТОД: массовая загрузка
    loadAll: function(soundsList, callback) {
        this.onComplete = callback;
        const names = Object.keys(soundsList);
        this.totalSounds = names.length;
        this.loadedCount = 0;
        
        for(let i = 0; i < names.length; i++) {
            const name = names[i];
            const path = soundsList[name];
            this.registerSound(name, path);
        }
    },
    
    // Воспроизведение звука
    play: function(name) {
        const sound = this.sounds[name];
        if(sound) {
            sound.currentTime = 0;
            sound.play().catch(e => console.log("Audio error:", e));
        } else {
            console.warn(`⚠️ Sound not found: ${name}`);
        }
    },
    
    // НОВЫЙ МЕТОД: фоновая музыка с зацикливанием
    playMusic: function(name, volume = 0.3) {
        const music = this.sounds[name];
        if(music) {
            music.loop = true;
            music.volume = volume;
            music.play().catch(e => console.log("Music error:", e));
        }
    },
    
    // НОВЫЙ МЕТОД: остановка музыки
    stopMusic: function(name) {
        const music = this.sounds[name];
        if(music) {
            music.pause();
            music.currentTime = 0;
        }
    },
    
    // Установка громкости
    setVolume: function(name, volume) {
        const sound = this.sounds[name];
        if(sound) {
            sound.volume = Math.max(0, Math.min(1, volume));
        }
    }
};

helloSound();
```

---

### **Задача 3: Создание визуальных эффектов**

**Новый файл:** `js/audio/effects.js`

**Назначение:** управление визуальными эффектами (вспышки, искры)

```javascript
window.EffectsManager = {
    effects: [],  // массив активных эффектов
    
    // Добавление эффекта сбора (золотая вспышка)
    addPickupEffect: function(x, y) {
        this.effects.push({
            x: x, y: y,
            lifetime: 0.4,
            maxLifetime: 0.4,
            type: 'pickup'
        });
        SoundManager.play('gather');  // воспроизводим звук сбора
    },
    
    // Добавление эффекта удара (красная вспышка)
    addHitEffect: function(x, y) {
        this.effects.push({
            x: x, y: y,
            lifetime: 0.3,
            maxLifetime: 0.3,
            type: 'hit'
        });
        SoundManager.play('hit');  // воспроизводим звук удара
    },
    
    // Обновление всех эффектов (уменьшение времени жизни)
    update: function(delta) {
        for(let i = this.effects.length - 1; i >= 0; i--) {
            this.effects[i].lifetime -= delta;
            if(this.effects[i].lifetime <= 0) {
                this.effects.splice(i, 1);  // удаляем истекшие эффекты
            }
        }
    },
    
    // Отрисовка всех эффектов
    draw: function(ctx) {
        for(let e of this.effects) {
            const alpha = e.lifetime / e.maxLifetime;  // прозрачность уменьшается со временем
            const radius = 20 * (1 - alpha);  // радиус уменьшается
            
            if(e.type === 'pickup') {
                ctx.fillStyle = `rgba(255, 215, 0, ${alpha})`;  // золотой
            } else {
                ctx.fillStyle = `rgba(255, 100, 100, ${alpha})`;  // красный
            }
            
            ctx.beginPath();
            ctx.arc(e.x, e.y, radius, 0, Math.PI * 2);
            ctx.fill();
        }
    }
};
```

---

### **Задача 4: Подключение эффектов в index.html**

**Добавить в `index.html` после `sound.js`:**
```html
<script src="js/audio/effects.js"></script>
```

**📝 Коммит:** `feat(sound): add sound manager with loadAll and effects`

</details>

---

## 🎮 **Команда Game State & UI (2-3 человека)**

<details>
<summary><strong>📁 Развернуть задание для команды State & UI</strong></summary>

### **Задача 1: Обновление GameState**

**Файл:** `js/state/state.js`

**Что изменить:** добавить поля для игрока, ресурсов и методы движения

```javascript
function helloState() {
    console.log("📊 Game State ready");
}

window.GameState = {
    // Игровые флаги
    gameActive: true,
    
    // Данные игрока
    player: {
        x: 400,
        y: 500,
        hp: 100,
        hunger: 100,
        wood: 0,
        targetX: null,   // цель для движения
        targetY: null
    },
    
    // Мир
    trees: [],      // массив деревьев {x, y, wood}
    berries: [],    // массив ягод {x, y, count}
    day: 1,
    dayTimer: 0,
    spawnTimer: 0,
    
    // Инициализация состояния
    init: function() {
        this.reset();
    },
    
    // Сброс игры
    reset: function() {
        this.gameActive = true;
        this.player = {
            x: 400, y: 500, hp: 100, hunger: 100, wood: 0,
            targetX: null, targetY: null
        };
        this.trees = [];
        this.berries = [];
        this.day = 1;
        this.dayTimer = 0;
        this.spawnTimer = 0;
        
        // Создаем деревья
        for(let i = 0; i < 6; i++) {
            this.trees.push({
                x: 100 + Math.random() * 600,
                y: 100 + Math.random() * 350,
                wood: 12 + Math.floor(Math.random() * 8)
            });
        }
        
        // Создаем ягоды
        for(let i = 0; i < 5; i++) {
            this.berries.push({
                x: 120 + Math.random() * 600,
                y: 120 + Math.random() * 350,
                count: 6 + Math.floor(Math.random() * 5)
            });
        }
    },
    
    // Установка цели движения
    setPlayerTarget: function(x, y) {
        if(this.gameActive) {
            this.player.targetX = Math.max(30, Math.min(770, x));
            this.player.targetY = Math.max(50, Math.min(540, y));
        }
    },
    
    // Движение игрока к цели
    movePlayer: function(delta, speed = 180) {
        if(!this.gameActive || this.player.targetX === null) return;
        
        let dx = this.player.targetX - this.player.x;
        let dy = this.player.targetY - this.player.y;
        let dist = Math.hypot(dx, dy);
        
        if(dist < 5) {
            this.player.targetX = null;  // достигли цели
            return;
        }
        
        let move = speed * delta;
        this.player.x += (dx / dist) * move;
        this.player.y += (dy / dist) * move;
        
        // Ограничение по границам
        this.player.x = Math.max(30, Math.min(770, this.player.x));
        this.player.y = Math.max(50, Math.min(540, this.player.y));
    },
    
    // Добавление древесины
    addWood: function(amount) {
        this.player.wood += amount;
    },
    
    // Восстановление голода
    addHunger: function(amount) {
        this.player.hunger = Math.min(100, this.player.hunger + amount);
    },
    
    // Нанесение урона игроку
    damagePlayer: function(amount) {
        this.player.hp -= amount;
        if(this.player.hp <= 0) {
            this.gameActive = false;
        }
    },
    
    // Лечение игрока
    healPlayer: function(amount) {
        this.player.hp = Math.min(100, this.player.hp + amount);
    },
    
    // Следующий день
    nextDay: function() {
        this.day++;
        this.healPlayer(5);
        this.addHunger(8);
    },
    
    // Удаление дерева
    removeTree: function(index) {
        this.trees.splice(index, 1);
    },
    
    // Удаление ягод
    removeBerry: function(index) {
        this.berries.splice(index, 1);
    },
    
    // Получение состояния
    getState: function() {
        return {
            gameActive: this.gameActive,
            player: { ...this.player },
            trees: [...this.trees],
            berries: [...this.berries],
            day: this.day
        };
    }
};

helloState();
```

---

### **Задача 2: Обновление UI панели**

**Файл:** `js/ui/ui.js`

**Что изменить:** добавить отрисовку UI с иконками

```javascript
function helloUI() {
    console.log("🎮 UI ready");
}

// Отрисовка панели интерфейса с иконками
window.drawUIPanel = function(ctx, health, hunger, wood, day) {
    // Фон панели
    ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
    ctx.fillRect(0, 0, 800, 55);
    
    // Здоровье с иконкой сердца
    const heartImg = AssetLoader.getImage('heart');
    if(heartImg && heartImg.complete) {
        ctx.drawImage(heartImg, 15, 12, 28, 28);
    } else {
        ctx.fillStyle = "#ff4444";
        ctx.fillRect(15, 12, 28, 28);
    }
    ctx.fillStyle = "white";
    ctx.font = "bold 18px monospace";
    ctx.fillText(Math.floor(health), 50, 35);
    
    // Голод с иконкой мяса
    const meatImg = AssetLoader.getImage('meat');
    if(meatImg && meatImg.complete) {
        ctx.drawImage(meatImg, 105, 12, 28, 28);
    } else {
        ctx.fillStyle = "#ffaa44";
        ctx.fillRect(105, 12, 28, 28);
    }
    ctx.fillText(Math.floor(hunger), 140, 35);
    
    // Древесина
    ctx.fillStyle = "#ffde9c";
    ctx.fillText("🪵", 210, 35);
    ctx.fillText(wood, 235, 35);
    
    // День
    ctx.fillStyle = "#ffaa66";
    ctx.fillText("🌞 Day " + day, 700, 35);
};

// Отрисовка кнопок UI
window.drawUIButtons = function(ctx) {
    const buttonImg = AssetLoader.getImage('button');
    
    // Кнопка GATHER
    if(buttonImg && buttonImg.complete) {
        ctx.drawImage(buttonImg, 20, 545, 90, 35);
        ctx.drawImage(buttonImg, 120, 545, 90, 35);
        ctx.drawImage(buttonImg, 690, 545, 90, 35);
    } else {
        ctx.fillStyle = "#4a3a2a";
        ctx.fillRect(20, 545, 90, 35);
        ctx.fillRect(120, 545, 90, 35);
        ctx.fillRect(690, 545, 90, 35);
    }
    
    ctx.fillStyle = "#ffde9c";
    ctx.font = "bold 14px monospace";
    ctx.fillText("GATHER", 45, 568);
    ctx.fillText("ATTACK", 150, 568);
    ctx.fillText("RESTART", 715, 568);
};
```

---

### **Задача 3: Создание обработчика ввода**

**Новый файл:** `js/ui/input.js`

**Назначение:** обработка кликов мыши и нажатий клавиш

```javascript
window.InputHandler = {
    canvas: null,
    
    // Коллбэки для действий
    onGather: null,
    onAttack: null,
    onMove: null,
    onRestart: null,
    
    // Инициализация
    init: function(canvas) {
        this.canvas = canvas;
        this.setupEvents();
        console.log("🖱️ InputHandler initialized");
    },
    
    // Настройка обработчиков событий
    setupEvents: function() {
        // Левый клик мыши
        this.canvas.addEventListener('click', (e) => {
            const rect = this.canvas.getBoundingClientRect();
            const x = (e.clientX - rect.left) * (800 / rect.width);
            const y = (e.clientY - rect.top) * (600 / rect.height);
            
            // Проверка нажатия на кнопки UI
            if(x > 20 && x < 110 && y > 545 && y < 580) {
                if(this.onGather) this.onGather();
            }
            else if(x > 120 && x < 210 && y > 545 && y < 580) {
                if(this.onAttack) this.onAttack();
            }
            else if(x > 690 && x < 780 && y > 545 && y < 580) {
                if(this.onRestart) this.onRestart();
            }
            else {
                if(this.onMove) this.onMove(x, y);
            }
        });
        
        // Правая кнопка мыши (атака)
        this.canvas.addEventListener('contextmenu', (e) => {
            e.preventDefault();
            if(this.onAttack) this.onAttack();
            return false;
        });
        
        // Клавиатура
        window.addEventListener('keydown', (e) => {
            if(e.key === 'e' || e.key === 'E') {
                e.preventDefault();
                if(this.onGather) this.onGather();
            }
            if(e.key === 'r' || e.key === 'R') {
                e.preventDefault();
                if(this.onRestart) this.onRestart();
            }
        });
    },
    
    // Установка коллбэков
    setCallbacks: function(callbacks) {
        this.onGather = callbacks.gather;
        this.onAttack = callbacks.attack;
        this.onMove = callbacks.move;
        this.onRestart = callbacks.restart;
    }
};
```

---

### **Задача 4: Подключение новых файлов в index.html**

**Добавить в `index.html` после `state.js`:**
```html
<script src="js/ui/input.js"></script>
```

**📝 Коммит:** `feat(state-ui): add player movement and UI panel`

</details>

---

## 🤖 **Команда AI & Logic (2-3 человека)**

<details>
<summary><strong>📁 Развернуть задание для команды AI & Logic</strong></summary>

### **Задача 1: Создание баланса игры**

**Новый файл:** `js/config/balance.js`

**Назначение:** централизованные настройки игры

```javascript
window.GameBalance = {
    // Игрок
    PLAYER_SPEED: 180,
    PLAYER_DAMAGE: 14,
    PLAYER_MAX_HP: 100,
    PLAYER_MAX_HUNGER: 100,
    
    // Враги
    ENEMY_SPEED: 70,
    ENEMY_DAMAGE: 8,
    ENEMY_BASE_HP: 45,
    
    // Ресурсы
    GATHER_RADIUS: 55,
    ATTACK_RADIUS: 60,
    GATHER_WOOD_AMOUNT: 6,
    GATHER_BERRY_AMOUNT: 4,
    BERRY_HUNGER_RESTORE: 6,
    
    // Мир
    HUNGER_DRAIN_RATE: 0.18,
    DAY_DURATION: 30,
    ENEMY_SPAWN_DELAY: 12
};
```

---

### **Задача 2: Обновление AI врагов**

**Файл:** `js/core/ai.js`

**Что изменить:** добавить движение врагов и спавн

```javascript
function helloAI() {
    console.log("🤖 AI & Logic ready");
}

window.GameAI = {
    enemies: [],
    
    // Добавление врага
    addEnemy: function(x, y, hp = 45) {
        const enemy = { 
            id: Date.now() + Math.random(),
            x: x, 
            y: y, 
            hp: hp,
            maxHp: hp
        };
        this.enemies.push(enemy);
        console.log(`👾 Enemy spawned at (${x}, ${y})`);
        return enemy;
    },
    
    // ОБНОВЛЕНО: движение врагов к игроку
    updateEnemies: function(delta, playerX, playerY) {
        const speed = GameBalance.ENEMY_SPEED;
        
        for(let i = 0; i < this.enemies.length; i++) {
            const e = this.enemies[i];
            const dx = playerX - e.x;
            const dy = playerY - e.y;
            const dist = Math.hypot(dx, dy);
            
            if(dist > 0.01 && dist < 300) {  // двигаются только если игрок рядом
                const move = speed * delta;
                e.x += (dx / dist) * move;
                e.y += (dy / dist) * move;
            }
            
            // Границы карты
            e.x = Math.max(30, Math.min(770, e.x));
            e.y = Math.max(50, Math.min(540, e.y));
        }
    },
    
    // НОВЫЙ МЕТОД: спавн врага на краю карты
    spawnEnemy: function() {
        const side = Math.random() > 0.5 ? 50 : 750;
        const y = 150 + Math.random() * 350;
        const hp = GameBalance.ENEMY_BASE_HP + Math.random() * 15;
        this.addEnemy(side, y, hp);
    },
    
    // Проверка атаки врага на игрока
    checkAttack: function(playerX, playerY, radius = 42) {
        for(let e of this.enemies) {
            if(Math.hypot(playerX - e.x, playerY - e.y) < radius) {
                return e;
            }
        }
        return null;
    },
    
    // Поиск ближайшего врага для атаки игроком
    findNearestEnemy: function(playerX, playerY, range) {
        let nearest = null;
        let minDist = range;
        
        for(let e of this.enemies) {
            const dist = Math.hypot(playerX - e.x, playerY - e.y);
            if(dist < minDist) {
                minDist = dist;
                nearest = e;
            }
        }
        return nearest;
    },
    
    // Нанесение урона врагу
    damageEnemy: function(enemyId, damage) {
        const enemy = this.enemies.find(e => e.id === enemyId);
        if(enemy) {
            enemy.hp -= damage;
            if(enemy.hp <= 0) {
                this.removeEnemy(enemyId);
                return true;  // враг побежден
            }
        }
        return false;
    },
    
    // Удаление врага
    removeEnemy: function(enemyId) {
        const index = this.enemies.findIndex(e => e.id === enemyId);
        if(index !== -1) {
            this.enemies.splice(index, 1);
            console.log(`☠️ Enemy defeated! Remaining: ${this.enemies.length}`);
        }
    },
    
    // Получение списка врагов
    getEnemies: function() {
        return this.enemies;
    },
    
    // Очистка всех врагов
    clearEnemies: function() {
        this.enemies = [];
    }
};

helloAI();
```

---

### **Задача 3: Подключение balance.js в index.html**

**Добавить в `index.html` после `config.js`:**
```html
<script src="js/config/balance.js"></script>
```

**📝 Коммит:** `feat(ai): add enemy movement and spawn logic`

</details>

---

## 🔰 **Команда Core Mechanics (2-3 человека)**

<details>
<summary><strong>📁 Развернуть задание для команды Core</strong></summary>

### **Задача 1: Обновление CoreGame**

**Файл:** `js/core/core.js`

**Что изменить:** добавить игровой цикл, сбор и атаку

```javascript
function helloCore() {
    console.log("⚙️ Core Mechanics ready");
}

window.CoreGame = {
    lastTimestamp: 0,
    gameActive: true,
    
    // Запуск игрового цикла
    start: function() {
        this.lastTimestamp = 0;
        console.log("🎮 Game loop started");
    },
    
    // Игровой цикл (вызывается из requestAnimationFrame)
    gameLoop: function(currentTime) {
        if(this.lastTimestamp === 0) {
            this.lastTimestamp = currentTime;
            return;
        }
        
        let delta = Math.min(0.033, (currentTime - this.lastTimestamp) / 1000);
        if(delta > 0.01) {
            this.update(delta);
        }
        this.lastTimestamp = currentTime;
        this.render();
    },
    
    // Обновление логики игры
    update: function(delta) {
        if(!GameState.gameActive) return;
        
        // Движение игрока
        GameState.movePlayer(delta, GameBalance.PLAYER_SPEED);
        
        // Голод
        GameState.player.hunger -= delta * GameBalance.HUNGER_DRAIN_RATE;
        if(GameState.player.hunger <= 0) {
            GameState.damagePlayer(delta * 5);
            GameState.player.hunger = 0;
        }
        
        // Дневной цикл
        GameState.dayTimer += delta;
        if(GameState.dayTimer >= GameBalance.DAY_DURATION) {
            GameState.dayTimer = 0;
            GameState.nextDay();
            console.log(`🌞 Day ${GameState.day}`);
        }
        
        // Спавн врагов
        GameState.spawnTimer += delta;
        if(GameState.spawnTimer >= GameBalance.ENEMY_SPAWN_DELAY && GameAI.getEnemies().length < 3) {
            GameState.spawnTimer = 0;
            GameAI.spawnEnemy();
        }
        
        // Движение врагов
        GameAI.updateEnemies(delta, GameState.player.x, GameState.player.y);
        
        // Атака врагов на игрока
        const attacker = GameAI.checkAttack(GameState.player.x, GameState.player.y);
        if(attacker) {
            GameState.damagePlayer(delta * GameBalance.ENEMY_DAMAGE);
        }
        
        // Обновление эффектов
        EffectsManager.update(delta);
        
        // Проверка смерти
        if(GameState.player.hp <= 0) {
            GameState.gameActive = false;
            SoundManager.play('gameover');
            SoundManager.stopMusic('ambient');
        }
    },
    
    // Сбор ресурсов
    gather: function() {
        if(!GameState.gameActive) return;
        
        // Поиск ближайшего дерева
        let nearestTree = null;
        let minDist = GameBalance.GATHER_RADIUS;
        
        for(let i = 0; i < GameState.trees.length; i++) {
            const tree = GameState.trees[i];
            const dist = Math.hypot(GameState.player.x - tree.x, GameState.player.y - tree.y);
            if(dist < minDist && tree.wood > 0) {
                minDist = dist;
                nearestTree = { tree, index: i };
            }
        }
        
        if(nearestTree) {
            const gain = Math.min(nearestTree.tree.wood, GameBalance.GATHER_WOOD_AMOUNT);
            nearestTree.tree.wood -= gain;
            GameState.addWood(gain);
            EffectsManager.addPickupEffect(nearestTree.tree.x, nearestTree.tree.y);
            
            if(nearestTree.tree.wood <= 0) {
                GameState.removeTree(nearestTree.index);
            }
            return true;
        }
        
        // Поиск ягод
        let nearestBerry = null;
        minDist = GameBalance.GATHER_RADIUS;
        
        for(let i = 0; i < GameState.berries.length; i++) {
            const berry = GameState.berries[i];
            const dist = Math.hypot(GameState.player.x - berry.x, GameState.player.y - berry.y);
            if(dist < minDist && berry.count > 0) {
                minDist = dist;
                nearestBerry = { berry, index: i };
            }
        }
        
        if(nearestBerry) {
            const gain = Math.min(nearestBerry.berry.count, GameBalance.GATHER_BERRY_AMOUNT);
            nearestBerry.berry.count -= gain;
            GameState.addHunger(gain * GameBalance.BERRY_HUNGER_RESTORE);
            EffectsManager.addPickupEffect(nearestBerry.berry.x, nearestBerry.berry.y);
            
            if(nearestBerry.berry.count <= 0) {
                GameState.removeBerry(nearestBerry.index);
            }
            return true;
        }
        
        return false;
    },
    
    // Атака врага
    attack: function() {
        if(!GameState.gameActive) return;
        
        const nearest = GameAI.findNearestEnemy(
            GameState.player.x, 
            GameState.player.y, 
            GameBalance.ATTACK_RADIUS
        );
        
        if(nearest) {
            const enemyId = nearest.id;
            const defeated = GameAI.damageEnemy(enemyId, GameBalance.PLAYER_DAMAGE);
            EffectsManager.addHitEffect(nearest.x, nearest.y);
            SoundManager.play('click');
            
            if(defeated) {
                console.log("💀 Enemy defeated!");
            }
            return true;
        }
        
        return false;
    },
    
    // Перезапуск игры
    restart: function() {
        GameState.reset();
        GameAI.clearEnemies();
        EffectsManager.effects = [];
        SoundManager.playMusic('ambient', 0.3);
        console.log("🔄 Game restarted!");
    },
    
    // Отрисовка (вызывается из gameLoop)
    render: function() {
        GameRenderer.drawGround();
        
        // Деревья
        for(let tree of GameState.trees) {
            GameRenderer.drawTree(tree.x, tree.y);
        }
        
        // Ягоды
        for(let berry of GameState.berries) {
            GameRenderer.drawBerry(berry.x, berry.y, berry.count);
        }
        
        // Враги
        for(let enemy of GameAI.getEnemies()) {
            GameRenderer.drawEnemy(enemy.x, enemy.y, enemy.hp, enemy.maxHp);
        }
        
        // Игрок
        GameRenderer.drawPlayer(GameState.player.x, GameState.player.y, GameState.player.hp);
        
        // Эффекты
        EffectsManager.draw(GameRenderer.ctx);
        
        // UI панель
        drawUIPanel(GameRenderer.ctx, 
            GameState.player.hp, 
            GameState.player.hunger, 
            GameState.player.wood, 
            GameState.day
        );
        
        // Кнопки
        drawUIButtons(GameRenderer.ctx);
        
        // Индикатор цели
        if(GameState.player.targetX !== null) {
            const ctx = GameRenderer.ctx;
            ctx.beginPath();
            ctx.arc(GameState.player.targetX, GameState.player.targetY, 8, 0, Math.PI * 2);
            ctx.strokeStyle = "#ffaa44";
            ctx.lineWidth = 2;
            ctx.stroke();
        }
        
        // Game Over
        if(!GameState.gameActive) {
            const ctx = GameRenderer.ctx;
            ctx.fillStyle = "rgba(0,0,0,0.8)";
            ctx.fillRect(0, 0, 800, 600);
            ctx.fillStyle = "#ff6666";
            ctx.font = "bold 32px monospace";
            ctx.fillText("GAME OVER", 310, 300);
            ctx.font = "14px monospace";
            ctx.fillStyle = "#fff";
            ctx.fillText("Press RESTART or R", 340, 360);
        }
    }
};

helloCore();
```

---

### **Задача 2: Обновление main.js**

**Файл:** `js/main.js`

**Что изменить:** полная интеграция всех модулей

```javascript
window.onload = function() {
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    
    // Инициализация рендерера
    GameRenderer.init(ctx);
    
    // Инициализация обработчика ввода
    InputHandler.init(canvas);
    
    // Список изображений для загрузки
    const imagesToLoad = {
        player: 'assets/images/player.png',
        enemy: 'assets/images/enemy.png',
        tree: 'assets/images/tree.png',
        berry: 'assets/images/berry.png',
        ground: 'assets/images/ground.png',
        heart: 'assets/images/heart.png',
        meat: 'assets/images/meat.png',
        button: 'assets/images/button.png'
    };
    
    // Список звуков для загрузки
    const soundsToLoad = {
        click: 'assets/audio/sounds/click.mp3',
        gather: 'assets/audio/sounds/gather.mp3',
        hit: 'assets/audio/sounds/hit.mp3',
        ambient: 'assets/audio/music/ambient.mp3',
        gameover: 'assets/audio/sounds/gameover.mp3'
    };
    
    // Загрузка всех ресурсов
    let imagesLoaded = false;
    let soundsLoaded = false;
    
    function checkAllLoaded() {
        if(imagesLoaded && soundsLoaded) {
            console.log("🎮 All resources loaded! Starting game...");
            GameState.init();
            CoreGame.start();
            SoundManager.playMusic('ambient', 0.3);
            startGameLoop();
        }
    }
    
    AssetLoader.loadAll(imagesToLoad, () => {
        console.log("✅ All images loaded");
        imagesLoaded = true;
        checkAllLoaded();
    });
    
    SoundManager.loadAll(soundsToLoad, () => {
        console.log("✅ All sounds loaded");
        soundsLoaded = true;
        checkAllLoaded();
    });
    
    // Настройка коллбэков для ввода
    InputHandler.setCallbacks({
        gather: () => CoreGame.gather(),
        attack: () => CoreGame.attack(),
        move: (x, y) => GameState.setPlayerTarget(x, y),
        restart: () => CoreGame.restart()
    });
    
    // Запуск игрового цикла
    function startGameLoop() {
        function frame(time) {
            CoreGame.gameLoop(time);
            requestAnimationFrame(frame);
        }
        requestAnimationFrame(frame);
    }
    
    console.log("🚀 Game initialized - waiting for assets...");
};
```

---

### **Задача 3: Обновление порядка скриптов в index.html**

**Правильный порядок в `index.html`:**
```html
<script src="js/config/config.js"></script>
<script src="js/config/balance.js"></script>
<script src="js/state/state.js"></script>
<script src="js/ui/graphics/assets.js"></script>
<script src="js/ui/graphics/renderer.js"></script>
<script src="js/audio/sound.js"></script>
<script src="js/audio/effects.js"></script>
<script src="js/core/ai.js"></script>
<script src="js/core/core.js"></script>
<script src="js/ui/ui.js"></script>
<script src="js/ui/input.js"></script>
<script src="js/main.js"></script>
<script src="js/tests/qa.js"></script>
```

**📝 Коммит:** `feat(core): add game loop with gather and attack`

</details>

---

## 💼 **Команда Integration & QA (2 человека)**

<details>
<summary><strong>📁 Развернуть задание для команды QA</strong></summary>

### **Задача 1: Обновление QA модуля**

**Файл:** `js/tests/qa.js`

```javascript
function helloQA() {
    console.log("✅ Integration & QA ready");
    
    setTimeout(() => {
        const modules = [
            { name: "Core", check: () => typeof CoreGame !== 'undefined' },
            { name: "State", check: () => typeof GameState !== 'undefined' },
            { name: "Renderer", check: () => typeof GameRenderer !== 'undefined' },
            { name: "Sound", check: () => typeof SoundManager !== 'undefined' },
            { name: "Effects", check: () => typeof EffectsManager !== 'undefined' },
            { name: "AI", check: () => typeof GameAI !== 'undefined' },
            { name: "Input", check: () => typeof InputHandler !== 'undefined' },
            { name: "Balance", check: () => typeof GameBalance !== 'undefined' }
        ];
        
        let allLoaded = true;
        modules.forEach(module => {
            if(module.check()) {
                console.log(`✅ ${module.name} module loaded`);
            } else {
                console.error(`❌ ${module.name} module missing`);
                allLoaded = false;
            }
        });
        
        if(allLoaded) {
            console.log("🎉 All systems operational!");
            console.log("📋 Проверка: картинки должны отображаться вместо примитивов");
            console.log("🔊 Проверка: звуки при сборе (E) и атаке (ПКМ/ATTACK)");
            console.log("🖱️ Проверка: движение по клику ЛКМ");
        }
    }, 500);
}

helloQA();
```

---

### **Задача 2: Создание Issue для отслеживания**

**Создать в GitHub Issue с следующим содержимым:**

```markdown
### ✅ Чек-лист выполнения задач (Этап 2)

#### 🎨 Команда Assets & Graphics
- [ ] Найдены и добавлены PNG изображения (7 файлов)
- [ ] Обновлен AssetLoader с методом loadAll
- [ ] Создан GameRenderer с методами drawPlayer, drawEnemy, drawTree
- [ ] PR создан и проверен

#### 🎼 Команда Sound & Effects
- [ ] Найдены и добавлены звуковые файлы (5 файлов)
- [ ] Обновлен SoundManager с методами loadAll, playMusic
- [ ] Создан EffectsManager с эффектами сбора и удара
- [ ] PR создан и проверен

#### 🎮 Команда Game State & UI
- [ ] Обновлен GameState с движением игрока и ресурсами
- [ ] Создан InputHandler с обработкой кликов и клавиш
- [ ] Обновлен UI с отрисовкой через картинки
- [ ] PR создан и проверен

#### 🤖 Команда AI & Logic
- [ ] Создан GameBalance с настройками баланса
- [ ] Обновлен GameAI с движением врагов и спавном
- [ ] Добавлена атака врагов на игрока
- [ ] PR создан и проверен

#### 🔰 Команда Core Mechanics
- [ ] Создан CoreGame с игровым циклом
- [ ] Добавлены методы gather и attack
- [ ] Интегрированы все модули в main.js
- [ ] PR создан и проверен

#### 💼 Команда Integration & QA
- [ ] Обновлен QA модуль с проверкой всех модулей
- [ ] Проведена интеграция, все картинки отображаются
- [ ] Звуки работают при действиях
- [ ] Создан Issue для отслеживания
```

**📝 Коммит:** `feat(qa): update QA module for stage 2`

</details>
</details>

---

> [!NOTE]
> Обновлено 01.04.2026

![Версия](https://img.shields.io/badge/версия-0.0.4-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![assets](https://img.shields.io/badge/assets-PNG-orange)
![audio](https://img.shields.io/badge/audio-MP3-blue)
<details> <summary><strong>📁 **Часть 5: Работа с ресурсами и механиками**</strong></summary>

### 🎯 **Цель этапа**
Интегрировать все системы игры в единое целое: правильно загружать и отрисовывать графику, сделать рабочим интерфейс, добавить сбор ресурсов, реализовать интеллект врагов и звуковое сопровождение.

### 📁 **Общая структура проекта после этапа**
После выполнения всех задач игра будет полностью отображаться. Игрок сможет:
- Видеть графику (игрока, деревья, ягоды, врагов).
- Управлять персонажем (клик для движения, ПКМ или кнопка для атаки).
- Собирать ресурсы с деревьев и кустов.
- Сражаться с врагами, которые будут преследовать игрока.
- Слышать звуки при сборе и атаке.
- Видеть актуальные значения здоровья, голода, дерева и дня на панели UI.

---

## 🎨 **Команда Assets & Graphics (2-3 человека)**

<details>
<summary><strong>📁 Развернуть задание для команды Graphics</strong></summary>

### **Задача 1: Перенос путей ресурсов в config.js**
**Описание:** Сейчас пути к картинкам и звукам прописаны прямо в `main.js`. Это неудобно для масштабирования. Нужно перенести их в отдельный конфигурационный файл.

**Где работаем:**
- Файл: `js/config/config.js`
- Файл: `js/main.js`

**Что нужно сделать:**
1. В файле `config.js` создать объект `GameAssets` с путями к изображениям и звукам.
2. В `main.js` заменить прямые пути на вызовы из этого объекта.

**Код для вставки (config.js):**
```javascript
// Добавить в конец файла config.js
window.GameAssets = {
    images: {
        player: 'assets/images/player.png',
        enemy: 'assets/images/enemy.png',
        tree: 'assets/images/tree.png',
        berry: 'assets/images/berry.png',
        ground: 'assets/images/ground.png',
        heart: 'assets/images/berry.png', // временно используем ягоду для сердца
        meat: 'assets/images/berry.png',  // временно используем ягоду для мяса
        button: 'assets/images/button.png'
    },
    sounds: {
        click: 'assets/sounds/click.mp3',
        gather: 'assets/sounds/gather.mp3',
        hit: 'assets/sounds/click.mp3',
        ambient: 'assets/sounds/click.mp3',
        gameover: 'assets/sounds/click.mp3'
    }
};
```

**Код для вставки (main.js, внутри window.onload):**
```javascript
// Заменить существующий объект imagesToLoad на:
const imagesToLoad = window.GameAssets.images;

// Заменить существующий объект soundsToLoad на:
const soundsToLoad = window.GameAssets.sounds;
```

**Ожидаемый результат:** После запуска игры в консоли не должно быть ошибок 404 для картинок, все пути должны вести к реальным файлам.

---

### **Задача 2: Отрисовка фона и объектов на старте**
**Описание:** Сейчас при загрузке игры может быть белый экран, так как отрисовка фона и объектов вызывается, но не всегда корректно. Нужно убедиться, что после загрузки всех ресурсов игра начинает отрисовываться.

**Где работаем:**
- Файл: `js/graphics/renderer.js`
- Файл: `js/main.js`

**Что нужно сделать:**
1. В `renderer.js` проверить метод `drawGround`. Если картинка `ground` не загружена, он должен рисовать заливку цветом.
2. В `main.js` убедиться, что `GameRenderer.init(ctx)` вызывается до начала загрузки ресурсов.

**Код для вставки (renderer.js):**
```javascript
// Обновить метод drawGround в GameRenderer
drawGround: function() {
    const img = AssetLoader.getImage('ground');
    if(img && img.complete) {
        this.ctx.drawImage(img, 0, 0, 800, 600);
    } else {
        // fallback если картинка не загрузилась
        this.ctx.fillStyle = "#2d5a2c";
        this.ctx.fillRect(0, 0, 800, 600);
        console.log("🎨 Drawing fallback ground");
    }
},
```

**Ожидаемый результат:** При запуске игры сразу виден зеленый фон, а после загрузки текстур — текстура земли.

---

### **Задача 3: Исправление отрисовки иконок UI**
**Описание:** Иконки сердечка и мяса в верхней панели отображаются неправильно, так как в `GameAssets.images` для них временно указана ягода. Нужно либо заменить пути на реальные, либо нарисовать их программно, если картинок нет.

**Где работаем:**
- Файл: `js/ui/ui.js`
- Файл: `js/graphics/renderer.js`

**Что нужно сделать:**
1. В `renderer.js` исправить метод `drawUIcon` так, чтобы он корректно отрисовывал иконку, если картинка не загружена.
2. В `ui.js` в функции `drawUIPanel` заменить вызовы `drawUIcon` на корректные.

**Код для вставки (renderer.js):**
```javascript
// Обновить метод drawUIcon в GameRenderer
drawUIcon: function(iconName, x, y, value) {
    const img = AssetLoader.getImage(iconName);
    if(img && img.complete) {
        this.ctx.drawImage(img, x, y, 28, 28);
    } else {
        // Рисуем заглушку
        this.ctx.fillStyle = "#ffaa66";
        this.ctx.fillRect(x, y, 28, 28);
        this.ctx.fillStyle = "black";
        this.ctx.font = "16px monospace";
        this.ctx.fillText("?", x + 10, y + 22);
    }
    this.ctx.fillStyle = "white";
    this.ctx.font = "bold 18px monospace";
    this.ctx.fillText(Math.floor(value), x + 35, y + 22);
}
```

**Код для вставки (ui.js, в функции drawUIPanel):**
```javascript
// Заменить существующие вызовы drawUIcon на:
GameRenderer.drawUIcon('heart', 10, 8, health);   // вместо ручного рисования сердца
GameRenderer.drawUIcon('meat', 100, 8, hunger);   // вместо ручного рисования мяса
```

**Ожидаемый результат:** В верхней панели будут отображаться иконки (или заглушки) для здоровья и голода.

---

### **Задача 4: Добавление анимации сбора ресурсов**
**Описание:** При сборе ресурсов появляется золотая вспышка, но она не отрисовывается. Нужно проверить, что `EffectsManager.draw` вызывается в игровом цикле.

**Где работаем:**
- Файл: `js/core/core.js`
- Файл: `js/audio/effects.js`

**Что нужно сделать:**
1. В `core.js` в методе `render` убедиться, что после отрисовки всех объектов вызывается `EffectsManager.draw`.

**Код для вставки (core.js, в метод render):**
```javascript
// После отрисовки UI панели и кнопок добавить:
// Эффекты
EffectsManager.draw(GameRenderer.ctx);
```

**Ожидаемый результат:** При сборе ресурса (дерева или ягоды) в месте сбора появляется и исчезает золотая вспышка.

</details>

---

## 🎼 **Команда Sound & Effects**

<details>
<summary><strong>📁 Развернуть задание для команды Sound</strong></summary>

### **Задача 1: Воспроизведение звука сбора ресурсов**
**Описание:** Звук сбора (`gather`) зарегистрирован, но не воспроизводится при сборе. Нужно убедиться, что метод `SoundManager.play('gather')` вызывается в нужном месте.

**Где работаем:**
- Файл: `js/audio/effects.js`

**Что нужно сделать:**
1. В `EffectsManager.addPickupEffect` уже есть вызов `SoundManager.play('gather')`. Нужно проверить, что этот метод вызывается из `CoreGame.gather`.

**Код для проверки (effects.js):**
```javascript
// Убедиться, что в методе addPickupEffect есть этот код:
addPickupEffect: function(x, y) {
    this.effects.push({
        x: x, y: y,
        lifetime: 0.4,
        maxLifetime: 0.4,
        type: 'pickup'
    });
    SoundManager.play('gather');  // <-- Проверить, что эта строка есть
},
```

**Ожидаемый результат:** При сборе дерева или ягоды проигрывается звук `gather.mp3`.

---

### **Задача 2: Воспроизведение звука атаки**
**Описание:** При атаке должен проигрываться звук `click`. Нужно добавить его вызов в метод `CoreGame.attack`.

**Где работаем:**
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. В методе `attack` добавить вызов `SoundManager.play('click')`.

**Код для вставки (core.js, в метод attack):**
```javascript
attack: function() {
    if(!GameState.gameActive) return;
    
    const nearest = GameAI.findNearestEnemy(
        GameState.player.x, 
        GameState.player.y, 
        GameBalance.ATTACK_RADIUS
    );
    
    if(nearest) {
        const enemyId = nearest.id;
        const defeated = GameAI.damageEnemy(enemyId, GameBalance.PLAYER_DAMAGE);
        EffectsManager.addHitEffect(nearest.x, nearest.y);
        SoundManager.play('click');  // <-- Добавить эту строку
        
        if(defeated) {
            console.log("💀 Enemy defeated!");
        }
        return true;
    }
    
    return false;
},
```

**Ожидаемый результат:** При нажатии на кнопку "ATTACK" или ПКМ проигрывается звук удара.

---

### **Задача 3: Фоновая музыка с зацикливанием**
**Описание:** Фоновая музыка запускается, но не играет, так как файл `ambient` временно указан как `click.mp3`. Нужно либо заменить путь на реальный музыкальный файл, либо добавить проверку.

**Где работаем:**
- Файл: `js/main.js`
- Файл: `js/audio/sound.js`

**Что нужно сделать:**
1. В `main.js` в функции `checkAllLoaded` уже есть вызов `SoundManager.playMusic('ambient', 0.3)`. Нужно убедиться, что в `GameAssets.sounds` указан правильный путь к музыкальному файлу.
2. Если музыкального файла нет, можно временно зациклить `click.mp3` для демонстрации.

**Код для вставки (sound.js, в метод playMusic):**
```javascript
// Добавить проверку на зацикливание, если файл уже играет
playMusic: function(name, volume = 0.3) {
    const music = this.sounds[name];
    if(music) {
        if (!music.paused) {
            music.pause();
            music.currentTime = 0;
        }
        music.loop = true;
        music.volume = volume;
        music.play().catch(e => console.log("Music error:", e));
    } else {
        console.warn(`⚠️ Music track not found: ${name}`);
    }
},
```

**Ожидаемый результат:** При запуске игры начинает играть фоновая музыка (или хотя бы зацикленный звук клика).

---

### **Задача 4: Звук окончания игры**
**Описание:** При смерти игрока должен проигрываться звук `gameover`.

**Где работаем:**
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. В методе `update` при проверке смерти игрока добавить вызов `SoundManager.play('gameover')`.

**Код для вставки (core.js, в метод update):**
```javascript
// В конце метода update, после проверки GameState.player.hp <= 0:
if(GameState.player.hp <= 0) {
    GameState.gameActive = false;
    SoundManager.play('gameover');  // <-- Добавить эту строку
    SoundManager.stopMusic('ambient');
}
```

**Ожидаемый результат:** Когда здоровье игрока достигает 0, проигрывается звук окончания игры, и фоновая музыка останавливается.

</details>

---

## 🎮 **Команда Game State & UI**

<details>
<summary><strong>📁 Развернуть задание для команды State & UI</strong></summary>

### **Задача 1: Исправление отображения UI значений**
**Описание:** На панели UI отображаются значения здоровья, голода и дерева, но они могут быть некорректными или не обновляться.

**Где работаем:**
- Файл: `js/ui/ui.js`
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. Убедиться, что функция `drawUIPanel` вызывается из `CoreGame.render` и получает актуальные значения из `GameState`.
2. Проверить, что значения здоровья и голода отображаются целыми числами (без дробной части).

**Код для проверки (ui.js, функция drawUIPanel):**
```javascript
// Убедиться, что значения передаются правильно
window.drawUIPanel = function(ctx, health, hunger, wood, day) {
    // ... существующий код ...
    ctx.fillText(Math.floor(health), 50, 35);   // <-- Math.floor
    ctx.fillText(Math.floor(hunger), 140, 35);  // <-- Math.floor
    ctx.fillText(wood, 235, 35);                // <-- wood уже целое число
    ctx.fillText("🌞 Day " + day, 700, 35);
};
```

**Ожидаемый результат:** На панели UI отображаются целые числа здоровья, голода, дерева и дня.

---

### **Задача 2: Добавление полосок здоровья и голода**
**Описание:** В файле `ui.js` есть функции для рисования полосок здоровья и голода (`drawHealthBar`, `drawHungerBar`), но они не вызываются. Нужно интегрировать их в интерфейс.

**Где работаем:**
- Файл: `js/ui/ui.js`

**Что нужно сделать:**
1. В функции `drawUIPanel` добавить вызовы функций для рисования полосок.
2. Убедиться, что полоски отображаются под панелью или в другом удобном месте.

**Код для вставки (ui.js, в функцию drawUIPanel):**
```javascript
// Добавить в конец функции drawUIPanel после отрисовки текста:
// Рисуем полоски здоровья и голода
window.drawHungerHealth(ctx, hunger, health);
```

**Ожидаемый результат:** Под верхней панелью отображаются цветные полоски здоровья (красная) и голода (зеленая), а справа от каждой полоски — числовое значение.

---

### **Задача 3: Отображение индикатора цели движения**
**Описание:** При клике на карту появляется кружок-индикатор цели, но он может не отображаться или отображаться некорректно.

**Где работаем:**
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. В методе `render` убедиться, что индикатор цели рисуется только когда `GameState.player.targetX !== null`.

**Код для проверки (core.js, в метод render):**
```javascript
// Добавить в конец метода render, после отрисовки кнопок:
// Индикатор цели
if(GameState.player.targetX !== null) {
    const ctx = GameRenderer.ctx;
    ctx.beginPath();
    ctx.arc(GameState.player.targetX, GameState.player.targetY, 8, 0, Math.PI * 2);
    ctx.strokeStyle = "#ffaa44";
    ctx.lineWidth = 2;
    ctx.stroke();
}
```

**Ожидаемый результат:** При клике на игровом поле появляется оранжевый кружок, показывающий, куда движется игрок.

---

### **Задача 4: Исправление отображения текста "GAME OVER"**
**Описание:** При смерти игрока текст "GAME OVER" отображается, но может быть не виден из-за наложения других элементов.

**Где работаем:**
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. В методе `render` убедиться, что экран затемнения и текст Game Over рисуются поверх всего остального.

**Код для проверки (core.js, в метод render):**
```javascript
// Добавить в самый конец метода render, после всего:
// Game Over
if(!GameState.gameActive) {
    const ctx = GameRenderer.ctx;
    ctx.fillStyle = "rgba(0,0,0,0.8)";
    ctx.fillRect(0, 0, 800, 600);
    ctx.fillStyle = "#ff6666";
    ctx.font = "bold 32px monospace";
    ctx.fillText("GAME OVER", 310, 300);
    ctx.font = "14px monospace";
    ctx.fillStyle = "#fff";
    ctx.fillText("Press RESTART or R", 340, 360);
}
```

**Ожидаемый результат:** При смерти игрока экран темнеет, и по центру появляется надпись "GAME OVER".

</details>

---

## 🤖 **Команда AI & Logic**

<details>
<summary><strong>📁 Развернуть задание для команды AI & Logic</strong></summary>

### **Задача 1: Реализация движения врагов к игроку**
**Описание:** Враги должны двигаться к игроку, если он находится в радиусе видимости. Сейчас метод `GameAI.updateEnemies` вызывается, но не получает координаты игрока.

**Где работаем:**
- Файл: `js/core/ai.js`
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. Изменить вызов `GameAI.updateEnemies` в `CoreGame.update`, передав координаты игрока.
2. В `ai.js` обновить метод `updateEnemies` для приема координат.

**Код для вставки (core.js, в метод update):**
```javascript
// Заменить существующий вызов GameAI.updateEnemies(delta) на:
GameAI.updateEnemies(delta, GameState.player.x, GameState.player.y);
```

**Код для вставки (ai.js, обновить метод updateEnemies):**
```javascript
// Заменить существующий метод updateEnemies на этот:
updateEnemies: function(delta, playerX, playerY) {
    const speed = GameBalance.ENEMY_SPEED;
    
    for(let i = 0; i < this.enemies.length; i++) {
        const e = this.enemies[i];
        const dx = playerX - e.x;
        const dy = playerY - e.y;
        const dist = Math.hypot(dx, dy);
        
        // Двигаться только если игрок в радиусе 300 пикселей
        if(dist > 0.01 && dist < 300) {
            const move = speed * delta;
            e.x += (dx / dist) * move;
            e.y += (dy / dist) * move;
        }
        
        // Ограничение по границам карты
        e.x = Math.max(30, Math.min(770, e.x));
        e.y = Math.max(50, Math.min(540, e.y));
    }
},
```

**Ожидаемый результат:** Враги начинают двигаться к игроку, если он подходит к ним на расстояние 300 пикселей.

---

### **Задача 2: Реализация атаки врагов на игрока**
**Описание:** Враги должны наносить урон игроку, когда подходят достаточно близко. Сейчас есть метод `checkAttack`, но он не вызывается.

**Где работаем:**
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. В методе `CoreGame.update` добавить вызов `GameAI.checkAttack` для нанесения урона.

**Код для вставки (core.js, в метод update):**
```javascript
// Добавить после обновления врагов:
// Атака врагов на игрока
const attacker = GameAI.checkAttack(GameState.player.x, GameState.player.y);
if(attacker) {
    GameState.damagePlayer(delta * GameBalance.ENEMY_DAMAGE);
}
```

**Ожидаемый результат:** Когда враг подходит к игроку на расстояние 42 пикселя, он начинает наносить урон (8 единиц в секунду).

---

### **Задача 3: Спавн врагов на карте**
**Описание:** Враги должны появляться на карте с определенным интервалом, но не чаще одного раза в 12 секунд.

**Где работаем:**
- Файл: `js/core/ai.js`
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. В `CoreGame.update` уже есть логика спавна, но нужно убедиться, что `GameAI.spawnEnemy` работает корректно.
2. В `ai.js` обновить метод `spawnEnemy`, чтобы враг появлялся на краю карты.

**Код для проверки (ai.js):**
```javascript
// Убедиться, что метод spawnEnemy выглядит так:
spawnEnemy: function() {
    const side = Math.random() > 0.5 ? 50 : 750;
    const y = 150 + Math.random() * 350;
    const hp = GameBalance.ENEMY_BASE_HP + Math.random() * 15;
    this.addEnemy(side, y, hp);
},
```

**Ожидаемый результат:** Каждые 12 секунд на левом или правом краю карты появляется новый враг.

</details>

---

## 🔰 **Команда Core Mechanics**

<details>
<summary><strong>📁 Развернуть задание для команды Core</strong></summary>

### **Задача 1: Реализация сбора ресурсов с деревьев и кустов**
**Описание:** Сейчас при нажатии на кнопку GATHER или клавишу E ресурсы не собираются. Нужно реализовать логику сбора.

**Где работаем:**
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. В методе `CoreGame.gather` уже есть поиск ближайших деревьев и ягод. Нужно проверить, что он работает корректно.
2. Убедиться, что при сборе дерева игрок получает древесину, а при сборе ягод — восстанавливает голод.

**Код для проверки (core.js):**
```javascript
// В методе gather уже есть логика, но проверить:
if(nearestTree) {
    const gain = Math.min(nearestTree.tree.wood, GameBalance.GATHER_WOOD_AMOUNT);
    nearestTree.tree.wood -= gain;
    GameState.addWood(gain);
    EffectsManager.addPickupEffect(nearestTree.tree.x, nearestTree.tree.y);
    // ... остальной код
}
```

**Ожидаемый результат:** При нажатии на кнопку GATHER или клавишу E, если игрок находится рядом с деревом, он получает древесину, а дерево уменьшается. Если рядом с ягодой — восстанавливает голод.

---

### **Задача 2: Исправление движения игрока**
**Описание:** Игрок должен двигаться к месту клика. Сейчас метод `setPlayerTarget` вызывается, но движение может работать некорректно.

**Где работаем:**
- Файл: `js/state/state.js`
- Файл: `js/ui/input.js`

**Что нужно сделать:**
1. В `GameState.movePlayer` проверить, что игрок останавливается, когда достигает цели.

**Код для проверки (state.js):**
```javascript
// Убедиться, что в методе movePlayer есть эта логика:
movePlayer: function(delta, speed = 180) {
    if(!this.gameActive || this.player.targetX === null) return;
    
    let dx = this.player.targetX - this.player.x;
    let dy = this.player.targetY - this.player.y;
    let dist = Math.hypot(dx, dy);
    
    if(dist < 5) {
        this.player.targetX = null;  // <-- остановка при достижении цели
        return;
    }
    
    let move = speed * delta;
    this.player.x += (dx / dist) * move;
    this.player.y += (dy / dist) * move;
    // ...
}
```

**Ожидаемый результат:** Игрок плавно двигается к месту клика и останавливается, когда достигает цели.

---

### **Задача 3: Реализация атаки игрока**
**Описание:** При нажатии на кнопку ATTACK или ПКМ игрок должен атаковать ближайшего врага в радиусе атаки.

**Где работаем:**
- Файл: `js/core/core.js`

**Что нужно сделать:**
1. В методе `CoreGame.attack` уже есть логика поиска ближайшего врага и нанесения урона. Нужно убедиться, что она работает.
2. Добавить отрисовку эффекта удара (красная вспышка).

**Код для проверки (core.js):**
```javascript
attack: function() {
    if(!GameState.gameActive) return;
    
    const nearest = GameAI.findNearestEnemy(
        GameState.player.x, 
        GameState.player.y, 
        GameBalance.ATTACK_RADIUS
    );
    
    if(nearest) {
        const enemyId = nearest.id;
        const defeated = GameAI.damageEnemy(enemyId, GameBalance.PLAYER_DAMAGE);
        EffectsManager.addHitEffect(nearest.x, nearest.y);  // <-- эффект удара
        SoundManager.play('click');  // <-- звук
        // ...
    }
}
```

**Ожидаемый результат:** При нажатии на кнопку ATTACK или ПКМ, если враг находится в радиусе 60 пикселей, он получает урон, появляется красная вспышка и звук удара.

</details>

---

## 💼 **Команда Integration & QA**

<details>
<summary><strong>📁 Развернуть задание для команды QA</strong></summary>

### **Задача 1: Проверка работоспособности всех систем**
**Описание:** После того как все команды выполнят свои задачи, нужно провести интеграционное тестирование и убедиться, что все функции работают вместе.

**Где работаем:**
- Все файлы проекта

**Что нужно сделать:**
1. Запустить игру и проверить каждый пункт из списка:
   - [ ] Загружаются ли все картинки (проверить консоль на ошибки 404)?
   - [ ] Отображается ли фон (зеленый или текстура)?
   - [ ] Отображаются ли деревья и ягоды?
   - [ ] Отображается ли игрок (желтый круг с глазами)?
   - [ ] Отображается ли UI панель с иконками и полосками?
   - [ ] Двигается ли игрок при клике на карту?
   - [ ] Появляется ли оранжевый кружок цели?
   - [ ] Собираются ли ресурсы при нажатии GATHER/E?
   - [ ] Появляется ли золотая вспышка при сборе?
   - [ ] Атакует ли игрок врагов при нажатии ATTACK/ПКМ?
   - [ ] Появляется ли красная вспышка при атаке?
   - [ ] Двигаются ли враги к игроку?
   - [ ] Атакуют ли враги игрока?
   - [ ] Спавнятся ли новые враги каждые 12 секунд?
   - [ ] Играет ли музыка и звуки?
   - [ ] Появляется ли экран GAME OVER при смерти?
   - [ ] Работает ли кнопка RESTART и клавиша R?

---

### **Задача 2: Исправление критических багов**
**Описание:** Найти и исправить баги, которые мешают игре. Возможные проблемы:
- Игрок может выходить за границы карты.
- Враги могут появляться внутри игрока.
- Звуки могут накладываться друг на друга.

**Где работаем:**
- Все файлы проекта

**Что нужно сделать:**
1. Проверить ограничение координат игрока в `GameState.movePlayer` (должно быть от 30 до 770 по X и от 50 до 540 по Y).
2. В `GameAI.spawnEnemy` добавить проверку, чтобы враг не появлялся слишком близко к игроку.
3. В `SoundManager.play` добавить проверку, чтобы один и тот же звук не воспроизводился слишком часто.

**Код для вставки (ai.js, в метод spawnEnemy):**
```javascript
spawnEnemy: function() {
    let side, y;
    let player = GameState.player;
    let safe = false;
    let attempts = 0;
    
    while(!safe && attempts < 10) {
        side = Math.random() > 0.5 ? 50 : 750;
        y = 150 + Math.random() * 350;
        const distToPlayer = Math.hypot(side - player.x, y - player.y);
        if(distToPlayer > 100) safe = true;
        attempts++;
    }
    
    const hp = GameBalance.ENEMY_BASE_HP + Math.random() * 15;
    this.addEnemy(side, y, hp);
},
```

**Ожидаемый результат:** Игра работает стабильно, без вылетов, и все механики взаимодействуют друг с другом.

</details>

---

## 🎉 **Заключение**

После выполнения всех задач мы получим полностью работающую игру! Не забывайте:

1. **Коммуницировать** между командами — если вы меняете метод, который используется в другом файле, сообщите об этом коллегам.
2. **Тестировать** свои изменения после каждого этапа.
3. **Использовать консоль браузера** (F12) для отладки.
4. **Сохранять и перезагружать страницу** после каждого изменения.

</details>


