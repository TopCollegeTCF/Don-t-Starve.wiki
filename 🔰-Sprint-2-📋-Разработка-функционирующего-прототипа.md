> [!NOTE]
> Обновлено 07.04.2026

![Версия](https://img.shields.io/badge/версия-0.0.6-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![assets](https://img.shields.io/badge/assets-PNG-orange)
![audio](https://img.shields.io/badge/audio-MP3-blue)

<details> <summary><strong>📁 Часть 6: Расширение функционала</strong></summary>

## 📊 **Изменения между версиями v0.0.5 → v0.0.6**

### **Ключевые изменения:**

1. **Мир стал БОЛЬШЕ** - с 800x600 до 2400x1800 (в 9 раз больше!)
2. **Появилась система камеры** - следит за игроком по большому миру
3. **Мини-карта** - новый UI элемент для навигации
4. **Типы врагов** - 3 типа: patrol, guard, wander (вместо одного)
5. **Кластерная генерация мира** - деревья и ягоды растут группами
6. **Улучшенное ИИ** - разное поведение для каждого типа врага
7. **QA модуль** - добавили отладку и тестирование
8. **GameConfig** - новый файл конфигурации

---

# 🎯 **ПОДРОБНЫЕ ЗАДАНИЯ ДЛЯ КАЖДОЙ КОМАНДЫ**

---

## 🎨 **Команда Assets & Graphics**

<details>
<summary><strong>📁 Развернуть задание для команды Graphics</strong></summary>

### **Задача 1: Обновить загрузчик ассетов для работы с GameConfig**

**Где:** `js/graphics/assets.js`
**Что делать:** AssetLoader уже работает, но нужно добавить автоматическую загрузку из GameConfig

**Код для замены (в конец файла):**
```javascript
// Добавить после существующего кода
window.AssetLoader.loadFromConfig = function() {
    if(window.GameConfig && window.GameConfig.images) {
        console.log("🖼️ Loading images from GameConfig");
        this.loadAll(GameConfig.images, () => {
            console.log("✅ All GameConfig images loaded");
        });
    }
};

// Вызвать автоматически при загрузке
if(document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', () => {
        AssetLoader.loadFromConfig();
    });
} else {
    AssetLoader.loadFromConfig();
}
```

### **Задача 2: Добавить отрисовку разных типов врагов**

**Где:** `js/graphics/renderer.js` → метод `drawEnemy`
**Что делать:** Сделать визуальное отличие для patrol, guard, wander

**Найти строки с `drawEnemy` и ЗАМЕНИТЬ на:**
```javascript
drawEnemy: function(worldX, worldY, hp, maxHp, type) {
    const screen = this.worldToScreen(worldX, worldY);
    if(screen.x + 40 < 0 || screen.x - 40 > 800 || screen.y + 40 < 0 || screen.y - 40 > 600) return;
    
    const img = AssetLoader.getImage('enemy');
    if(img && img.complete) {
        this.ctx.drawImage(img, screen.x - 24, screen.y - 24, 48, 48);
    } else {
        // Рисуем разных врагов разными цветами
        switch(type) {
            case 'guard':
                this.ctx.fillStyle = "#883333";  // Красный - страж
                break;
            case 'patrol':
                this.ctx.fillStyle = "#336688";  // Синий - патрульный
                break;
            case 'wander':
                this.ctx.fillStyle = "#668833";  // Зелёный - бродяга
                break;
            default:
                this.ctx.fillStyle = "#663366";
        }
        this.ctx.beginPath();
        this.ctx.ellipse(screen.x, screen.y, 16, 20, 0, 0, Math.PI * 2);
        this.ctx.fill();
        
        // Глаза
        this.ctx.fillStyle = "#fff";
        this.ctx.fillRect(screen.x - 8, screen.y - 5, 4, 4);
        this.ctx.fillRect(screen.x + 4, screen.y - 5, 4, 4);
        
        // Зрачки (смотрят на игрока)
        this.ctx.fillStyle = "#000";
        this.ctx.fillRect(screen.x - 7, screen.y - 4, 2, 2);
        this.ctx.fillRect(screen.x + 5, screen.y - 4, 2, 2);
    }
    
    // Полоска здоровья
    this.ctx.fillStyle = "#aa3333";
    this.ctx.fillRect(screen.x - 28, screen.y - 38, 56, 5);
    this.ctx.fillStyle = "#ff6666";
    this.ctx.fillRect(screen.x - 28, screen.y - 38, 56 * (hp / maxHp), 5);
    
    // Иконка типа врага
    this.ctx.fillStyle = "white";
    this.ctx.font = "bold 10px monospace";
    const typeIcon = type === 'guard' ? '🛡️' : (type === 'patrol' ? '🚶' : '🌿');
    this.ctx.fillText(typeIcon, screen.x - 5, screen.y - 42);
}
```

### **Задача 3: Добавить отрисовку индикатора цели на мини-карте**

**Где:** `js/ui/ui.js` → функция `drawMinimap`
**Что делать:** Добавить крестик или круг в месте клика игрока

**Найти `drawMinimap` и добавить после отрисовки игрока:**
```javascript
// Добавить после отрисовки игрока
if(GameState.player.targetX !== null) {
    const targetScaleX = GameState.player.targetX * scaleX;
    const targetScaleY = GameState.player.targetY * scaleY;
    mCtx.beginPath();
    mCtx.arc(targetScaleX, targetScaleY, 3, 0, Math.PI * 2);
    mCtx.fillStyle = "rgba(255, 255, 255, 0.8)";
    mCtx.fill();
    mCtx.beginPath();
    mCtx.moveTo(targetScaleX - 5, targetScaleY);
    mCtx.lineTo(targetScaleX + 5, targetScaleY);
    mCtx.moveTo(targetScaleX, targetScaleY - 5);
    mCtx.lineTo(targetScaleX, targetScaleY + 5);
    mCtx.strokeStyle = "white";
    mCtx.lineWidth = 1;
    mCtx.stroke();
}
```

### **Задача 4: Добавить анимацию качания деревьев при сборе**

**Где:** `js/graphics/renderer.js` и `js/core/core.js`
**Что делать:** Добавить эффект встряски при сборе ресурса

**В `js/graphics/renderer.js` добавить:**
```javascript
// Добавить в начало файла
window.treeShakeEffects = {};

// В методе drawTree заменить на:
drawTree: function(worldX, worldY) {
    const screen = this.worldToScreen(worldX, worldY);
    if(screen.x + 40 < 0 || screen.x - 40 > 800 || screen.y + 50 < 0 || screen.y - 50 > 600) return;
    
    // Эффект тряски при сборе
    let shakeX = 0, shakeY = 0;
    const treeKey = `${worldX},${worldY}`;
    if(window.treeShakeEffects && window.treeShakeEffects[treeKey]) {
        const shake = window.treeShakeEffects[treeKey];
        shakeX = (Math.random() - 0.5) * shake.intensity;
        shakeY = (Math.random() - 0.5) * shake.intensity;
        shake.intensity *= 0.8;
        if(shake.intensity < 0.5) delete window.treeShakeEffects[treeKey];
    }
    
    const img = AssetLoader.getImage('tree');
    if(img && img.complete) {
        this.ctx.drawImage(img, screen.x - 32 + shakeX, screen.y - 48 + shakeY, 64, 64);
    } else {
        this.ctx.fillStyle = "#5d3a1a";
        this.ctx.fillRect(screen.x - 8 + shakeX, screen.y - 30 + shakeY, 16, 50);
        this.ctx.fillStyle = "#2d5a2c";
        this.ctx.beginPath();
        this.ctx.arc(screen.x + shakeX, screen.y - 25 + shakeY, 20, 0, Math.PI * 2);
        this.ctx.fill();
    }
}
```

**В `js/core/core.js` в методе `gather` добавить:**
```javascript
// После строки с trees[0].wood -= gain; добавить:
if(window.treeShakeEffects) {
    window.treeShakeEffects[`${trees[0].x},${trees[0].y}`] = { intensity: 5 };
}
```

</details>

---

## 🎼 **Команда Sound & Effects**

<details>
<summary><strong>📁 Развернуть задание для команды Sound</strong></summary>

### **Задача 1: Добавить дневной/ночной цикл со сменой музыки**

**Где:** `js/audio/sound.js` и `js/core/core.js`
**Что делать:** Разная музыка для дня и ночи

**В `js/audio/sound.js` добавить:**
```javascript
// Добавить в SoundManager
playDayMusic: function() {
    if(this.currentDayMusic) this.stopMusic(this.currentDayMusic);
    this.currentDayMusic = 'ambient_day';
    this.playMusic('ambient_day', 0.3);
},

playNightMusic: function() {
    if(this.currentDayMusic) this.stopMusic(this.currentDayMusic);
    this.currentDayMusic = 'ambient_night';
    this.playMusic('ambient_night', 0.25);
},

isNightTime: function(dayTimer, dayDuration) {
    return dayTimer > dayDuration * 0.6; // Ночь начинается с 60% дня
}
```

**В `js/core/core.js` в методе `update` добавить:**
```javascript
// После обновления dayTimer добавить:
const isNight = SoundManager.isNightTime(GameState.dayTimer, GameBalance.DAY_DURATION);
if(isNight && !this.wasNight) {
    SoundManager.playNightMusic();
    this.wasNight = true;
} else if(!isNight && this.wasNight) {
    SoundManager.playDayMusic();
    this.wasNight = false;
}
```

### **Задача 2: Добавить звук получения урона**

**Где:** `js/audio/sound.js` и `js/state/state.js`
**Что делать:** Воспроизводить звук "hit_player" при получении урона

**В `js/state/state.js` в методе `damagePlayer` добавить:**
```javascript
damagePlayer: function(amount) {
    this.player.hp -= amount;
    if(window.SoundManager) {
        SoundManager.play('hit_player');  // Добавить звук
    }
    if(this.player.hp <= 0) {
        this.gameActive = false;
    }
}
```

### **Задача 3: Добавить звук смены дня**

**Где:** `js/state/state.js` и `js/audio/sound.js`
**Что делать:** Звук петуха или колокола при наступлении нового дня

**В `js/state/state.js` в методе `nextDay` добавить:**
```javascript
nextDay: function() {
    this.day++;
    this.healPlayer(5);
    this.addHunger(8);
    if(window.SoundManager) {
        SoundManager.play('day_change');
    }
    console.log(`🌞 Day ${this.day}`);
}
```

### **Задача 4: Исправить отрисовку эффектов с учётом камеры**

**Где:** `js/audio/effects.js`
**Что делать:** Эффекты должны отображаться в мировых координатах, а не экранных

**Найти метод `draw` и ЗАМЕНИТЬ на:**
```javascript
draw: function(ctx, camera) {
    for(let e of this.effects) {
        const alpha = e.lifetime / e.maxLifetime;
        const radius = 20 * (1 - alpha);
        
        // Конвертация мировых координат в экранные
        const screenX = e.x - camera.x;
        const screenY = e.y - camera.y;
        
        // Проверка видимости на экране
        if(screenX + radius < 0 || screenX - radius > 800 || 
           screenY + radius < 0 || screenY - radius > 600) continue;
        
        if(e.type === 'pickup') {
            ctx.fillStyle = `rgba(255, 215, 0, ${alpha})`;
        } else {
            ctx.fillStyle = `rgba(255, 100, 100, ${alpha})`;
        }
        
        ctx.beginPath();
        ctx.arc(screenX, screenY, radius, 0, Math.PI * 2);
        ctx.fill();
    }
}
```

**ВАЖНО:** В `js/core/core.js` в методе `render` нужно передавать камеру:
```javascript
// Найти строку EffectsManager.draw(ctx) и заменить на:
EffectsManager.draw(ctx, GameCamera);
```

</details>

---

## 🎮 **Команда Game State & UI**

<details>
<summary><strong>📁 Развернуть задание для команды State & UI</strong></summary>

### **Задача 1: Добавить отображение текущего времени суток**

**Где:** `js/ui/ui.js` → функция `drawUIPanel`
**Что делать:** Добавить иконку солнца/луны с прогрессом дня

**В `drawUIPanel` добавить после отрисовки дня:**
```javascript
// Добавить после строки с Day
const dayProgress = GameState.dayTimer / GameBalance.DAY_DURATION;
const isNight = dayProgress > 0.6;

// Иконка времени суток
ctx.fillStyle = isNight ? "#aaaaff" : "#ffaa44";
ctx.font = "20px monospace";
ctx.fillText(isNight ? "🌙" : "☀️", 650, 35);

// Прогресс дня (полоска)
ctx.fillStyle = isNight ? "#4466aa" : "#ffcc66";
ctx.fillRect(670, 25, 30, 6);
ctx.fillStyle = isNight ? "#88aaff" : "#ffee88";
ctx.fillRect(670, 25, 30 * (isNight ? (dayProgress - 0.6) / 0.4 : dayProgress / 0.6), 6);
```

### **Задача 2: Добавить туман войны (Fog of War)**

**Где:** `js/graphics/renderer.js` и `js/ui/ui.js`
**Что делать:** Затемнять области, которые игрок не видит

**В `js/graphics/renderer.js` добавить метод:**
```javascript
drawFogOfWar: function(playerX, playerY, visionRadius = 200) {
    this.ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
    this.ctx.fillRect(0, 0, 800, 600);
    
    // Вырезаем видимую область (сложно, используем радиальный градиент)
    const screenPlayer = this.worldToScreen(playerX, playerY);
    const gradient = this.ctx.createRadialGradient(
        screenPlayer.x, screenPlayer.y, 0,
        screenPlayer.x, screenPlayer.y, visionRadius
    );
    gradient.addColorStop(0, 'rgba(0,0,0,0)');
    gradient.addColorStop(1, 'rgba(0,0,0,0.8)');
    
    this.ctx.globalCompositeOperation = 'destination-out';
    this.ctx.fillStyle = gradient;
    this.ctx.fillRect(0, 0, 800, 600);
    this.ctx.globalCompositeOperation = 'source-over';
}
```

**В `render` методе `CoreGame` добавить после отрисовки врагов:**
```javascript
// Добавить после отрисовки врагов
if(GameBalance.FOG_OF_WAR_ENABLED) {
    GameRenderer.drawFogOfWar(GameState.player.x, GameState.player.y, GameBalance.VISION_RADIUS);
}
```

### **Задача 3: Добавить анимацию мигания при низком здоровье**

**Где:** `js/ui/ui.js`
**Что делать:** Красный экран при здоровье ниже 30%

**Добавить новую функцию:**
```javascript
window.drawLowHealthOverlay = function(ctx, healthPercent) {
    if(healthPercent > 30) return;
    
    const intensity = 0.3 * (1 - healthPercent / 30);
    const blink = Math.sin(Date.now() * 0.01) * 0.5 + 0.5;
    
    ctx.fillStyle = `rgba(255, 0, 0, ${intensity * blink})`;
    ctx.fillRect(0, 0, 800, 600);
};
```

**В `render` методе `CoreGame` добавить:**
```javascript
// Добавить перед Game Over экраном
drawLowHealthOverlay(ctx, GameState.player.hp);
```

### **Задача 4: Добавить счётчик врагов на UI**

**Где:** `js/ui/ui.js` → `drawUIPanel`
**Что делать:** Показать количество врагов на карте

**Добавить в `drawUIPanel`:**
```javascript
// Добавить в конец функции
ctx.fillStyle = "#ff6666";
ctx.font = "12px monospace";
ctx.fillText(`👾 ${GameState.enemies.length}`, 750, 50);
```

</details>

---

## 🤖 **Команда AI & Logic**

<details>
<summary><strong>📁 Развернуть задание для команды AI & Logic</strong></summary>

### **Задача 1: Исправить баг с бесконечным спавном врагов**

**Где:** `js/state/state.js` → метод `spawnEnemy`
**Что делать:** Враги не должны спавниться прямо на игрока

**Найти метод `spawnEnemy` и ЗАМЕНИТЬ на:**
```javascript
spawnEnemy: function() {
    const enemyTypes = ['patrol', 'guard', 'wander'];
    const type = enemyTypes[Math.floor(Math.random() * enemyTypes.length)];
    
    let x, y;
    let attempts = 0;
    do {
        x = 100 + Math.random() * (GameConfig.WORLD_WIDTH - 200);
        y = 100 + Math.random() * (GameConfig.WORLD_HEIGHT - 200);
        attempts++;
        if(attempts > 50) break;
    } while(Math.hypot(x - this.player.x, y - this.player.y) < 300);
    
    const enemy = {
        id: Date.now() + Math.random(),
        x: x,
        y: y,
        hp: GameBalance.ENEMY_BASE_HP + Math.floor(Math.random() * 20),
        maxHp: GameBalance.ENEMY_BASE_HP + Math.floor(Math.random() * 20),
        type: type,
        behavior: this.createEnemyBehavior(type, x, y)
    };
    
    this.enemies.push(enemy);
    console.log(`👾 ${type} enemy spawned at (${Math.floor(x)},${Math.floor(y)})`);
    return enemy;
}
```

### **Задача 2: Добавить агродистанцию для врагов (не все сразу атакуют)**

**Где:** `js/core/ai.js` → метод `updateEnemies`
**Что делать:** Враги реагируют только если игрок в радиусе 200

**Найти условие агрессии и изменить:**
```javascript
// Найти строку if(distToPlayer < 200) и ЗАМЕНИТЬ на:
if(distToPlayer < (enemy.type === 'guard' ? 250 : 180)) {  // Стражи агрессивнее
    // Агрессия - преследование
    if(distToPlayer > 0.01) {
        const speedMultiplier = enemy.type === 'guard' ? 1.2 : (enemy.type === 'patrol' ? 0.9 : 1.0);
        moveX = (dx / distToPlayer) * GameBalance.ENEMY_SPEED * speedMultiplier;
        moveY = (dy / distToPlayer) * GameBalance.ENEMY_SPEED * speedMultiplier;
    }
} else {
    // ... остальное поведение
}
```

### **Задача 3: Добавить дроп ресурсов с врагов**

**Где:** `js/core/ai.js` → метод `damageEnemy`
**Что делать:** При смерти врага давать ресурсы

**Найти строку с удалением врага и ЗАМЕНИТЬ на:**
```javascript
if(enemy.hp <= 0) {
    const index = GameState.enemies.indexOf(enemy);
    if(index > -1) {
        // Дроп ресурсов
        const woodDrop = 5 + Math.floor(Math.random() * 10);
        GameState.addWood(woodDrop);
        console.log(`💰 Enemy dropped ${woodDrop} wood!`);
        
        // Эффект дропа
        if(window.EffectsManager) {
            EffectsManager.addPickupEffect(enemy.x, enemy.y);
        }
        
        GameState.enemies.splice(index, 1);
    }
    console.log(`☠️ Enemy defeated! Remaining: ${GameState.enemies.length}`);
    return true;
}
```

### **Задача 4: Добавить уклонение для врагов типа "wander"**

**Где:** `js/core/ai.js` → метод `wanderBehavior`
**Что делать:** Бродяги убегают при приближении игрока

**Заменить метод `wanderBehavior` на:**
```javascript
wanderBehavior: function(enemy, delta, playerX, playerY) {
    const distToPlayer = Math.hypot(enemy.x - playerX, enemy.y - playerY);
    
    // Если игрок близко - убегаем
    if(distToPlayer < 150) {
        const dx = enemy.x - playerX;
        const dy = enemy.y - playerY;
        const dist = Math.hypot(dx, dy);
        if(dist > 0.01) {
            return {
                x: (dx / dist) * GameBalance.ENEMY_SPEED * 0.8,
                y: (dy / dist) * GameBalance.ENEMY_SPEED * 0.8
            };
        }
    }
    
    // Иначе случайное блуждание
    enemy.behavior.wanderTimer += delta;
    if(enemy.behavior.wanderTimer > 3) {
        enemy.behavior.wanderTimer = 0;
        enemy.behavior.wanderAngle += (Math.random() - 0.5) * Math.PI;
    }
    return {
        x: Math.cos(enemy.behavior.wanderAngle) * GameBalance.ENEMY_SPEED * 0.4,
        y: Math.sin(enemy.behavior.wanderAngle) * GameBalance.ENEMY_SPEED * 0.4
    };
}
```

**И обновить вызов в `updateEnemies`:**
```javascript
// Найти строку с вызовом wanderBehavior и изменить на:
const wanderMove = this.wanderBehavior(enemy, delta, playerX, playerY);
```

</details>

---

## 🔰 **Команда Core Mechanics**

<details>
<summary><strong>📁 Развернуть задание для команды Core</strong></summary>

### **Задача 1: Исправить глобальные переменные и инициализацию**

**Где:** `js/main.js`
**Что делать:** Убрать дублирование и правильно инициализировать камеру

**Заменить весь файл `main.js` на:**
```javascript
// Главный файл инициализации игры
window.addEventListener('DOMContentLoaded', () => {
    console.log("🎮 Starting Don't Starve Clone v0.1.0...");
    
    // Проверка наличия GameConfig
    if(!window.GameConfig) {
        console.error("❌ GameConfig not loaded!");
        return;
    }
    
    // Инициализация камеры
    if(window.GameCamera && typeof GameCamera.init === 'function') {
        GameCamera.init();
    } else {
        console.warn("⚠️ GameCamera not available");
        window.GameCamera = { x: 0, y: 0, worldToScreen: (x,y) => ({x,y}) };
    }
    
    // Инициализация рендерера с камерой
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    if(window.GameRenderer) {
        GameRenderer.init(ctx, GameCamera);
    } else {
        console.error("❌ GameRenderer not loaded!");
    }
    
    // Инициализация обработчика ввода с камерой
    if(window.InputHandler) {
        InputHandler.init(canvas, GameCamera);
    }
    
    // Инициализация игрового состояния
    if(window.GameState) {
        GameState.init();
    } else {
        console.error("❌ GameState not loaded!");
    }
    
    // Запуск игрового цикла
    if(window.CoreGame) {
        CoreGame.start();
    }
    
    // Анимационный цикл
    let frameId;
    function animate(timestamp) {
        if(window.CoreGame) {
            CoreGame.gameLoop(timestamp);
        }
        frameId = requestAnimationFrame(animate);
    }
    
    frameId = requestAnimationFrame(animate);
    
    // Очистка при выгрузке
    window.addEventListener('beforeunload', () => {
        if(frameId) cancelAnimationFrame(frameId);
    });
    
    console.log("✅ Game initialized successfully!");
});
```

### **Задача 2: Добавить автоподбор ресурсов при движении**

**Где:** `js/core/core.js` → метод `update`
**Что делать:** Автоматически собирать ресурсы, если игрок проходит через них

**Добавить в метод `update`:**
```javascript
// Добавить после движения игрока
this.autoGatherResources();
```

**Добавить новый метод в `CoreGame`:**
```javascript
autoGatherResources: function() {
    if(!GameState.gameActive) return;
    
    const autoRadius = 25;  // Радиус автоподбора
    
    // Автосбор деревьев
    const trees = GameState.getTreesInRange(GameState.player.x, GameState.player.y, autoRadius);
    if(trees.length > 0) {
        const gain = Math.min(trees[0].wood, GameBalance.GATHER_WOOD_AMOUNT);
        trees[0].wood -= gain;
        GameState.addWood(gain);
        if(window.EffectsManager) {
            EffectsManager.addPickupEffect(trees[0].x, trees[0].y);
        }
        if(trees[0].wood <= 0) {
            GameState.removeTree(trees[0]);
        }
    }
    
    // Автосбор ягод
    const berries = GameState.getBerriesInRange(GameState.player.x, GameState.player.y, autoRadius);
    if(berries.length > 0) {
        const gain = Math.min(berries[0].count, GameBalance.GATHER_BERRY_AMOUNT);
        berries[0].count -= gain;
        GameState.addHunger(gain * GameBalance.BERRY_HUNGER_RESTORE);
        if(window.EffectsManager) {
            EffectsManager.addPickupEffect(berries[0].x, berries[0].y);
        }
        if(berries[0].count <= 0) {
            GameState.removeBerry(berries[0]);
        }
    }
}
```

### **Задача 3: Добавить FPS счётчик для отладки**

**Где:** `js/core/core.js`
**Что делать:** Показывать FPS в углу экрана

**Добавить в начало `CoreGame`:**
```javascript
// Добавить свойства
fpsCounter: 0,
fpsTimer: 0,
currentFPS: 0,
```

**В методе `update` добавить:**
```javascript
// Добавить в начало метода
this.fpsTimer += delta;
if(this.fpsTimer >= 1.0) {
    this.currentFPS = Math.round(this.fpsCounter / this.fpsTimer);
    this.fpsCounter = 0;
    this.fpsTimer = 0;
}
this.fpsCounter++;
```

**В методе `render` добавить:**
```javascript
// Добавить перед Game Over экраном
if(GameBalance.SHOW_FPS) {
    ctx.fillStyle = "rgba(0,0,0,0.5)";
    ctx.fillRect(5, 5, 50, 20);
    ctx.fillStyle = "#0f0";
    ctx.font = "10px monospace";
    ctx.fillText(`FPS: ${this.currentFPS}`, 8, 20);
}
```

**В `js/config/balance.js` добавить:**
```javascript
// Добавить в конец файла
SHOW_FPS: true,
FOG_OF_WAR_ENABLED: false,  // Пока выключено для производительности
VISION_RADIUS: 250
```

</details>

---

## 💼 **Команда Integration & QA**

<details>
<summary><strong>📁 Развернуть задание для команды QA</strong></summary>

### **Задача 1: Добавить проверку производительности**

**Где:** `js/tests/qa.js`
**Что делать:** Добавить замер времени выполнения рендера

**Добавить в `QAModule`:**
```javascript
// Добавить в объект QAModule
performanceCheck: function() {
    console.group("⚡ Performance Check");
    
    const startTime = performance.now();
    // Симулируем рендер 10 раз
    for(let i = 0; i < 10; i++) {
        if(window.GameRenderer && GameRenderer.ctx) {
            GameRenderer.drawGround();
        }
    }
    const endTime = performance.now();
    const avgTime = (endTime - startTime) / 10;
    
    console.log(`Average render time: ${avgTime.toFixed(2)}ms`);
    if(avgTime > 16) {
        console.warn("⚠️ Render time exceeds 16ms (60 FPS target)!");
    } else {
        console.log("✅ Performance looks good!");
    }
    
    console.log(`World size: ${GameConfig.WORLD_WIDTH}x${GameConfig.WORLD_HEIGHT}`);
    console.log(`Entities: ${GameState.world.trees.length + GameState.world.berries.length + GameState.enemies.length}`);
    
    console.groupEnd();
    return avgTime;
},

// Добавить в runTests вызов
runTests: function() {
    // ... существующие тесты ...
    this.performanceCheck();  // Добавить эту строку
}
```

### **Задача 2: Добавить тест коллизий и границ мира**

**Где:** `js/tests/qa.js`
**Что делать:** Проверить, что игрок не выходит за границы

**Добавить метод:**
```javascript
collisionTest: function() {
    console.group("🔲 Collision Test");
    
    const originalPos = { x: GameState.player.x, y: GameState.player.y };
    let errors = [];
    
    // Тест границ
    const bounds = [
        { x: -100, y: GameState.player.y, name: "left" },
        { x: GameConfig.WORLD_WIDTH + 100, y: GameState.player.y, name: "right" },
        { x: GameState.player.x, y: -100, name: "top" },
        { x: GameState.player.x, y: GameConfig.WORLD_HEIGHT + 100, name: "bottom" }
    ];
    
    for(let bound of bounds) {
        GameState.player.x = bound.x;
        GameState.player.y = bound.y;
        GameState.movePlayer(0.016, GameBalance.PLAYER_SPEED);
        
        if(GameState.player.x < 20 || GameState.player.x > GameConfig.WORLD_WIDTH - 20 ||
           GameState.player.y < 20 || GameState.player.y > GameConfig.WORLD_HEIGHT - 20) {
            errors.push(`Boundary ${bound.name} failed`);
        }
    }
    
    // Тест коллизий с деревьями
    GameState.player.x = originalPos.x;
    GameState.player.y = originalPos.y;
    let treeCollisions = 0;
    for(let tree of GameState.world.trees) {
        const dist = Math.hypot(GameState.player.x - tree.x, GameState.player.y - tree.y);
        if(dist < 30) treeCollisions++;
    }
    
    console.log(`Tree collisions detected: ${treeCollisions}`);
    if(errors.length > 0) {
        console.error("❌ Collision errors:", errors);
    } else {
        console.log("✅ All collision tests passed!");
    }
    
    // Восстановление позиции
    GameState.player.x = originalPos.x;
    GameState.player.y = originalPos.y;
    
    console.groupEnd();
    return errors.length === 0;
}
```

### **Задача 3: Добавить экспорт состояния для бэкапа**

**Где:** `js/tests/qa.js`
**Что делать:** Возможность сохранить и загрузить состояние игры

**Добавить методы:**
```javascript
exportGameState: function() {
    const saveData = {
        version: "0.1.0",
        timestamp: Date.now(),
        player: GameState.player,
        day: GameState.day,
        dayTimer: GameState.dayTimer,
        world: {
            trees: GameState.world.trees,
            berries: GameState.world.berries
        },
        enemies: GameState.enemies.map(e => ({
            x: e.x, y: e.y, hp: e.hp, maxHp: e.maxHp, type: e.type
        }))
    };
    
    const saveStr = JSON.stringify(saveData);
    localStorage.setItem('donut_starve_save', saveStr);
    console.log("💾 Game saved to localStorage!");
    return saveData;
},

loadGameState: function() {
    const saveStr = localStorage.getItem('donut_starve_save');
    if(!saveStr) {
        console.warn("No save found!");
        return false;
    }
    
    try {
        const saveData = JSON.parse(saveStr);
        GameState.player = saveData.player;
        GameState.day = saveData.day;
        GameState.dayTimer = saveData.dayTimer;
        GameState.world.trees = saveData.world.trees;
        GameState.world.berries = saveData.world.berries;
        GameState.enemies = saveData.enemies.map(e => ({
            ...e,
            id: Date.now() + Math.random(),
            behavior: GameState.createEnemyBehavior(e.type, e.x, e.y)
        }));
        console.log("📀 Game loaded from save!");
        return true;
    } catch(e) {
        console.error("Failed to load save:", e);
        return false;
    }
},

// Добавить в debug команды
setupDebugCommands: function() {
    // ... существующие команды ...
    window.debug.save = () => this.exportGameState();
    window.debug.load = () => this.loadGameState();
    window.debug.perf = () => this.performanceCheck();
    window.debug.collision = () => this.collisionTest();
    // Обновить help
}
```

### **Задача 4: Исправить дублирование кода в EffectsManager**

**Где:** `js/audio/effects.js`
**Что делать:** Удалить дублирующийся метод `addPickupEffect`

**В файле `effects.js` найти и удалить второй (нижний) метод `addPickupEffect`, оставить только один (первый).**

Файл должен выглядеть так (без дублирования):
```javascript
window.EffectsManager = {
    effects: [],
    
    addPickupEffect: function(x, y) {
        this.effects.push({
            x: x, y: y,
            lifetime: 0.4,
            maxLifetime: 0.4,
            type: 'pickup'
        });
        SoundManager.play('gather');
    },
    
    addHitEffect: function(x, y) {
        this.effects.push({
            x: x, y: y,
            lifetime: 0.3,
            maxLifetime: 0.3,
            type: 'hit'
        });
        SoundManager.play('hit');
    },
    
    update: function(delta) {
        for(let i = this.effects.length - 1; i >= 0; i--) {
            this.effects[i].lifetime -= delta;
            if(this.effects[i].lifetime <= 0) {
                this.effects.splice(i, 1);
            }
        }
    },
    
    draw: function(ctx, camera) {
        for(let e of this.effects) {
            const alpha = e.lifetime / e.maxLifetime;
            const radius = 20 * (1 - alpha);
            
            const screenX = e.x - camera.x;
            const screenY = e.y - camera.y;
            
            if(e.type === 'pickup') {
                ctx.fillStyle = `rgba(255, 215, 0, ${alpha})`;
            } else {
                ctx.fillStyle = `rgba(255, 100, 100, ${alpha})`;
            }
            
            ctx.beginPath();
            ctx.arc(screenX, screenY, radius, 0, Math.PI * 2);
            ctx.fill();
        }
    }
};
```

</details>

---

## 📋 **План интеграции (для всей команды)**

### **Порядок слияния изменений:**

1. **Команда Core** → обновить `main.js` и `core.js`
2. **Команда State** → обновить `state.js` (метод spawnEnemy)
3. **Команда Graphics** → обновить `renderer.js` и `assets.js`
4. **Команда AI** → обновить `ai.js`
5. **Команда Sound** → обновить `effects.js` и `sound.js`
6. **Команда UI** → обновить `ui.js`
7. **Команда QA** → финальная проверка и добавление тестов

### **Критические моменты для проверки:**
- ✅ Камера правильно конвертирует координаты
- ✅ Мини-карта отображается корректно
- ✅ Враги спавнятся не на игроке
- ✅ Звуки проигрываются (проверить консоль)
- ✅ Производительность не падает ниже 30 FPS

### **Советы:**
- Используйте `console.log` с меткой команды: `console.log("[Graphics] Tree shaking enabled")`
- Тестируйте на большом мире (2400x1800) - проверьте, что камера не вылетает
- При возникновении ошибок - проверьте порядок подключения скриптов в HTML

</details>


> [!NOTE]
> Обновлено 13.04.2026

![Версия](https://img.shields.io/badge/версия-0.0.7-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![assets](https://img.shields.io/badge/assets-PNG-orange)
![audio](https://img.shields.io/badge/audio-MP3-blue)


---

<details> <summary><strong>📁 Часть 7: Выявление проблем </strong></summary>

## 🎯 **Цель этапа**


---

## 📁 **Общая структура проекта после этапа**


---

## 🎨 **Команда Assets & Graphics (2-3 человека)**

<details>
<summary><strong>📁 Развернуть задание для команды Graphics</strong></summary>

### **Задача 1:**

Нужно создать новый скрипт в папке graphics и назвать его camera.js, после необходимо поместить код в скрипт и проверить ссылки в html файле.

```javascript
// Камера
window.GameCamera = {
    x: 0,
    y: 0,
    targetX: 0,
    targetY: 0,
    width: 800,
    height: 600,
    
    init: function() {
        this.reset();
    },
    
    worldToScreen: function(worldX, worldY) {
        return {
            x: worldX - this.x,
            y: worldY - this.y
        };
    }
};

```

---

### **Задача 2: **

Нужно добавить эти два метода в camera.js середину скрипта, эти методы позволяют контролировать правильно камеру

```javascript
    reset: function() {
        if(GameState && GameState.player) {
            this.x = GameState.player.x - this.width / 2;
            this.y = GameState.player.y - this.height / 2;
            this.targetX = this.x;
            this.targetY = this.y;
        }
    },
    
    update: function(playerX, playerY, delta) {
        this.targetX = playerX - this.width / 2;
        this.targetY = playerY - this.height / 2;
        
        this.targetX = Math.max(0, Math.min(GameConfig.WORLD_WIDTH - this.width, this.targetX));
        this.targetY = Math.max(0, Math.min(GameConfig.WORLD_HEIGHT - this.height, this.targetY));
        
        this.x += (this.targetX - this.x) * GameConfig.CAMERA_SMOOTH;
        this.y += (this.targetY - this.y) * GameConfig.CAMERA_SMOOTH;
    },
```

---

### **Задача 3: **

Вначале файла renderer.js после определения переменной канваса (ctx) - определите камеру

```javascript
    camera: null,
```

После этого инициализируйте ее в методе init и добавьте в аргументы этого метода.

```javascript
    this.camera = camera;
```

Откройте файл renderer.js и после инициализации вставьте этот метод - он отвечает за синхронизацию координат между камерой и миром.

```javascript
    worldToScreen: function(worldX, worldY) {
        return this.camera.worldToScreen(worldX, worldY);
    },
```



---

### **Задача 4: **

Обновите полностью `assets.js`

```javascript
function helloGraphics() {
    console.log("🎨 Graphics & Assets ready");
}

window.AssetLoader = {
    images: {},
    loadedCount: 0,
    totalImages: 0,
    onComplete: null,
    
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
    
    loadAll: function(imagesList, callback) {
        this.onComplete = callback;
        const names = Object.keys(imagesList);
        this.totalImages = names.length;
        this.loadedCount = 0;
        
        if(this.totalImages === 0 && callback) {
            callback();
            return;
        }
        
        for(let i = 0; i < names.length; i++) {
            const name = names[i];
            const path = imagesList[name];
            this.registerImage(name, path);
        }
    },
    
    getImage: function(name) {
        return this.images[name] || null;
    }
};

helloGraphics();
```


</details>

---

## 🎼 **Команда Sound & Effects**

<details>
<summary><strong>📁 Развернуть задание для команды Sound</strong></summary>

### **Задача 1: **

Убедитесь что конфигурация config.js сейчас выглядит именно так, если чего то не хватает - добавьте!

```javascript
// Добавить в конец файла config.js
window.GameConfig = {
    WORLD_WIDTH: 2400,
    WORLD_HEIGHT: 1800,
    CAMERA_SMOOTH: 0.1,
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
        hit: 'assets/sounds/hit.mp3',
        ambient: 'assets/sounds/ambient.mp3',
        gameover: 'assets/sounds/gameover.mp3'
    }
};

// Загружаем изображения из GameConfig
window.addEventListener('DOMContentLoaded', () => {
    // Загрузка изображений из конфига
    if(window.GameConfig && window.GameConfig.images && window.AssetLoader) {
        console.log("🖼️ Loading images from config:", Object.keys(GameConfig.images));
        AssetLoader.loadAll(GameConfig.images, () => {
            console.log("✅ All images loaded successfully!");
        });
    }
});

```


---


### **Задача 2:**

Убедитесь что конфигурация balance.js сейчас выглядит именно так, если чего то не хватает - добавьте!

```javascript
// Баланс игры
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
    DAY_DURATION: 30, // секунд
    ENEMY_SPAWN_DELAY: 12, // секунд
    MAX_ENEMIES: 12
};

console.log("⚖️ Balance loaded");
```


---



</details>

---

## 🎮 **Команда Game State & UI **

<details>
<summary><strong>📁 Развернуть задание для команды State & UI</strong></summary>

### **Задача 1: **
Сейчас возникает ошибка из за недостающего метода, определите его исходя из логов в консоле.

```javascript
 getTreesInRange: function(x, y, radius) {
        return this.trees.filter(tree => 
            Math.hypot(tree.x - x, tree.y - y) < radius && tree.wood > 0
        );
    },
```
Так же не хватает метода на автосбор ягод - добавьте по аналогии.

```javascript
 getBerriesInRange: function(x, y, radius) {
        return this.berries.filter(berry => 
            Math.hypot(berry.x - x, berry.y - y) < radius && berry.count > 0
        );
    },
```
---

### **Задача 2: **


---

### **Задача 3: **


---

### **Задача 4: **


</details>

---

## 🤖 **Команда AI & Logic **

<details>
<summary><strong>📁 Развернуть задание для команды AI & Logic</strong></summary>

### **Задача 1: **

Зайдите в файл `ai.js` уберите все дубликаты функций и объявлений при этом нужно что бы остался новый вариант!

---

### **Задача 2: **

Свяжитесь с командой State&UI и убедите их добавить недостающие методы в код state.js, пример кода скиньте в чат дискуссии - общий или отдельный.

```javascript
 // ДОБАВИТЬ эти методы
    getTrees: function() {
        return this.world.trees;
    },
    
    getBerries: function() {
        return this.world.berries;
    }
```


---

### **Задача 3:l**


</details>

---

## 🔰 **Команда Core Mechanics **

<details>
<summary><strong>📁 Развернуть задание для команды Core</strong></summary>

### **Задача 1**

Убедитесь что ваш метод render (глобальный отрисовщик) имеет такую структуру - проверки и последовательные вызовы, если ваш метод отличается замените его на эту версию!

```javascript
 render: function() {
        if(!GameRenderer.ctx || !GameState) return;
        
        const ctx = GameRenderer.ctx;
        
        // Очистка и фон
        GameRenderer.drawGround();
        
        // Деревья
        for(let tree of GameState.world.trees) {
            GameRenderer.drawTree(tree.x, tree.y);
        }
        
        // Ягоды
        for(let berry of GameState.world.berries) {
            GameRenderer.drawBerry(berry.x, berry.y, berry.count);
        }
        
        // Враги
        for(let enemy of GameState.enemies) {
            GameRenderer.drawEnemy(enemy.x, enemy.y, enemy.hp, enemy.maxHp, enemy.type);
        }
        
        // Игрок
        GameRenderer.drawPlayer(GameState.player.x, GameState.player.y, GameState.player.hp);
        
        // Эффекты
        if(window.EffectsManager && GameCamera) {
            EffectsManager.draw(ctx, GameCamera);
        }
        
        // UI
        if(window.drawUIPanel) {
            drawUIPanel(ctx, 
                GameState.player.hp, 
                GameState.player.hunger, 
                GameState.player.wood, 
                GameState.day
            );
        }
        
        if(window.drawUIButtons) {
            drawUIButtons(ctx);
        }
        
        if(window.drawMinimap && GameCamera) {
            drawMinimap(ctx, GameCamera);
        }
        
        // Game Over экран
        if(!GameState.gameActive) {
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
```

---

### **Задача 2: **
В скрипте ui.js найдите эти две строчки если они есть - добавьте проверку или просто замените их на эту условную конструкцию

```javascript
    if(window.GameRenderer) {
        GameRenderer.drawUIcon('heart', 10, 12, health);
        GameRenderer.drawUIcon('meat', 100, 12, hunger);
    }
```

Свяжитесь с командой Graphics и через дискуссии в общем или отдельном чате передайте им метод `drawUIcon` для вставки в скрипт `renderer.js` - уточните что метод необходимо поместить среди прочих уже имеющихся и обязательно проверить запятые после каждого кроме последнего.

```javascript
drawUIcon: function(iconName, x, y, value) {
        const img = AssetLoader.getImage(iconName);
        if(img && img.complete) {
            this.ctx.drawImage(img, x, y, 28, 28);
        } else {
            this.ctx.fillStyle = iconName === 'heart' ? "#ff3366" : "#ffaa33";
            this.ctx.fillRect(x, y, 28, 28);
        }
        this.ctx.fillStyle = "white";
        this.ctx.font = "bold 18px monospace";
        this.ctx.fillText(Math.floor(value), x + 35, y + 22);
    }
```

---

### **Задача 3: **

После переменной `player` в самом начале `state.js` добавьте новую переменную `world` - это настройки мира. После этого удалите обычные `trees` и `berries` которые находятся чуть ниже, они не должны дублироваться - теперь мы должны перед обращением к деревьям и ягодам глобально обращаться сперва к миру (world).

```javascript
world: {
        trees: [],
        berries: [],
        width: GameConfig.WORLD_WIDTH,
        height: GameConfig.WORLD_HEIGHT
    },
```
Перед функцией `reset` добавьте новую функцию - это генерация нашего мира!

```javascript
generateWorld: function() {
        this.world.trees = [];
        this.world.berries = [];
        
        // Генерация деревьев кластерами
        const treeClusters = 12;
        for(let c = 0; c < treeClusters; c++) {
            const centerX = 200 + Math.random() * (GameConfig.WORLD_WIDTH - 400);
            const centerY = 150 + Math.random() * (GameConfig.WORLD_HEIGHT - 300);
            const clusterSize = 4 + Math.floor(Math.random() * 6);
            
            for(let i = 0; i < clusterSize; i++) {
                const angle = Math.random() * Math.PI * 2;
                const radius = 40 + Math.random() * 70;
                this.world.trees.push({
                    x: Math.max(50, Math.min(GameConfig.WORLD_WIDTH - 50, centerX + Math.cos(angle) * radius)),
                    y: Math.max(50, Math.min(GameConfig.WORLD_HEIGHT - 50, centerY + Math.sin(angle) * radius)),
                    wood: 12 + Math.floor(Math.random() * 10)
                });
            }
        }
        
        // Генерация ягод
        const berryClusters = 8;
        for(let c = 0; c < berryClusters; c++) {
            const centerX = 150 + Math.random() * (GameConfig.WORLD_WIDTH - 300);
            const centerY = 100 + Math.random() * (GameConfig.WORLD_HEIGHT - 200);
            const clusterSize = 3 + Math.floor(Math.random() * 4);
            
            for(let i = 0; i < clusterSize; i++) {
                const angle = Math.random() * Math.PI * 2;
                const radius = 30 + Math.random() * 50;
                this.world.berries.push({
                    x: Math.max(40, Math.min(GameConfig.WORLD_WIDTH - 40, centerX + Math.cos(angle) * radius)),
                    y: Math.max(40, Math.min(GameConfig.WORLD_HEIGHT - 40, centerY + Math.sin(angle) * radius)),
                    count: 6 + Math.floor(Math.random() * 8)
                });
            }
        }
        
    },


Саму функцию `reset` замените полностью!

```javascript
reset: function() {
        this.gameActive = true;
        this.player = {
            x: GameConfig.WORLD_WIDTH / 2,
            y: GameConfig.WORLD_HEIGHT / 2,
            hp: 100,
            hunger: 100,
            wood: 0,
            targetX: null,
            targetY: null
        };
        this.day = 1;
        this.dayTimer = 0;
        this.spawnTimer = 0;
        this.generateWorld();
        this.enemies = [];
        
        // Создаем начальных врагов
        for(let i = 0; i < 6; i++) {
            this.spawnEnemy();
        }
    },
```

```

</details>

---

## 💼 **Команда Integration & QA **

<details>
<summary><strong>📁 Развернуть задание для команды QA</strong></summary>

### **Задача 1:**

Проверьте работе команды State&UI - после их правок в консоле сохранятся ошибки - это из за того что деревья и ягоды стали принадлежать миру, следует обозначить команде цель добавлять `world` перед обращением к этим переменным, но не делать это за них.

```javascript
getTreesInRange: function(x, y, radius) {
        return this.world.trees.filter(tree => 
            Math.hypot(tree.x - x, tree.y - y) < radius && tree.wood > 0
        );
    },

    getBerriesInRange: function(x, y, radius) {
        return this.world.berries.filter(berry => 
            Math.hypot(berry.x - x, berry.y - y) < radius && berry.count > 0
        );
    },
```

После этого сообщить команде Core о том что в `core.js` при обращении к `GameState.trees` и `GameState.berries` требуется также обращаться прежде к `world` объекту в котором они теперь находятся.

---

### **Задача 2: **

По тому же принципу нужно передать команде state&ui информацию о том что нужно добавить новый метод в `state.js`, но передача должна состояться через общий или отдельный чат в дискуссиях!

```javascript
createEnemyBehavior: function(type, x, y) {
        switch(type) {
            case 'patrol':
                return {
                    patrolPoints: [
                        { x: x - 100 + Math.random() * 200, y: y - 100 + Math.random() * 200 },
                        { x: x - 100 + Math.random() * 200, y: y - 100 + Math.random() * 200 },
                        { x: x - 100 + Math.random() * 200, y: y - 100 + Math.random() * 200 }
                    ],
                    currentPatrolIndex: 0
                };
            case 'guard':
                return {
                    guardPoint: { x: x, y: y, radius: 80 }
                };
            case 'wander':
                return {
                    wanderAngle: Math.random() * Math.PI * 2,
                    wanderTimer: 0
                };
            default:
                return {};
        }
    },
```


</details>



</details>


![divider](https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif)


> [!NOTE]
> Обновлено 15.04.2026

![Версия](https://img.shields.io/badge/версия-0.0.8-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![assets](https://img.shields.io/badge/assets-PNG-orange)
![audio](https://img.shields.io/badge/audio-MP3-blue)


<details> <summary><strong>📁 Часть 8: Переход на классовую структуру </strong></summary>


## 🎯 **Цель этапа**

Создать полностью рабочую версию прототипа исходя из концепта классовой структуры. Меняем функции на методы, инициализацию на конструктор, объекты на классы и делаем глобальный доступ.

## 📁 **Общая структура проекта после этапа**

```
Don-t-Starve/
├── index.html
├── assets/
│   ├── images/
│   │   ├── player.png, enemy.png, tree.png, berry.png
│   │   ├── ground.png, heart.png, meat.png, button.png
│   └── audio/sounds/
│       ├── click.mp3, gather.mp3, hit.mp3
│       └── ambient.mp3, gameover.mp3
└── js/
    ├── config/
    │   ├── config.js
    │   └── balance.js
    ├── state/
    │   └── state.js
    ├── graphics/
    │   ├── assets.js
    │   ├── camera.js
    │   └── renderer.js
    ├── audio/
    │   ├── sound.js
    │   └── effects.js
    ├── ui/
    │   └── input.js
    ├── core/
    │   ├── ai.js
    │   └── core.js
    ├── main.js
    └── tests/
        └── qa.js
```

---

## 🎨 **Команда Assets & Graphics**

<details>
<summary><strong>📁 Развернуть задание для команды Graphics</strong></summary>

### **Задача 1: Создание файла assets.js (загрузчик изображений)**

**Шаг 1 - Создайте пустой класс с конструктором:**
```javascript
// js/graphics/assets.js
class AssetLoader {
    constructor() {
        // Хранилище загруженных изображений (ключ -> изображение)
        this.images = new Map();
        // Счетчик загруженных файлов
        this.loadedCount = 0;
        // Общее количество файлов для загрузки
        this.totalImages = 0;
        // Функция, которая вызовется после загрузки всех файлов
        this.onComplete = null;
    }
}

// Создаем глобальный экземпляр класса
window.assetLoader = new AssetLoader();
```

**Как это работает:** 
- `Map()` - специальный объект для хранения пар ключ-значение
- `loadedCount` - считает сколько картинок уже загружено
- `totalImages` - сколько всего нужно загрузить
- `onComplete` - колбэк функция, которая выполнится когда всё загрузится

---

**Шаг 2 - Добавьте метод loadAll:**
```javascript
// Добавьте этот метод ВНУТРЬ класса AssetLoader
loadAll(imagesList, callback) {
    // Сохраняем функцию, которую нужно вызвать по завершению
    this.onComplete = callback;
    
    // Преобразуем объект в массив пар [ключ, значение]
    const entries = Object.entries(imagesList);
    
    // Устанавливаем общее количество изображений
    this.totalImages = entries.length;
    
    // Сбрасываем счетчик загруженных
    this.loadedCount = 0;
    
    // Запускаем загрузку каждого изображения
    for (let i = 0; i < entries.length; i++) {
        const name = entries[i][0];  // например: 'player'
        const path = entries[i][1];  // например: 'assets/images/player.png'
        this.loadImage(name, path);
    }
}
```

**Как это работает:**
- `Object.entries()` превращает объект `{player: "path", enemy: "path"}` в массив `[["player","path"], ["enemy","path"]]`
- Для каждой пары вызывается `loadImage`
- После загрузки всех изображений выполнится `callback`

---

**Шаг 3 - Добавьте метод loadImage:**
```javascript
// Добавьте этот метод ВНУТРЬ класса AssetLoader
loadImage(name, path) {
    // Создаем новый объект Image
    const img = new Image();
    
    // Сохраняем ссылку на this (потому что внутри onload this будет другим)
    const self = this;
    
    // Что делать когда изображение загрузится
    img.onload = function() {
        // Сохраняем изображение в Map под именем name
        self.images.set(name, img);
        // Увеличиваем счетчик
        self.loadedCount++;
        console.log(`✅ Loaded: ${name} (${self.loadedCount}/${self.totalImages})`);
        
        // Если все загрузились - вызываем колбэк
        if (self.loadedCount === self.totalImages && self.onComplete) {
            console.log("🎉 All assets loaded!");
            self.onComplete();
        }
    };
    
    // Что делать если ошибка загрузки
    img.onerror = function() {
        console.error(`❌ Failed to load: ${name} from ${path}`);
        self.loadedCount++;
        if (self.loadedCount === self.totalImages && self.onComplete) {
            self.onComplete();
        }
    };
    
    // Запускаем загрузку
    img.src = path;
}
```

**Как это работает:**
- `new Image()` создает HTML элемент изображения
- `img.onload` - событие, которое сработает когда картинка загрузится
- `self.images.set(name, img)` - сохраняет картинку в коллекцию
- `img.src = path` - начинает загрузку по указанному пути

---

**Шаг 4 - Добавьте метод getImage:**
```javascript
// Добавьте этот метод ВНУТРЬ класса AssetLoader
getImage(name) {
    // Возвращает изображение по имени или null если не найдено
    return this.images.get(name) || null;
}
```

**Как это работает:**
- `this.images.get(name)` - достает изображение из Map по ключу
- `|| null` - если ничего не найдено, вернет null

---

**Структура методов assets.js после всех шагов:**
```javascript
// js/graphics/assets.js
class AssetLoader {
    constructor() {
        
    }
    
    loadAll(imagesList, callback) {
        
    }
    
    loadImage(name, path) {
        
    }
    
    getImage(name) {
       
    }
}

window.assetLoader = new AssetLoader();

```

---

### **Задача 2: Создание файла camera.js (камера)**

**Шаг 1 - Создайте класс GameCamera:**
```javascript
// js/graphics/camera.js
class GameCamera {
    constructor() {
        // Текущая позиция камеры
        this.x = 0;
        this.y = 0;
        // Целевая позиция (куда камера стремится)
        this.targetX = 0;
        this.targetY = 0;
        // Размер экрана
        this.width = 800;
        this.height = 600;
    }
}
```

**Как это работает:**
- Камера "следит" за игроком
- `x, y` - текущие координаты левого верхнего угла камеры
- `targetX, targetY` - куда камера должна переместиться

---

**Шаг 2 - Добавьте метод reset:**
```javascript
// Добавьте в класс GameCamera
reset(playerX, playerY) {
    // Центрируем камеру на игроке
    this.x = playerX - this.width / 2;
    this.y = playerY - this.height / 2;
    this.targetX = this.x;
    this.targetY = this.y;
    this.clamp();
}
```

**Как это работает:**
- Вычитаем половину экрана, чтобы игрок был по центру
- `clamp()` ограничивает камеру границами мира

---

**Шаг 3 - Добавьте метод clamp:**
```javascript
// Добавьте в класс GameCamera
clamp() {
    // Не даем камере выйти за границы мира
    this.targetX = Math.max(0, Math.min(window.gameConfig.WORLD_WIDTH - this.width, this.targetX));
    this.targetY = Math.max(0, Math.min(window.gameConfig.WORLD_HEIGHT - this.height, this.targetY));
}
```

**Как это работает:**
- `Math.max(0, value)` - не дает стать меньше 0
- `Math.min(limit, value)` - не дает стать больше предела

---

**Шаг 4 - Добавьте метод update:**
```javascript
// Добавьте в класс GameCamera
update(playerX, playerY, delta) {
    // Куда должна смотреть камера
    this.targetX = playerX - this.width / 2;
    this.targetY = playerY - this.height / 2;
    
    // Ограничиваем границами
    this.clamp();
    
    // Плавно перемещаем камеру (0.1 - скорость сглаживания)
    this.x += (this.targetX - this.x) * window.gameConfig.CAMERA_SMOOTH;
    this.y += (this.targetY - this.y) * window.gameConfig.CAMERA_SMOOTH;
}
```

**Как это работает:**
- `delta` - время между кадрами (не используется здесь, но нужно для совместимости)
- Плавное движение создается за счет перемещения на 10% от разницы

---

**Шаг 5 - Добавьте метод worldToScreen:**
```javascript
// Добавьте в класс GameCamera
worldToScreen(worldX, worldY) {
    return {
        x: worldX - this.x,
        y: worldY - this.y
    };
}
```

**Как это работает:**
- Преобразует мировые координаты в экранные
- Например: игрок на (1200,900), камера на (400,300) → экранные координаты (800,600)

---

**Структура методов camera.js:**
```javascript
// js/graphics/camera.js
class GameCamera {
    constructor() {
        
    }
    
    reset(playerX, playerY) {
       
    }
    
    clamp() {
       
    }
    
    update(playerX, playerY, delta) {
       
    }
    
    worldToScreen(worldX, worldY) {
       
    }
}
```

---

### **Задача 3: Создание файла renderer.js (отрисовщик)**

**Шаг 1 - Создайте класс GameRenderer:**
```javascript
// js/graphics/renderer.js
class GameRenderer {
    constructor(ctx, camera) {
        // Контекст рисования Canvas
        this.ctx = ctx;
        // Ссылка на камеру
        this.camera = camera;
    }
}
```

**Как это работает:**
- `ctx` - позволяет рисовать на canvas
- `camera` - нужна для преобразования координат

---

**Шаг 2 - Добавьте вспомогательные методы:**
```javascript
// Добавьте в класс GameRenderer
worldToScreen(worldX, worldY) {
    return this.camera.worldToScreen(worldX, worldY);
}

isVisible(screen, margin = 40) {
    return !(screen.x + margin < 0 || screen.x - margin > 800 || 
             screen.y + margin < 0 || screen.y - margin > 600);
}
```

**Как это работает:**
- `isVisible` проверяет, находится ли объект на экране (для оптимизации)

---

**Шаг 3 - Добавьте метод drawGround:**
```javascript
// Добавьте в класс GameRenderer
drawGround() {
    const img = window.assetLoader.getImage('ground');
    
    // Если есть загруженная текстура земли
    if (img && img.complete) {
        this.ctx.drawImage(img, 0, 0, 800, 600);
    } else {
        // Иначе рисуем градиентный фон
        const gradient = this.ctx.createLinearGradient(0, 0, 0, 600);
        gradient.addColorStop(0, '#2d5a2c');  // светлая трава сверху
        gradient.addColorStop(1, '#1a3a1a');  // темная трава снизу
        this.ctx.fillStyle = gradient;
        this.ctx.fillRect(0, 0, 800, 600);
        
        // Рисуем сетку для текстуры
        this.ctx.strokeStyle = '#3a6a3a';
        this.ctx.lineWidth = 0.5;
        for (let i = 0; i < 800; i += 50) {
            this.ctx.beginPath();
            this.ctx.moveTo(i, 0);
            this.ctx.lineTo(i, 600);
            this.ctx.stroke();
            this.ctx.beginPath();
            this.ctx.moveTo(0, i);
            this.ctx.lineTo(800, i);
            this.ctx.stroke();
        }
    }
}
```

---

**Шаг 4 - Добавьте метод drawPlayer:**
```javascript
// Добавьте в класс GameRenderer
drawPlayer(x, y, hp) {
    const screen = this.worldToScreen(x, y);
    if (!this.isVisible(screen)) return;
    
    const img = window.assetLoader.getImage('player');
    
    if (img && img.complete) {
        // Рисуем изображение 48x48, центр в середине
        this.ctx.drawImage(img, screen.x - 24, screen.y - 24, 48, 48);
    } else {
        // Рисуем желтый круг как заглушку
        this.ctx.fillStyle = '#FFD700';
        this.ctx.beginPath();
        this.ctx.arc(screen.x, screen.y, 18, 0, Math.PI * 2);
        this.ctx.fill();
        
        // Глаза
        this.ctx.fillStyle = '#000';
        this.ctx.beginPath();
        this.ctx.arc(screen.x - 6, screen.y - 5, 3, 0, Math.PI * 2);
        this.ctx.arc(screen.x + 6, screen.y - 5, 3, 0, Math.PI * 2);
        this.ctx.fill();
    }
    
    // Полоска здоровья над головой
    this.drawHealthBar(screen.x, screen.y - 38, hp, 100, 56);
}
```

---

**Шаг 5 - Добавьте метод drawHealthBar:**
```javascript
// Добавьте в класс GameRenderer
drawHealthBar(x, y, current, max, width) {
    // Красный фон
    this.ctx.fillStyle = "#aa3333";
    this.ctx.fillRect(x, y, width, 6);
    
    // Зеленая полоска (процент от максимума)
    this.ctx.fillStyle = "#4caf50";
    this.ctx.fillRect(x, y, width * (current / max), 6);
}
```

---

**Шаг 6 - Добавьте метод drawEnemy:**
```javascript
// Добавьте в класс GameRenderer
drawEnemy(x, y, hp, maxHp, type) {
    const screen = this.worldToScreen(x, y);
    if (!this.isVisible(screen)) return;
    
    const img = window.assetLoader.getImage('enemy');
    
    if (img && img.complete) {
        this.ctx.drawImage(img, screen.x - 24, screen.y - 24, 48, 48);
    } else {
        // Цвет зависит от типа врага
        const colors = { 
            guard: "#883333",   // красный - охранник
            patrol: "#336688",  // синий - патрульный
            wander: "#668833"   // зеленый - бродяга
        };
        this.ctx.fillStyle = colors[type] || "#668833";
        this.ctx.beginPath();
        this.ctx.ellipse(screen.x, screen.y, 16, 20, 0, 0, Math.PI * 2);
        this.ctx.fill();
        
        // Глаза
        this.ctx.fillStyle = "#fff";
        this.ctx.fillRect(screen.x - 8, screen.y - 5, 4, 4);
        this.ctx.fillRect(screen.x + 4, screen.y - 5, 4, 4);
    }
    
    // Полоска здоровья
    this.drawHealthBar(screen.x - 28, screen.y - 38, hp, maxHp, 56);
    
    // Подпись типа врага
    this.ctx.fillStyle = "white";
    this.ctx.font = "8px monospace";
    this.ctx.fillText(type, screen.x - 12, screen.y - 42);
}
```

---

**Шаг 7 - Добавьте методы drawTree и drawBerry:**
```javascript
// Добавьте в класс GameRenderer
drawTree(x, y) {
    const screen = this.worldToScreen(x, y);
    if (!this.isVisible(screen, 50)) return;
    
    const img = window.assetLoader.getImage('tree');
    if (img && img.complete) {
        this.ctx.drawImage(img, screen.x - 32, screen.y - 48, 64, 64);
    } else {
        // Ствол
        this.ctx.fillStyle = "#5d3a1a";
        this.ctx.fillRect(screen.x - 8, screen.y - 30, 16, 50);
        // Крона
        this.ctx.fillStyle = "#2d5a2c";
        this.ctx.beginPath();
        this.ctx.arc(screen.x, screen.y - 25, 20, 0, Math.PI * 2);
        this.ctx.fill();
    }
}

drawBerry(x, y, count) {
    const screen = this.worldToScreen(x, y);
    if (!this.isVisible(screen, 30)) return;
    
    const img = window.assetLoader.getImage('berry');
    if (img && img.complete) {
        this.ctx.drawImage(img, screen.x - 16, screen.y - 16, 32, 32);
    } else {
        // Ягодка
        this.ctx.fillStyle = "#cc3366";
        this.ctx.beginPath();
        this.ctx.arc(screen.x, screen.y, 10, 0, Math.PI * 2);
        this.ctx.fill();
        // Листик
        this.ctx.fillStyle = "#fff";
        this.ctx.fillRect(screen.x - 3, screen.y - 12, 6, 4);
    }
    
    // Количество ягод
    this.ctx.fillStyle = "white";
    this.ctx.font = "10px monospace";
    this.ctx.shadowBlur = 2;
    this.ctx.fillText("🍓" + count, screen.x - 10, screen.y - 20);
    this.ctx.shadowBlur = 0;
}
```

---

**Шаг 8 - Добавьте UI методы:**
```javascript
// Добавьте в класс GameRenderer
drawUI() {
    this.drawUIPanel();
    this.drawUIButtons();
}

drawUIPanel() {
    // Полупрозрачный фон панели
    this.ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
    this.ctx.fillRect(0, 0, 800, 55);
    
    // Здоровье
    const heartImg = window.assetLoader.getImage('heart');
    if (heartImg && heartImg.complete) {
        this.ctx.drawImage(heartImg, 10, 8, 28, 28);
    } else {
        this.ctx.fillStyle = "#ff3366";
        this.ctx.fillRect(10, 8, 28, 28);
    }
    this.ctx.fillStyle = "white";
    this.ctx.font = "bold 18px monospace";
    this.ctx.fillText(Math.floor(window.gameState.player.hp), 50, 35);
    
    // Голод
    const meatImg = window.assetLoader.getImage('meat');
    if (meatImg && meatImg.complete) {
        this.ctx.drawImage(meatImg, 100, 8, 28, 28);
    } else {
        this.ctx.fillStyle = "#ffaa33";
        this.ctx.fillRect(100, 8, 28, 28);
    }
    this.ctx.fillText(Math.floor(window.gameState.player.hunger), 140, 35);
    
    // Древесина
    this.ctx.fillStyle = "#ffde9c";
    this.ctx.fillText("🪵", 210, 35);
    this.ctx.fillText(window.gameState.player.wood, 235, 35);
    
    // День
    this.ctx.fillStyle = "#ffaa66";
    this.ctx.fillText("Day " + window.gameState.day, 700, 35);
    
    // Полоски здоровья и голода
    this.drawHealthBars();
}

drawHealthBars() {
    const x = 10, y = 65, gap = 25;
    this.drawBar(x, y, window.gameState.player.hp, 100, "red", "#4caf50", "HP");
    this.drawBar(x, y + gap, window.gameState.player.hunger, 100, "red", "#4caf50", "Hunger");
}

drawBar(x, y, current, max, bgColor, fillColor, label) {
    const w = 200, h = 20;
    const percent = (current / max) * w;
    
    this.ctx.fillStyle = bgColor;
    this.ctx.fillRect(x, y, w, h);
    this.ctx.fillStyle = fillColor;
    this.ctx.fillRect(x, y, percent, h);
    this.ctx.strokeStyle = "black";
    this.ctx.strokeRect(x, y, w, h);
    
    this.ctx.font = "14px Arial";
    this.ctx.fillStyle = "black";
    this.ctx.fillText(`${label}: ${Math.floor(current)}`, x + 210, y + 15);
}

drawUIButtons() {
    const buttons = [
        { x: 20, y: 545, text: "GATHER" },
        { x: 120, y: 545, text: "ATTACK" },
        { x: 690, y: 545, text: "RESTART" }
    ];
    
    const buttonImg = window.assetLoader.getImage('button');
    buttons.forEach(btn => {
        if (buttonImg && buttonImg.complete) {
            this.ctx.drawImage(buttonImg, btn.x, btn.y, 90, 35);
        } else {
            this.ctx.fillStyle = "#4a3a2a";
            this.ctx.fillRect(btn.x, btn.y, 90, 35);
        }
        
        this.ctx.fillStyle = "#ffde9c";
        this.ctx.font = "bold 14px monospace";
        this.ctx.fillText(btn.text, btn.x + 15, btn.y + 23);
    });
}

drawGameOver() {
    this.ctx.fillStyle = "rgba(0,0,0,0.8)";
    this.ctx.fillRect(0, 0, 800, 600);
    this.ctx.fillStyle = "#ff6666";
    this.ctx.font = "bold 32px monospace";
    this.ctx.fillText("GAME OVER", 310, 300);
    this.ctx.font = "14px monospace";
    this.ctx.fillStyle = "#fff";
    this.ctx.fillText("Press RESTART or R", 340, 360);
}
```

---

**Структура методов renderer.js:**
```javascript
// js/graphics/renderer.js
class GameRenderer {
    constructor(ctx, camera) {
        
    }
    
    worldToScreen(worldX, worldY) {
        
    }
    
    isVisible(screen, margin = 40) {
        
    }
    
    drawGround() {
       
    }
    
    drawPlayer(x, y, hp) {
       
    }
    
    drawEnemy(x, y, hp, maxHp, type) {
        
    }
    
    drawTree(x, y) {
        
    }
    
    drawBerry(x, y, count) {
        
    }
    
    drawHealthBar(x, y, current, max, width) {
       
    }
    
    drawUI() {
       
    }
    
    drawUIPanel() {
       
    }
    
    drawHealthBars() {
        
    }
    
    drawBar(x, y, current, max, bgColor, fillColor, label) {
        
    }
    
    drawUIButtons() {
       
    }
    
    drawGameOver() {
       
    }
}
```

</details>

---

## 🎼 **Команда Sound & Effects**

<details>
<summary><strong>📁 Развернуть задание для команды Sound</strong></summary>

### **Задача 1: Создание файла sound.js (звуковой движок)**

**Шаг 1 - Создайте класс SoundManager:**
```javascript
// js/audio/sound.js
class SoundManager {
    constructor() {
        // Хранилище звуков
        this.sounds = new Map();
        // Счетчики загрузки
        this.loadedCount = 0;
        this.totalSounds = 0;
        // Колбэк завершения загрузки
        this.onComplete = null;
        // Текущая фоновая музыка
        this.currentMusic = null;
    }
}
```

---

**Шаг 2 - Добавьте метод loadAll:**
```javascript
// Добавьте в класс SoundManager
loadAll(soundsList, callback) {
    this.onComplete = callback;
    const entries = Object.entries(soundsList);
    this.totalSounds = entries.length;
    this.loadedCount = 0;
    
    for (let i = 0; i < entries.length; i++) {
        const name = entries[i][0];
        const path = entries[i][1];
        this.loadSound(name, path);
    }
}
```

---

**Шаг 3 - Добавьте метод loadSound:**
```javascript
// Добавьте в класс SoundManager
loadSound(name, path) {
    const audio = new Audio();
    const self = this;
    
    audio.addEventListener('canplaythrough', function() {
        self.loadedCount++;
        console.log(`✅ Sound loaded: ${name} (${self.loadedCount}/${self.totalSounds})`);
        if (self.loadedCount === self.totalSounds && self.onComplete) {
            console.log("🔊 All sounds ready!");
            self.onComplete();
        }
    });
    
    audio.onerror = function() {
        console.error(`❌ Failed to load sound: ${name}`);
        self.loadedCount++;
    };
    
    audio.src = path;
    audio.load();
    this.sounds.set(name, audio);
}
```

**Как это работает:**
- `canplaythrough` - событие, когда звук полностью загружен и готов к воспроизведению
- `audio.load()` - начинает загрузку

---

**Шаг 4 - Добавьте методы воспроизведения:**
```javascript
// Добавьте в класс SoundManager
play(name) {
    const sound = this.sounds.get(name);
    if (sound) {
        sound.currentTime = 0;  // перематываем в начало
        sound.play().catch(e => console.log("Audio error:", e));
    } else {
        console.warn(`⚠️ Sound not found: ${name}`);
    }
}

playMusic(name, volume = 0.3) {
    // Останавливаем текущую музыку
    if (this.currentMusic) {
        this.currentMusic.pause();
        this.currentMusic.currentTime = 0;
    }
    
    const music = this.sounds.get(name);
    if (music) {
        music.loop = true;      // зацикливаем
        music.volume = volume;   // устанавливаем громкость
        music.play().catch(e => console.log("Music error:", e));
        this.currentMusic = music;
    } else {
        console.warn(`⚠️ Music track not found: ${name}`);
    }
}

stopMusic() {
    if (this.currentMusic) {
        this.currentMusic.pause();
        this.currentMusic.currentTime = 0;
        this.currentMusic = null;
    }
}
```

---

**Структура методов sound.js:**
```javascript
// js/audio/sound.js
class SoundManager {
    constructor() {
        
    }
    
    loadAll(soundsList, callback) {
        
    }
    
    loadSound(name, path) {
        
    }
    
    play(name) {
       
    }
    
    playMusic(name, volume = 0.3) {
        
    }
    
    stopMusic() {
       
    }
}

window.soundManager = new SoundManager();

```

---

### **Задача 2: Создание файла effects.js (визуальные эффекты)**

**Шаг 1 - Создайте класс EffectsManager:**
```javascript
// js/audio/effects.js
class EffectsManager {
    constructor() {
        // Массив активных эффектов
        this.effects = [];
    }
}
```

---

**Шаг 2 - Добавьте методы добавления эффектов:**
```javascript
// Добавьте в класс EffectsManager
addPickupEffect(x, y) {
    this.effects.push({
        x: x,
        y: y,
        lifetime: 0.4,      // сколько секунд живет эффект
        maxLifetime: 0.4,   // максимальное время жизни
        type: 'pickup'      // тип эффекта (золотой)
    });
    window.soundManager.play('gather');
}

addHitEffect(x, y) {
    this.effects.push({
        x: x,
        y: y,
        lifetime: 0.3,
        maxLifetime: 0.3,
        type: 'hit'         // тип эффекта (красный)
    });
    window.soundManager.play('hit');
}
```

---

**Шаг 3 - Добавьте метод update:**
```javascript
// Добавьте в класс EffectsManager
update(delta) {
    // Идем с конца массива (чтобы не сбивать индексы при удалении)
    for (let i = this.effects.length - 1; i >= 0; i--) {
        // Уменьшаем время жизни
        this.effects[i].lifetime -= delta;
        
        // Если время вышло - удаляем эффект
        if (this.effects[i].lifetime <= 0) {
            this.effects.splice(i, 1);
        }
    }
}
```

---

**Шаг 4 - Добавьте метод draw:**
```javascript
// Добавьте в класс EffectsManager
draw(ctx, camera) {
    for (let e of this.effects) {
        // Прозрачность уменьшается со временем
        const alpha = e.lifetime / e.maxLifetime;
        // Радиус увеличивается со временем
        const radius = 20 * (1 - alpha);
        
        // Конвертируем в экранные координаты
        const screenX = e.x - camera.x;
        const screenY = e.y - camera.y;
        
        // Проверяем видимость на экране
        if (screenX + radius < 0 || screenX - radius > 800 || 
            screenY + radius < 0 || screenY - radius > 600) continue;
        
        // Выбираем цвет в зависимости от типа
        if (e.type === 'pickup') {
            ctx.fillStyle = `rgba(255, 215, 0, ${alpha})`;  // золотой
        } else {
            ctx.fillStyle = `rgba(255, 100, 100, ${alpha})`; // красный
        }
        
        // Рисуем круг
        ctx.beginPath();
        ctx.arc(screenX, screenY, radius, 0, Math.PI * 2);
        ctx.fill();
    }
}
```

---

**Структура методов effects.js:**
```javascript
// js/audio/effects.js
class EffectsManager {
    constructor() {
       
    }
    
    addPickupEffect(x, y) {
        
    }
    
    addHitEffect(x, y) {
       
    }
    
    update(delta) {
        
    }
    
    draw(ctx, camera) {
       
    }
}

window.effectsManager = new EffectsManager();

```

</details>

---

## 🎮 **Команда Game State & UI**

<details>
<summary><strong>📁 Развернуть задание для команды State & UI</strong></summary>

### **Задача 1: Создание файла state.js (состояние игры)**

**Шаг 1 - Создайте класс GameState:**
```javascript
// js/state/state.js
class GameState {
    constructor() {
        this.gameActive = true;
        this.player = {
            x: 1200, y: 900, hp: 100, hunger: 100, wood: 0,
            targetX: null, targetY: null
        };
        this.world = { trees: [], berries: [] };
        this.enemies = [];
        this.day = 1;
        this.dayTimer = 0;
        this.spawnTimer = 0;
    }
}
```

---

**Шаг 2 - Добавьте методы инициализации:**
```javascript
// Добавьте в класс GameState
init() {
    this.generateWorld();
    this.reset();
}

clampCoord(value, margin = 50) {
    return Math.max(margin, Math.min(window.gameConfig.WORLD_WIDTH - margin, value));
}
```

---

**Шаг 3 - Добавьте метод generateWorld:**
```javascript
// Добавьте в класс GameState
generateWorld() {
    this.world.trees = [];
    this.world.berries = [];
    
    // Генерация деревьев кластерами
    for (let c = 0; c < 12; c++) {
        const centerX = 200 + Math.random() * (window.gameConfig.WORLD_WIDTH - 400);
        const centerY = 150 + Math.random() * (window.gameConfig.WORLD_HEIGHT - 300);
        const clusterSize = 4 + Math.floor(Math.random() * 6);
        
        for (let i = 0; i < clusterSize; i++) {
            const angle = Math.random() * Math.PI * 2;
            const radius = 40 + Math.random() * 70;
            this.world.trees.push({
                x: this.clampCoord(centerX + Math.cos(angle) * radius),
                y: this.clampCoord(centerY + Math.sin(angle) * radius),
                wood: 12 + Math.floor(Math.random() * 10)
            });
        }
    }
    
    // Генерация ягод
    for (let c = 0; c < 8; c++) {
        const centerX = 150 + Math.random() * (window.gameConfig.WORLD_WIDTH - 300);
        const centerY = 100 + Math.random() * (window.gameConfig.WORLD_HEIGHT - 200);
        const clusterSize = 3 + Math.floor(Math.random() * 4);
        
        for (let i = 0; i < clusterSize; i++) {
            const angle = Math.random() * Math.PI * 2;
            const radius = 30 + Math.random() * 50;
            this.world.berries.push({
                x: this.clampCoord(centerX + Math.cos(angle) * radius, 40),
                y: this.clampCoord(centerY + Math.sin(angle) * radius, 40),
                count: 6 + Math.floor(Math.random() * 8)
            });
        }
    }
    
    console.log(`🌍 World generated: ${this.world.trees.length} trees, ${this.world.berries.length} berries`);
}
```

---

**Шаг 4 - Добавьте метод reset:**
```javascript
// Добавьте в класс GameState
reset() {
    this.gameActive = true;
    this.player = {
        x: window.gameConfig.WORLD_WIDTH / 2,
        y: window.gameConfig.WORLD_HEIGHT / 2,
        hp: 100,
        hunger: 100,
        wood: 0,
        targetX: null,
        targetY: null
    };
    this.day = 1;
    this.dayTimer = 0;
    this.spawnTimer = 0;
    this.generateWorld();
    this.enemies = [];
    
    for (let i = 0; i < 6; i++) {
        this.spawnEnemy();
    }
}
```

---

**Шаг 5 - Добавьте методы управления игроком:**
```javascript
// Добавьте в класс GameState
setPlayerTarget(screenX, screenY, cameraX, cameraY) {
    if (!this.gameActive) return;
    this.player.targetX = this.clampCoord(screenX + cameraX, 20);
    this.player.targetY = this.clampCoord(screenY + cameraY, 20);
}

movePlayer(delta, speed) {
    if (!this.gameActive || this.player.targetX === null) return;
    
    let dx = this.player.targetX - this.player.x;
    let dy = this.player.targetY - this.player.y;
    let dist = Math.hypot(dx, dy);
    
    if (dist < 5) {
        this.player.targetX = null;
        return;
    }
    
    let move = speed * delta;
    this.player.x += (dx / dist) * move;
    this.player.y += (dy / dist) * move;
    this.player.x = this.clampCoord(this.player.x, 20);
    this.player.y = this.clampCoord(this.player.y, 20);
}
```

---

**Шаг 6 - Добавьте методы спавна врагов:**
```javascript
// Добавьте в класс GameState
spawnEnemy() {
    const types = ['patrol', 'guard', 'wander'];
    const type = types[Math.floor(Math.random() * types.length)];
    
    let x, y;
    do {
        x = 100 + Math.random() * (window.gameConfig.WORLD_WIDTH - 200);
        y = 100 + Math.random() * (window.gameConfig.WORLD_HEIGHT - 200);
    } while (Math.hypot(x - this.player.x, y - this.player.y) < 300);
    
    const enemy = {
        id: Date.now() + Math.random(),
        x: x,
        y: y,
        hp: window.gameBalance.ENEMY_BASE_HP + Math.floor(Math.random() * 20),
        maxHp: window.gameBalance.ENEMY_BASE_HP + Math.floor(Math.random() * 20),
        type: type,
        behavior: this.createBehavior(type, x, y)
    };
    
    this.enemies.push(enemy);
    return enemy;
}

createBehavior(type, x, y) {
    switch(type) {
        case 'patrol':
            return {
                patrolPoints: [
                    { x: x - 100 + Math.random() * 200, y: y - 100 + Math.random() * 200 },
                    { x: x - 100 + Math.random() * 200, y: y - 100 + Math.random() * 200 },
                    { x: x - 100 + Math.random() * 200, y: y - 100 + Math.random() * 200 }
                ],
                currentPatrolIndex: 0
            };
        case 'guard':
            return { guardPoint: { x: x, y: y, radius: 80 } };
        case 'wander':
            return { wanderAngle: Math.random() * Math.PI * 2, wanderTimer: 0 };
        default:
            return {};
    }
}
```

---

**Шаг 7 - Добавьте методы ресурсов и здоровья:**
```javascript
// Добавьте в класс GameState
addWood(amount) {
    this.player.wood += amount;
}

addHunger(amount) {
    this.player.hunger = Math.min(100, this.player.hunger + amount);
}

damagePlayer(amount) {
    this.player.hp -= amount;
    if (this.player.hp <= 0) {
        this.gameActive = false;
    }
}

healPlayer(amount) {
    this.player.hp = Math.min(100, this.player.hp + amount);
}

nextDay() {
    this.day++;
    this.healPlayer(5);
    this.addHunger(8);
    console.log(`🌞 Day ${this.day}`);
}
```

---

**Шаг 8 - Добавьте методы сбора ресурсов:**
```javascript
// Добавьте в класс GameState
getTreesInRange(x, y, radius) {
    return this.world.trees.filter(tree => 
        Math.hypot(tree.x - x, tree.y - y) < radius && tree.wood > 0
    );
}

getBerriesInRange(x, y, radius) {
    return this.world.berries.filter(berry => 
        Math.hypot(berry.x - x, berry.y - y) < radius && berry.count > 0
    );
}

removeTree(tree) {
    const index = this.world.trees.indexOf(tree);
    if (index > -1) this.world.trees.splice(index, 1);
}

removeBerry(berry) {
    const index = this.world.berries.indexOf(berry);
    if (index > -1) this.world.berries.splice(index, 1);
}
```

---

**Структура методов state.js:**
```javascript
// js/state/state.js
class GameState {
    constructor() {
        
    }
    
    init() {
       
    }
    
    clampCoord(value, margin = 50) {
        
    }
    
    generateWorld() {
        
    }
    
    reset() {
       
    }
    
    setPlayerTarget(screenX, screenY, cameraX, cameraY) {
        
    }
    
    movePlayer(delta, speed) {
       
    }
    
    spawnEnemy() {
        
    }
    
    createBehavior(type, x, y) {
        
    }
    
    addWood(amount) {
       
    }
    
    addHunger(amount) {
       
    }
    
    damagePlayer(amount) {
       
    }
    
    healPlayer(amount) {
       
    }
    
    nextDay() {
       
    }
    
    getTreesInRange(x, y, radius) {
       
    }
    
    getBerriesInRange(x, y, radius) {
       
    }
    
    removeTree(tree) {
       
    }
    
    removeBerry(berry) {
       
    }
}

window.gameState = new GameState();

```

---

### **Задача 2: Создание файла input.js (обработка ввода)**

**Шаг 1 - Создайте класс InputHandler:**
```javascript
// js/ui/input.js
class InputHandler {
    constructor(canvas, camera, coreGame) {
        this.canvas = canvas;
        this.camera = camera;
        this.coreGame = coreGame;
        this.setupEvents();
        console.log("🖱️ InputHandler initialized");
    }
}
```

---

**Шаг 2 - Добавьте метод setupEvents:**
```javascript
// Добавьте в класс InputHandler
setupEvents() {
    // Клик мыши
    this.canvas.addEventListener('click', (e) => this.handleClick(e));
    
    // Правый клик (контекстное меню)
    this.canvas.addEventListener('contextmenu', (e) => {
        e.preventDefault();
        this.coreGame.attack();
        return false;
    });
    
    // Клавиши клавиатуры
    window.addEventListener('keydown', (e) => this.handleKeydown(e));
}
```

---

**Шаг 3 - Добавьте метод handleClick:**
```javascript
// Добавьте в класс InputHandler
handleClick(e) {
    const rect = this.canvas.getBoundingClientRect();
    const scaleX = this.canvas.width / rect.width;
    const scaleY = this.canvas.height / rect.height;
    const x = (e.clientX - rect.left) * scaleX;
    const y = (e.clientY - rect.top) * scaleY;
    
    // Проверка нажатия на кнопки UI
    if (x > 20 && x < 110 && y > 545 && y < 580) {
        this.coreGame.gather();
    } else if (x > 120 && x < 210 && y > 545 && y < 580) {
        this.coreGame.attack();
    } else if (x > 690 && x < 780 && y > 545 && y < 580) {
        this.coreGame.restart();
    } else {
        // Движение игрока
        window.gameState.setPlayerTarget(x, y, this.camera.x, this.camera.y);
    }
}
```

**Как это работает:**
- `getBoundingClientRect()` - получает позицию canvas на странице
- `scaleX/scaleY` - учитывает возможное масштабирование
- Проверяет попадание в область кнопок (координаты кнопок)

---

**Шаг 4 - Добавьте метод handleKeydown:**
```javascript
// Добавьте в класс InputHandler
handleKeydown(e) {
    if (e.key === 'e' || e.key === 'E') {
        e.preventDefault();
        this.coreGame.gather();
    }
    if (e.key === 'r' || e.key === 'R') {
        e.preventDefault();
        this.coreGame.restart();
    }
}
```

---

**Структура методов input.js:**
```javascript
// js/ui/input.js
class InputHandler {
    constructor(canvas, camera, coreGame) {
        
    }
    
    setupEvents() {
        
    }
    
    handleClick(e) {
       
    }
    
    handleKeydown(e) {
       
    }
}
```

</details>

---

## 🤖 **Команда AI & Logic**

<details>
<summary><strong>📁 Развернуть задание для команды AI & Logic</strong></summary>

### **Задача 1: Создание файла balance.js (баланс игры)**

```javascript
// js/config/balance.js
class GameBalance {
    constructor() {
        // Игрок
        this.PLAYER_SPEED = 180;
        this.PLAYER_DAMAGE = 14;
        this.PLAYER_MAX_HP = 100;
        this.PLAYER_MAX_HUNGER = 100;
        
        // Враги
        this.ENEMY_SPEED = 70;
        this.ENEMY_DAMAGE = 8;
        this.ENEMY_BASE_HP = 45;
        
        // Ресурсы
        this.GATHER_RADIUS = 55;
        this.ATTACK_RADIUS = 60;
        this.GATHER_WOOD_AMOUNT = 6;
        this.GATHER_BERRY_AMOUNT = 4;
        this.BERRY_HUNGER_RESTORE = 6;
        
        // Мир
        this.HUNGER_DRAIN_RATE = 0.18;
        this.DAY_DURATION = 30;
        this.ENEMY_SPAWN_DELAY = 12;
        this.MAX_ENEMIES = 12;
    }
}

window.gameBalance = new GameBalance();
console.log("⚖️ Balance loaded");
```

---

### **Задача 2: Создание файла ai.js (AI врагов)**

**Шаг 1 - Создайте класс GameAI:**
```javascript
// js/core/ai.js
class GameAI {
    constructor(gameState, gameBalance, gameConfig) {
        this.gameState = gameState;
        this.gameBalance = gameBalance;
        this.gameConfig = gameConfig;
    }
}
```

---

**Шаг 2 - Добавьте метод updateEnemies:**
```javascript
// Добавьте в класс GameAI
updateEnemies(delta, playerX, playerY) {
    for (let i = 0; i < this.gameState.enemies.length; i++) {
        const enemy = this.gameState.enemies[i];
        if (enemy.hp <= 0) continue;
        
        const dx = playerX - enemy.x;
        const dy = playerY - enemy.y;
        const distToPlayer = Math.hypot(dx, dy);
        
        let moveX = 0, moveY = 0;
        
        if (distToPlayer < 200) {
            // Агрессия - преследование игрока
            if (distToPlayer > 0.01) {
                moveX = (dx / distToPlayer) * this.gameBalance.ENEMY_SPEED;
                moveY = (dy / distToPlayer) * this.gameBalance.ENEMY_SPEED;
            }
        } else {
            // Поведение в зависимости от типа
            const move = this.getBehaviorMove(enemy, delta, playerX, playerY, distToPlayer);
            moveX = move.x;
            moveY = move.y;
        }
        
        // Применяем движение
        enemy.x += moveX * delta;
        enemy.y += moveY * delta;
        
        // Ограничиваем границами мира
        enemy.x = Math.max(20, Math.min(this.gameConfig.WORLD_WIDTH - 20, enemy.x));
        enemy.y = Math.max(20, Math.min(this.gameConfig.WORLD_HEIGHT - 20, enemy.y));
    }
}
```

---

**Шаг 3 - Добавьте методы поведения:**
```javascript
// Добавьте в класс GameAI
getBehaviorMove(enemy, delta, playerX, playerY, distToPlayer) {
    switch(enemy.type) {
        case 'patrol':
            return this.patrolBehavior(enemy, delta);
        case 'guard':
            return this.guardBehavior(enemy, playerX, playerY, distToPlayer);
        case 'wander':
            return this.wanderBehavior(enemy, delta);
        default:
            return { x: 0, y: 0 };
    }
}

patrolBehavior(enemy, delta) {
    const patrol = enemy.behavior.patrolPoints;
    if (!patrol) return { x: 0, y: 0 };
    
    const target = patrol[enemy.behavior.currentPatrolIndex];
    const distToTarget = Math.hypot(target.x - enemy.x, target.y - enemy.y);
    
    if (distToTarget < 20) {
        // Переходим к следующей точке патрулирования
        enemy.behavior.currentPatrolIndex = (enemy.behavior.currentPatrolIndex + 1) % patrol.length;
        return { x: 0, y: 0 };
    }
    
    const dirX = target.x - enemy.x;
    const dirY = target.y - enemy.y;
    const dist = Math.hypot(dirX, dirY);
    
    if (dist > 0.01) {
        return {
            x: (dirX / dist) * this.gameBalance.ENEMY_SPEED * 0.7,
            y: (dirY / dist) * this.gameBalance.ENEMY_SPEED * 0.7
        };
    }
    return { x: 0, y: 0 };
}

guardBehavior(enemy, playerX, playerY, distToPlayer) {
    const guardPoint = enemy.behavior.guardPoint;
    if (!guardPoint) return { x: 0, y: 0 };
    
    const distToGuard = Math.hypot(guardPoint.x - enemy.x, guardPoint.y - enemy.y);
    
    // Если отошел далеко от точки охраны - возвращаемся
    if (distToGuard > guardPoint.radius) {
        const dirX = guardPoint.x - enemy.x;
        const dirY = guardPoint.y - enemy.y;
        const dist = Math.hypot(dirX, dirY);
        if (dist > 0.01) {
            return {
                x: (dirX / dist) * this.gameBalance.ENEMY_SPEED * 0.8,
                y: (dirY / dist) * this.gameBalance.ENEMY_SPEED * 0.8
            };
        }
    } 
    // Если игрок рядом - немного преследуем
    else if (distToPlayer < 250 && distToPlayer > 50) {
        const dirX = playerX - enemy.x;
        const dirY = playerY - enemy.y;
        const dist = Math.hypot(dirX, dirY);
        if (dist > 0.01) {
            return {
                x: (dirX / dist) * this.gameBalance.ENEMY_SPEED * 0.5,
                y: (dirY / dist) * this.gameBalance.ENEMY_SPEED * 0.5
            };
        }
    }
    return { x: 0, y: 0 };
}

wanderBehavior(enemy, delta) {
    enemy.behavior.wanderTimer += delta;
    // Меняем направление каждые 3 секунды
    if (enemy.behavior.wanderTimer > 3) {
        enemy.behavior.wanderTimer = 0;
        enemy.behavior.wanderAngle += (Math.random() - 0.5) * Math.PI;
    }
    return {
        x: Math.cos(enemy.behavior.wanderAngle) * this.gameBalance.ENEMY_SPEED * 0.4,
        y: Math.sin(enemy.behavior.wanderAngle) * this.gameBalance.ENEMY_SPEED * 0.4
    };
}
```

---

**Шаг 4 - Добавьте методы атаки:**
```javascript
// Добавьте в класс GameAI
findNearestEnemy(playerX, playerY, range) {
    let nearest = null;
    let minDist = range;
    
    for (let i = 0; i < this.gameState.enemies.length; i++) {
        const e = this.gameState.enemies[i];
        if (e.hp <= 0) continue;
        const dist = Math.hypot(playerX - e.x, playerY - e.y);
        if (dist < minDist) {
            minDist = dist;
            nearest = e;
        }
    }
    return nearest;
}

damageEnemy(enemy, damage) {
    if (!enemy) return false;
    enemy.hp -= damage;
    console.log(`💥 Enemy damaged: ${enemy.hp}/${enemy.maxHp} HP`);
    
    if (enemy.hp <= 0) {
        const index = this.gameState.enemies.indexOf(enemy);
        if (index > -1) this.gameState.enemies.splice(index, 1);
        console.log(`☠️ Enemy defeated! Remaining: ${this.gameState.enemies.length}`);
        return true;
    }
    return false;
}

checkAttack(playerX, playerY) {
    for (let i = 0; i < this.gameState.enemies.length; i++) {
        const enemy = this.gameState.enemies[i];
        if (enemy.hp <= 0) continue;
        if (Math.hypot(enemy.x - playerX, enemy.y - playerY) < 35) {
            return enemy;
        }
    }
    return null;
}

clearEnemies() {
    this.gameState.enemies = [];
}
```

---

**Структура методов ai.js:**
```javascript
// js/core/ai.js
class GameAI {
    constructor(gameState, gameBalance, gameConfig) {
        
    }
    
    updateEnemies(delta, playerX, playerY) {
        
    }
    
    getBehaviorMove(enemy, delta, playerX, playerY, distToPlayer) {
        
    }
    
    patrolBehavior(enemy, delta) {
       
    }
    
    guardBehavior(enemy, playerX, playerY, distToPlayer) {
       
    }
    
    wanderBehavior(enemy, delta) {
        
    }
    
    findNearestEnemy(playerX, playerY, range) {
       
    }
    
    damageEnemy(enemy, damage) {
       
    }
    
    checkAttack(playerX, playerY) {
        
    }
    
    clearEnemies() {
        
    }
}
```

</details>

---

## 🔰 **Команда Core Mechanics**

<details>
<summary><strong>📁 Развернуть задание для команды Core</strong></summary>

### **Задача 1: Создание файла core.js (игровой цикл)**

**Шаг 1 - Создайте класс CoreGame:**
```javascript
// js/core/core.js
class CoreGame {
    constructor(gameState, gameBalance, gameAI, effectsManager, soundManager, camera) {
        this.gameState = gameState;
        this.gameBalance = gameBalance;
        this.gameAI = gameAI;
        this.effectsManager = effectsManager;
        this.soundManager = soundManager;
        this.camera = camera;
        this.lastTimestamp = 0;
    }
}
```

---

**Шаг 2 - Добавьте метод start:**
```javascript
// Добавьте в класс CoreGame
start() {
    this.lastTimestamp = 0;
    console.log("🎮 Game loop started");
    
    // Запускаем фоновую музыку через 1 секунду
    setTimeout(() => {
        this.soundManager.playMusic('ambient', 0.3);
    }, 1000);
}
```

---

**Шаг 3 - Добавьте метод update (основная логика):**
```javascript
// Добавьте в класс CoreGame
update(delta) {
    if (!this.gameState.gameActive) return;
    
    // 1. Движение игрока
    this.gameState.movePlayer(delta, this.gameBalance.PLAYER_SPEED);
    
    // 2. Голод (потеря здоровья если голод 0)
    this.gameState.player.hunger -= delta * this.gameBalance.HUNGER_DRAIN_RATE;
    if (this.gameState.player.hunger <= 0) {
        this.gameState.damagePlayer(delta * 5);
        this.gameState.player.hunger = 0;
    }
    
    // 3. Дневной цикл
    this.gameState.dayTimer += delta;
    if (this.gameState.dayTimer >= this.gameBalance.DAY_DURATION) {
        this.gameState.dayTimer = 0;
        this.gameState.nextDay();
    }
    
    // 4. Спавн врагов
    this.gameState.spawnTimer += delta;
    if (this.gameState.spawnTimer >= this.gameBalance.ENEMY_SPAWN_DELAY && 
        this.gameState.enemies.length < this.gameBalance.MAX_ENEMIES) {
        this.gameState.spawnTimer = 0;
        this.gameState.spawnEnemy();
    }
    
    // 5. Обновление AI врагов
    this.gameAI.updateEnemies(delta, this.gameState.player.x, this.gameState.player.y);
    
    // 6. Атака врагов на игрока
    const attacker = this.gameAI.checkAttack(this.gameState.player.x, this.gameState.player.y);
    if (attacker) {
        this.gameState.damagePlayer(delta * this.gameBalance.ENEMY_DAMAGE);
    }
    
    // 7. Обновление камеры
    if (this.camera) {
        this.camera.update(this.gameState.player.x, this.gameState.player.y, delta);
    }
    
    // 8. Обновление визуальных эффектов
    if (this.effectsManager) {
        this.effectsManager.update(delta);
    }
    
    // 9. Проверка смерти
    if (this.gameState.player.hp <= 0) {
        this.gameState.gameActive = false;
        this.soundManager.play('gameover');
        this.soundManager.stopMusic();
    }
}
```

---

**Шаг 4 - Добавьте метод gather (сбор ресурсов):**
```javascript
// Добавьте в класс CoreGame
gather() {
    if (!this.gameState.gameActive) return false;
    
    // Поиск деревьев рядом
    const trees = this.gameState.getTreesInRange(
        this.gameState.player.x, 
        this.gameState.player.y, 
        this.gameBalance.GATHER_RADIUS
    );
    
    if (trees.length > 0) {
        const gain = Math.min(trees[0].wood, this.gameBalance.GATHER_WOOD_AMOUNT);
        trees[0].wood -= gain;
        this.gameState.addWood(gain);
        
        // Визуальный эффект
        if (this.effectsManager) {
            this.effectsManager.addPickupEffect(trees[0].x, trees[0].y);
        }
        
        // Удаляем дерево если ресурс закончился
        if (trees[0].wood <= 0) {
            this.gameState.removeTree(trees[0]);
        }
        
        this.soundManager.play('gather');
        return true;
    }
    
    // Поиск ягод рядом
    const berries = this.gameState.getBerriesInRange(
        this.gameState.player.x, 
        this.gameState.player.y, 
        this.gameBalance.GATHER_RADIUS
    );
    
    if (berries.length > 0) {
        const gain = Math.min(berries[0].count, this.gameBalance.GATHER_BERRY_AMOUNT);
        berries[0].count -= gain;
        this.gameState.addHunger(gain * this.gameBalance.BERRY_HUNGER_RESTORE);
        
        // Визуальный эффект
        if (this.effectsManager) {
            this.effectsManager.addPickupEffect(berries[0].x, berries[0].y);
        }
        
        // Удаляем куст если ягоды кончились
        if (berries[0].count <= 0) {
            this.gameState.removeBerry(berries[0]);
        }
        
        this.soundManager.play('gather');
        return true;
    }
    
    return false;
}
```

---

**Шаг 5 - Добавьте метод attack:**
```javascript
// Добавьте в класс CoreGame
attack() {
    if (!this.gameState.gameActive) return false;
    
    // Поиск ближайшего врага
    const nearest = this.gameAI.findNearestEnemy(
        this.gameState.player.x, 
        this.gameState.player.y, 
        this.gameBalance.ATTACK_RADIUS
    );
    
    if (nearest) {
        // Наносим урон
        const defeated = this.gameAI.damageEnemy(nearest, this.gameBalance.PLAYER_DAMAGE);
        
        // Визуальный эффект удара
        if (this.effectsManager) {
            this.effectsManager.addHitEffect(nearest.x, nearest.y);
        }
        
        this.soundManager.play('hit');
        
        if (defeated) {
            console.log("💀 Enemy defeated!");
        }
        return true;
    }
    
    return false;
}
```

---

**Шаг 6 - Добавьте метод restart:**
```javascript
// Добавьте в класс CoreGame
restart() {
    // Сбрасываем состояние игры
    this.gameState.reset();
    this.gameAI.clearEnemies();
    
    // Сбрасываем камеру
    if (this.camera) {
        this.camera.reset(this.gameState.player.x, this.gameState.player.y);
    }
    
    // Очищаем эффекты
    if (this.effectsManager) {
        this.effectsManager.effects = [];
    }
    
    // Запускаем музыку заново
    this.soundManager.playMusic('ambient', 0.3);
    
    console.log("🔄 Game restarted!");
}
```

---

**Шаг 7 - Добавьте метод render:**
```javascript
// Добавьте в класс CoreGame
render(renderer) {
    if (!renderer) return;
    
    // Рисуем фон
    renderer.drawGround();
    
    // Рисуем деревья
    for (let i = 0; i < this.gameState.world.trees.length; i++) {
        renderer.drawTree(this.gameState.world.trees[i].x, this.gameState.world.trees[i].y);
    }
    
    // Рисуем ягоды
    for (let i = 0; i < this.gameState.world.berries.length; i++) {
        renderer.drawBerry(this.gameState.world.berries[i].x, this.gameState.world.berries[i].y, this.gameState.world.berries[i].count);
    }
    
    // Рисуем врагов
    for (let i = 0; i < this.gameState.enemies.length; i++) {
        const e = this.gameState.enemies[i];
        renderer.drawEnemy(e.x, e.y, e.hp, e.maxHp, e.type);
    }
    
    // Рисуем игрока
    renderer.drawPlayer(this.gameState.player.x, this.gameState.player.y, this.gameState.player.hp);
    
    // Рисуем визуальные эффекты
    if (this.effectsManager && renderer.camera) {
        this.effectsManager.draw(renderer.ctx, renderer.camera);
    }
    
    // Рисуем UI
    renderer.drawUI();
    
    // Рисуем экран Game Over если нужно
    if (!this.gameState.gameActive) {
        renderer.drawGameOver();
    }
}
```

---

**Структура методов core.js:**
```javascript
// js/core/core.js
class CoreGame {
    constructor(gameState, gameBalance, gameAI, effectsManager, soundManager, camera) {
       
    }
    
    start() {
       
    }
    
    update(delta) {
       
    }
    
    gather() {
       
    }
    
    attack() {
       
    }
    
    restart() {
       
    }
    
    render(renderer) {
       
    }
}
```

---

### **Задача 2: Создание файла main.js (точка входа)**

```javascript
// js/main.js
window.addEventListener('DOMContentLoaded', () => {
    console.log("🎮 Starting Don't Starve Clone...");
    
    // 1. Создаем камеру
    const camera = new GameCamera();
    
    // 2. Инициализируем состояние игры
    window.gameState.init();
    camera.reset(window.gameState.player.x, window.gameState.player.y);
    
    // 3. Создаем AI
    const gameAI = new GameAI(window.gameState, window.gameBalance, window.gameConfig);
    
    // 4. Загружаем звуки
    window.soundManager.loadAll(window.gameConfig.sounds, () => {
        console.log("✅ All sounds loaded!");
    });
    
    // 5. Загружаем изображения
    window.assetLoader.loadAll(window.gameConfig.images, () => {
        console.log("✅ All images loaded!");
    });
    
    // 6. Создаем рендерер
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const renderer = new GameRenderer(ctx, camera);
    
    // 7. Создаем основной игровой цикл
    const coreGame = new CoreGame(
        window.gameState, 
        window.gameBalance, 
        gameAI, 
        window.effectsManager, 
        window.soundManager, 
        camera
    );
    
    // 8. Создаем обработчик ввода
    const inputHandler = new InputHandler(canvas, camera, coreGame);
    
    // 9. Запускаем игру
    coreGame.start();
    
    // 10. Анимационный цикл
    let lastTimestamp = 0;
    
    function animate(timestamp) {
        if (lastTimestamp === 0) {
            lastTimestamp = timestamp;
            requestAnimationFrame(animate);
            return;
        }
        
        // Вычисляем время между кадрами (максимум 33 мс)
        let delta = Math.min(0.033, (timestamp - lastTimestamp) / 1000);
        
        if (delta > 0.01) {
            coreGame.update(delta);
        }
        
        lastTimestamp = timestamp;
        
        // Отрисовка
        coreGame.render(renderer);
        
        requestAnimationFrame(animate);
    }
    
    requestAnimationFrame(animate);
    
    console.log("✅ Game initialized successfully!");
});
```

</details>

---

## 💼 **Команда Integration & QA**

<details>
<summary><strong>📁 Развернуть задание для команды QA</strong></summary>

### **Задача 1: Создание файла index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="icon" href="favicon.ico">
    <title>Don't Starve Clone</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }
        
        body {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Courier New', monospace;
        }
        
        .game-container {
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        canvas {
            border: 3px solid #4a4a6a;
            border-radius: 8px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            cursor: crosshair;
            background: #1a3a1a;
        }
        
        canvas:hover {
            border-color: #6a6a8a;
        }
        
        /* Скрытые элементы для предзагрузки */
        .hidden-assets {
            display: none;
        }
    </style>
</head>
<body>
    <div class="game-container">
        <canvas id="gameCanvas" width="800" height="600"></canvas>
    </div>
    
    <!-- Скрытые элементы для предзагрузки ассетов -->
    <div class="hidden-assets">
        <img id="testImage" src="assets/images/placeholder.png" alt="placeholder">
        <audio id="testSound" src="assets/audio/sounds/click.mp3" preload="auto"></audio>
    </div>

    <!-- Конфигурация -->
    <script src="js/config/config.js"></script>
    <script src="js/config/balance.js"></script>
    
    <!-- Состояние -->
    <script src="js/state/state.js"></script>
    
    <!-- Графика -->
    <script src="js/graphics/assets.js"></script>
    <script src="js/graphics/camera.js"></script>
    <script src="js/graphics/renderer.js"></script>
    
    <!-- Аудио -->
    <script src="js/audio/sound.js"></script>
    <script src="js/audio/effects.js"></script>
    
    <!-- UI -->
    <script src="js/ui/input.js"></script>
    
    <!-- Ядро -->
    <script src="js/core/ai.js"></script>
    <script src="js/core/core.js"></script>
    
    <!-- Главный файл -->
    <script src="js/main.js"></script>
    
    <!-- Тесты -->
    <script src="js/tests/qa.js"></script>
</body>
</html>
```

---

### **Задача 2: Создание файла qa.js (тестирование)**

```javascript
// js/tests/qa.js
class QATests {
    constructor() {
        this.modules = [
            { name: "GameConfig", check: () => window.gameConfig !== undefined },
            { name: "GameBalance", check: () => window.gameBalance !== undefined },
            { name: "GameState", check: () => window.gameState !== undefined },
            { name: "AssetLoader", check: () => window.assetLoader !== undefined },
            { name: "GameCamera", check: () => typeof GameCamera !== 'undefined' },
            { name: "GameRenderer", check: () => typeof GameRenderer !== 'undefined' },
            { name: "SoundManager", check: () => window.soundManager !== undefined },
            { name: "EffectsManager", check: () => window.effectsManager !== undefined },
            { name: "InputHandler", check: () => typeof InputHandler !== 'undefined' },
            { name: "GameAI", check: () => typeof GameAI !== 'undefined' },
            { name: "CoreGame", check: () => typeof CoreGame !== 'undefined' }
        ];
        
        this.tests = [
            { name: "Canvas exists", fn: () => document.getElementById('gameCanvas') !== null },
            { name: "Canvas context", fn: () => document.getElementById('gameCanvas')?.getContext('2d') !== null },
            { name: "GameState initialized", fn: () => window.gameState?.player !== undefined },
            { name: "World has trees", fn: () => window.gameState?.world.trees.length > 0 },
            { name: "World has berries", fn: () => window.gameState?.world.berries.length > 0 }
        ];
    }
    
    run() {
        console.log("=" .repeat(50));
        console.log("🔍 Running Integration & QA Tests");
        console.log("=" .repeat(50));
        
        let modulePassed = 0;
        let moduleFailed = 0;
        
        console.log("\n📦 MODULE CHECKS:");
        this.modules.forEach(module => {
            if (module.check()) {
                console.log(`  ✅ ${module.name} - OK`);
                modulePassed++;
            } else {
                console.error(`  ❌ ${module.name} - MISSING`);
                moduleFailed++;
            }
        });
        
        console.log("\n🎮 FUNCTIONAL TESTS:");
        let testPassed = 0;
        let testFailed = 0;
        
        this.tests.forEach(test => {
            if (test.fn()) {
                console.log(`  ✅ ${test.name} - OK`);
                testPassed++;
            } else {
                console.error(`  ❌ ${test.name} - FAILED`);
                testFailed++;
            }
        });
        
        console.log("\n" + "=" .repeat(50));
        console.log("📊 RESULTS:");
        console.log(`  Modules: ${modulePassed} passed, ${moduleFailed} failed`);
        console.log(`  Tests: ${testPassed} passed, ${testFailed} failed`);
        console.log("=" .repeat(50));
        
        if (moduleFailed === 0 && testFailed === 0) {
            console.log("🎉 ALL SYSTEMS OPERATIONAL! Game is ready!");
        } else {
            console.warn("⚠️ Some tests failed. Please check the errors above.");
        }
        
        return { modulePassed, moduleFailed, testPassed, testFailed };
    }
}

// Автоматический запуск тестов после загрузки страницы
window.addEventListener('DOMContentLoaded', () => {
    setTimeout(() => {
        const qa = new QATests();
        window.qaResults = qa.run();
    }, 500);
});

console.log("🔬 QA Tests ready");
```

</details>


</details>

![divider](https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif)


> [!NOTE]
> Обновлено 21.04.2026

![Версия](https://img.shields.io/badge/версия-0.0.9-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![assets](https://img.shields.io/badge/assets-PNG-orange)
![audio](https://img.shields.io/badge/audio-MP3-blue)
![refactoring](https://img.shields.io/badge/refactoring-structure-purple)


---

<details> <summary><strong>📁 Часть 9: Добавление функционала</strong></summary>

## 🎯 **Цель этапа**

### Добавить новые файлы в ту структуру что есть. В файлах будет расширенный функционал и нужные методы, классы и элементы для работоспособности игры.

---

## 📁 **Общие ссылки на скрипты в html для каждой команды**
```html
<!-- Добавить перед main.js каждый свою ссылку -->

<script src="js/systems/CraftingSystem.js"></script>
<script src="js/systems/AchievementSystem.js"></script>
<script src="js/systems/ExperienceSystem.js"></script>
<script src="js/systems/SaveSystem.js"></script>
<script src="js/systems/VisualEffects.js"></script>
<script src="js/systems/DayNightSystem.js"></script>
<script src="js/main.js"></script>
<script src="js/ui/minimap.js"></script>

```


---

## 🎨 **Команда Assets & Graphics**

<details>
<summary><strong>📁 Развернуть задание для команды Graphics</strong></summary>

### **Задача 1:**
> Создать новый скрипт `graphics/visual.js` и класс в нем
```javascript

class VisualEffects {
    constructor() {
        this.particles = [];
    }
    // other methods
}
```
> Добавить методы для эффектов после конструктора в тот же класс
```javascript

    addPickup(x, y) {
        this.particles.push({ x, y, life: 0.5, type: 'pickup' });
    }
    
    addHit(x, y) {
        this.particles.push({ x, y, life: 0.3, type: 'hit' });
    }
```
> добавить метод обновления и отрисовки эффектов
```javascript
     update(delta) {
        for (let i = this.particles.length-1; i >= 0; i--) {
            this.particles[i].life -= delta;
            if (this.particles[i].life <= 0) this.particles.splice(i,1);
        }
    }
    
    draw(ctx, camera) {
        for (let p of this.particles) {
            const alpha = p.life / (p.type === 'pickup' ? 0.5 : 0.3);
            const screenX = p.x - camera.x;
            const screenY = p.y - camera.y;
            
            ctx.fillStyle = p.type === 'pickup' ? `rgba(255,215,0,${alpha})` : `rgba(255,0,0,${alpha})`;
            ctx.beginPath();
            ctx.arc(screenX, screenY, 15 * (1-alpha), 0, Math.PI*2);
            ctx.fill();
            
            if (p.type === 'pickup') {
                ctx.fillStyle = `rgba(255,215,0,${alpha})`;
                ctx.font = `${16 + 10*(1-alpha)}px monospace`;
                ctx.fillText("+", screenX-5, screenY-10);
            }
        }
    }
```
---

### **Задача 2: **
> Создать новый скрипт `state/day-night.js` и класс в нем
```javascript
class DayNightSystem {
    constructor() {
        this.nightAlpha = 0;
        this.stars = [];
    }
}
```

> Добавить метода инициализации звезд 
```javascript
    initStars() {
        this.stars = [];
        for (let i = 0; i < 50; i++) {
            this.stars.push({ x: Math.random() * 800, y: Math.random() * 600 });
        }
    }
```

> Добавить методы обновления и отрисовки
```javascript
update(dayTimer, dayDuration) {
        const isNight = dayTimer > dayDuration * 0.6;
        if (isNight) {
            const progress = (dayTimer - dayDuration * 0.6) / (dayDuration * 0.4);
            this.nightAlpha = Math.min(0.7, progress * 0.7);
        } else {
            this.nightAlpha = 0;
        }
    }
    
    draw(ctx) {
        if (this.nightAlpha > 0) {
            ctx.fillStyle = `rgba(0, 0, 30, ${this.nightAlpha})`;
            ctx.fillRect(0, 0, 800, 600);
            
            if (this.nightAlpha > 0.3 && this.stars.length > 0) {
                for (let star of this.stars) {
                    ctx.fillStyle = `rgba(255,255,200,${this.nightAlpha * 0.8})`;
                    ctx.fillRect(star.x, star.y, 2, 2);
                }
            }
        }
    }
```

---

### **Задача 3: **

> Найти причину по которой не отрисовываются иконки здоровья и голода (вместо них квадраты).
> Исправить причину из пункта выше или создать `issues` с меткой `bug fix` с описанием причины.
> Найти в коде компоненты - кнопка рестарт, прогресс-бар здоровья и прогресс-бар голода - перенести их координаты выше к иконкам, кнопку к счетчику дней.

---

### **Задача 4: **

> Открыть файл `ground.js` и полностью закрасить в мягкий приглушенный зеленый цвет.
> Открыть файл `player.js` и исправить деффекты или полностью перезалить его.
> Найти в скрипте место где для древесины (ресурс) установлена иконка и заменить на подходящую.

</details>

---

## 🎼 **Команда Sound & Effects**

<details>
<summary><strong>📁 Развернуть задание для команды Sound</strong></summary>

### **Задача 1: **
> Протестировать звуки на работоспособность и загрузку.
> Переформатировать звуки из `mp3` в формат `waw`, посмотреть еще различные форматы и их вес.
> Заменить старые звуки на новые с такими же именами.

---

### **Задача 2:**

> Перейти в файл `config.js` и форматы на звуках установить с `mp3` на `waw` или те которые будут актуальны после первого задания.
> Протестировать все звуки и создать `issues` с отчетом по звукам и их состоянию с маткой (бадж) `task`.


---

### **Задача 3: **

> Подумать какие звуки или музыка точно пригодятся в будущем.
> Создать `issue` с перечислением нужных звуков на перспективу, добавить пару ссылок на сайты где их можно найти.


---


</details>

---

## 🎮 **Команда Game State & UI **

<details>
<summary><strong>📁 Развернуть задание для команды State & UI</strong></summary>

### **Задача 1: **
> Создать новый скрипт `state/achievement.js` и класс в нем

```javascript
// Система достижений
class AchievementSystem {
    constructor(gameState) {
        this.gameState = gameState;
        this.achievements = {
            wood: { name: '🌲 Wood Master', required: 50, current: 0, done: false },
            kills: { name: '⚔️ Slayer', required: 10, current: 0, done: false }
        };
        this.notification = null;
        this.notifTimer = 0;
    }
}
```
> Добавить новые методы после конструктора
```javascript
   addWood(amount) {
        if (!this.achievements.wood.done) {
            this.achievements.wood.current += amount;
            if (this.achievements.wood.current >= 50) {
                this.unlock('wood');
            }
        }
    }
    
    addKill() {
        if (!this.achievements.kills.done) {
            this.achievements.kills.current++;
            if (this.achievements.kills.current >= 10) {
                this.unlock('kills');
            }
        }
    }
```
> Добавить методы обновления и отрисовки до закрытия класса
```javascript
    unlock(id) {
        const ach = this.achievements[id];
        ach.done = true;
        this.notification = `🏆 ${ach.name}! +20 HP`;
        this.notifTimer = 3;
        this.gameState.healPlayer(20);
    }
    
    update(delta) {
        if (this.notifTimer > 0) {
            this.notifTimer -= delta;
            if (this.notifTimer <= 0) this.notification = null;
        }
    }
    
    draw(ctx) {
        if (this.notification) {
            ctx.fillStyle = "rgba(0,0,0,0.8)";
            ctx.fillRect(200, 100, 400, 40);
            ctx.fillStyle = "#ffd700";
            ctx.font = "bold 14px monospace";
            ctx.fillText(this.notification, 220, 125);
        }
    }
```

---

### **Задача 2: **
> Создать новый скрипт `state/craft.js` и класс в нем

```javascript
class CraftingSystem {
    constructor(gameState, coreGame) {
        this.gameState = gameState;
        this.coreGame = coreGame;
        this.menuOpen = false;
    }
}
```

>Добавить главный метод после конструктора

```javascript
craft(item) {
        if (!this.gameState.gameActive) return false;
        
        if (item === 'spear' && this.gameState.player.wood >= 25) {
            this.gameState.player.wood -= 25;
            this.coreGame.attackDamage = 28;
            this.showMsg("⚔️ Spear crafted! +8 damage");
            return true;
        }
        if (item === 'heal' && this.gameState.player.wood >= 20) {
            this.gameState.player.wood -= 20;
            this.gameState.healPlayer(20);
            this.showMsg("💚 +20 HP");
            return true;
        }
        return false;
    }
```

>Добавить вспомагательные методы 
```javascript
    showMsg(msg) {
        if (this.coreGame.showNotification) this.coreGame.showNotification(msg);
        else console.log(msg);
    }
    
    toggleMenu() { 
        this.menuOpen = !this.menuOpen;
        this.showMsg(this.menuOpen ? "Crafting: 1-Spear(25), 2-Heal(20)" : "Crafting closed");
    }
```

>Добавить метод отрисовки перед закрытием класса
```javascript
    draw(ctx) {
        if (!this.menuOpen) return;
        ctx.fillStyle = "rgba(0,0,0,0.9)";
        ctx.fillRect(250, 150, 300, 200);
        ctx.fillStyle = "#ffde9c";
        ctx.font = "bold 20px monospace";
        ctx.fillText("CRAFTING", 340, 190);
        ctx.font = "14px monospace";
        ctx.fillStyle = this.gameState.player.wood >= 25 ? "#4caf50" : "#888";
        ctx.fillText("1. ⚔️ Spear (25 wood)", 270, 240);
        ctx.fillStyle = this.gameState.player.wood >= 20 ? "#4caf50" : "#888";
        ctx.fillText("2. 💚 Healing (20 wood)", 270, 280);
        ctx.fillStyle = "#888";
        ctx.font = "10px monospace";
        ctx.fillText("Press C to close", 340, 330);
    }
    
    handleKey(key) {
        if (key === '1') this.craft('spear');
        if (key === '2') this.craft('heal');
    }
```

---

### **Задача 3: **
> Создать новый скрипт `state/expeirience.js` и класс в нем

```javascript
// Система опыта
class ExperienceSystem {
    constructor(gameState) {
        this.gameState = gameState;
        this.level = 1;
        this.exp = 0;
        this.expNeeded = 100;
        this.levelUpMsg = null;
        this.msgTimer = 0;
    }
}
```

> Добавить функциональные методы

```javascript

     addExp(amount) {
        this.exp += amount;
        while (this.exp >= this.expNeeded) {
            this.levelUp();
        }
    }
    
    levelUp() {
        this.exp -= this.expNeeded;
        this.level++;
        this.expNeeded = Math.floor(this.expNeeded * 1.5);
        
        this.gameState.player.maxHp = (this.gameState.player.maxHp || 100) + 10;
        this.gameState.healPlayer(20);
        
        this.levelUpMsg = `🎉 LEVEL ${this.level}! +10 HP`;
        this.msgTimer = 2;
    }
```

> Добавить методы обновления и отрисовки

```javascript

    update(delta) {
        if (this.msgTimer > 0) {
            this.msgTimer -= delta;
            if (this.msgTimer <= 0) this.levelUpMsg = null;
        }
    }
    
    draw(ctx, camera, playerX, playerY) {
        if (this.levelUpMsg) {
            const screenX = playerX - camera.x;
            const screenY = playerY - camera.y - 50;
            ctx.fillStyle = "#ffd700";
            ctx.font = "bold 20px monospace";
            ctx.fillText(this.levelUpMsg, screenX - 80, screenY);
        }
    }
```

---

### **Задача 4: **
```javascript

> Продумать систему возможных улучшений и дополнительного функционала на будущее.
> Создать `issue` с перечислением нужных в первую очередь и дополнительных событий и функций с маркером (бадж) `documentation`.
```

</details>

---

## 🤖 **Команда AI & Logic **

<details>
<summary><strong>📁 Развернуть задание для команды AI & Logic</strong></summary>

### **Задача 1: **
> Создать новый скрипт `ui/minimap.js` и класс в нем

```javascript
class MiniMap {
    constructor(gameState, camera) {
        this.gameState = gameState;
        this.camera = camera;
        this.width = 150;
        this.height = 150;
        this.x = 400;
        this.y = 440;
        this.scale = 0.06; // Масштаб: 2400 * 0.06 = 144px
    }
}
```

> Добавить метод отрисовки после конструктора

```javascript
draw(ctx) {
        // Фон мини-карты
        ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
        ctx.fillRect(this.x, this.y, this.width, this.height);
        ctx.strokeStyle = "#ffde9c";
        ctx.lineWidth = 2;
        ctx.strokeRect(this.x, this.y, this.width, this.height);
        
        // Рисуем деревья (зеленые точки)
        ctx.fillStyle = "#2d8a2c";
        for (let tree of this.gameState.world.trees) {
            const mapX = this.x + tree.x * this.scale;
            const mapY = this.y + tree.y * this.scale;
            if (mapX >= this.x && mapX <= this.x + this.width &&
                mapY >= this.y && mapY <= this.y + this.height) {
                ctx.fillRect(mapX, mapY, 2, 2);
            }
        }
        
        // Рисуем ягоды (красные точки)
        ctx.fillStyle = "#cc3366";
        for (let berry of this.gameState.world.berries) {
            const mapX = this.x + berry.x * this.scale;
            const mapY = this.y + berry.y * this.scale;
            if (mapX >= this.x && mapX <= this.x + this.width &&
                mapY >= this.y && mapY <= this.y + this.height) {
                ctx.fillRect(mapX, mapY, 2, 2);
            }
        }
        
        // Рисуем врагов (красные кружки)
        ctx.fillStyle = "#ff3333";
        for (let enemy of this.gameState.enemies) {
            const mapX = this.x + enemy.x * this.scale;
            const mapY = this.y + enemy.y * this.scale;
            if (mapX >= this.x && mapX <= this.x + this.width &&
                mapY >= this.y && mapY <= this.y + this.height) {
                ctx.beginPath();
                ctx.arc(mapX, mapY, 3, 0, Math.PI * 2);
                ctx.fill();
            }
        }
        
        // Рисуем игрока (желтый треугольник)
        const playerX = this.x + this.gameState.player.x * this.scale;
        const playerY = this.y + this.gameState.player.y * this.scale;
        ctx.fillStyle = "#ffd700";
        ctx.beginPath();
        ctx.moveTo(playerX, playerY - 4);
        ctx.lineTo(playerX - 3, playerY + 3);
        ctx.lineTo(playerX + 3, playerY + 3);
        ctx.fill();
        
        // Рисуем область видимости камеры (белая рамка)
        const viewX = this.x + this.camera.x * this.scale;
        const viewY = this.y + this.camera.y * this.scale;
        const viewW = 800 * this.scale;
        const viewH = 600 * this.scale;
        ctx.strokeStyle = "#ffffff";
        ctx.lineWidth = 1;
        ctx.strokeRect(viewX, viewY, viewW, viewH);
        
        // Текст "MAP"
        ctx.fillStyle = "#ffde9c";
        ctx.font = "8px monospace";
        ctx.fillText("MAP", this.x + 5, this.y + 12);
    }
```

---

### **Задача 2: **
> Продумать систему врагов на будущее, посмотреть какие враги (тип, параметры) существуют сейчас.
> Протестировать врагов в бою, проследить их поведение через скрипты.
> Создать `issue` с перечислением возможных дополнительных врагов с маркером (бадж) `documentation`.
---

### **Задача 3:**
> Протестировать врагов в бою, проследить их поведение через скрипты.
> Усилить одних врагов `серьезно` и других `чрезвычайно!` в скриптах.

</details>

---

## 🔰 **Команда Core Mechanics **

<details>
<summary><strong>📁 Развернуть задание для команды Core</strong></summary>

### **Задача 1**
> Создать новый скрипт `core/saves.js` и класс в нем

```javascript
// Система сохранения
class SaveSystem {
    constructor(gameState, coreGame) {
        this.gameState = gameState;
        this.coreGame = coreGame;
    }

    showMsg(msg) {
        if (this.coreGame.showNotification) this.coreGame.showNotification(msg);
        else console.log(msg);
    }
}
```

> Добавить метод сохранения в локальное хранилище

```javascript
    save() {
        const data = {
            wood: this.gameState.player.wood,
            day: this.gameState.day,
            hp: this.gameState.player.hp,
            hunger: this.gameState.player.hunger,
            level: this.gameState.experience?.level || 1
        };
        localStorage.setItem('gameSave', JSON.stringify(data));
        this.showMsg("💾 Game Saved!");
    }
```

> Добавить метод загрузки сохранений 

```javascript
    load() {
        const raw = localStorage.getItem('gameSave');
        if (!raw) { 
            this.showMsg("No save found!"); 
            return false; 
        }
        
        const data = JSON.parse(raw);
        this.gameState.player.wood = data.wood;
        this.gameState.day = data.day;
        this.gameState.player.hp = data.hp;
        this.gameState.player.hunger = data.hunger;
        if (this.gameState.experience) this.gameState.experience.level = data.level;
        
        this.showMsg("📀 Game Loaded!");
        return true;
    }
```

---

### **Задача 2: **
> Перейти в файл `input.js` и добавить новые команды

```javascript
 // Добавить в метод handleKeydown класса InputHandler:
 // НОВЫЕ КОМАНДЫ
    if (e.key === 'c' || e.key === 'C') {
        e.preventDefault();
        if (this.coreGame.crafting) {
            this.coreGame.crafting.toggleMenu();
        }
    }
    
    if (e.key === 's' || e.key === 'S') {
        e.preventDefault();
        if (this.coreGame.saveSystem) {
            this.coreGame.saveSystem.save();
        }
    }
    
    if (e.key === 'l' || e.key === 'L') {
        e.preventDefault();
        if (this.coreGame.saveSystem) {
            this.coreGame.saveSystem.load();
        }
    }
    
    // Обработка цифр для крафта
    if (this.coreGame.crafting && this.coreGame.crafting.menuOpen) {
        if (e.key === '1' || e.key === '2') {
            e.preventDefault();
            this.coreGame.crafting.handleKey(e.key);
        }
    }
```

---

### **Задача 3: **
> Перейти в файл `main.js` и заменить содержимое
```javascript
window.addEventListener('DOMContentLoaded', () => {
    console.log("🎮 Starting Don't Starve Clone...");
    
    const camera = new GameCamera();
    window.gameState.init();
    camera.reset(window.gameState.player.x, window.gameState.player.y);
    
    const gameAI = new GameAI(window.gameState, window.gameBalance, window.gameConfig);
    
    window.soundManager.loadAll(window.gameConfig.sounds, () => {
        console.log("✅ All sounds loaded!");
    });
    
    window.assetLoader.loadAll(window.gameConfig.images, () => {
        console.log("✅ All images loaded!");
    });
    
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const renderer = new GameRenderer(ctx, camera);
    
    const coreGame = new CoreGame(
        window.gameState, 
        window.gameBalance, 
        gameAI, 
        window.effectsManager, 
        window.soundManager, 
        camera
    );
    
    // ДОБАВИТЬ СИСТЕМЫ
    coreGame.showNotification = (msg) => {
        coreGame.notificationMsg = msg;
        coreGame.notifTimer = 2;
    };
    
    const visualEffects = new VisualEffects();
    const dayNight = new DayNightSystem();
    dayNight.initStars();
    const experience = new ExperienceSystem(window.gameState);
    const achievements = new AchievementSystem(window.gameState);
    const crafting = new CraftingSystem(window.gameState, coreGame);
    const saveSystem = new SaveSystem(window.gameState, coreGame);
    
    coreGame.visualEffects = visualEffects;
    coreGame.dayNight = dayNight;
    window.gameState.experience = experience;
    window.gameState.achievements = achievements;
    coreGame.crafting = crafting;
    coreGame.saveSystem = saveSystem;
    
    // ПАТЧИ МЕТОДОВ
    const originalGather = coreGame.gather;
    coreGame.gather = function() {
        const result = originalGather.call(this);
        if (result && this.visualEffects) {
            const trees = this.gameState.getTreesInRange(this.gameState.player.x, this.gameState.player.y, 55);
            if (trees[0]) this.visualEffects.addPickup(trees[0].x, trees[0].y);
        }
        return result;
    };
    
    const originalAttack = coreGame.attack;
    coreGame.attack = function() {
        const nearest = this.gameAI.findNearestEnemy(this.gameState.player.x, this.gameState.player.y, 60);
        const result = originalAttack.call(this);
        if (result && nearest && this.visualEffects) {
            this.visualEffects.addHit(nearest.x, nearest.y);
        }
        return result;
    };
    
    const originalDamageEnemy = gameAI.damageEnemy;
    gameAI.damageEnemy = function(enemy, damage) {
        const wasAlive = enemy && enemy.hp > 0;
        const result = originalDamageEnemy.call(this, enemy, damage);
        if (wasAlive && enemy && enemy.hp <= 0 && window.gameState) {
            if (window.gameState.experience) window.gameState.experience.addExp(25);
            if (window.gameState.achievements) window.gameState.achievements.addKill();
        }
        return result;
    };
    
    const originalAddWood = window.gameState.addWood;
    window.gameState.addWood = function(amount) {
        originalAddWood.call(this, amount);
        if (this.achievements) this.achievements.addWood(amount);
    };
    
    const inputHandler = new InputHandler(canvas, camera, coreGame);
    coreGame.start();
    
    let lastTimestamp = 0;
    
    function animate(timestamp) {
        if (lastTimestamp === 0) {
            lastTimestamp = timestamp;
            requestAnimationFrame(animate);
            return;
        }
        
        let delta = Math.min(0.033, (timestamp - lastTimestamp) / 1000);
        
        if (delta > 0.01) {
            coreGame.update(delta);
            
            // ОБНОВЛЕНИЕ СИСТЕМ
            if (coreGame.visualEffects) coreGame.visualEffects.update(delta);
            if (coreGame.dayNight && coreGame.gameState) {
                coreGame.dayNight.update(coreGame.gameState.dayTimer, coreGame.gameBalance.DAY_DURATION);
            }
            if (coreGame.gameState.experience) coreGame.gameState.experience.update(delta);
            if (coreGame.gameState.achievements) coreGame.gameState.achievements.update(delta);
            if (coreGame.notifTimer) {
                coreGame.notifTimer -= delta;
                if (coreGame.notifTimer <= 0) coreGame.notificationMsg = null;
            }
        }
        
        lastTimestamp = timestamp;
        coreGame.render(renderer);
        
        // ОТРИСОВКА СИСТЕМ
        if (coreGame.dayNight) coreGame.dayNight.draw(renderer.ctx);
        if (coreGame.visualEffects) coreGame.visualEffects.draw(renderer.ctx, camera);
        if (coreGame.gameState.experience) {
            coreGame.gameState.experience.draw(renderer.ctx, camera, coreGame.gameState.player.x, coreGame.gameState.player.y);
        }
        if (coreGame.gameState.achievements) coreGame.gameState.achievements.draw(renderer.ctx);
        if (coreGame.crafting) coreGame.crafting.draw(renderer.ctx);
        if (coreGame.notificationMsg) {
            renderer.ctx.fillStyle = "rgba(0,0,0,0.8)";
            renderer.ctx.fillRect(250, 500, 300, 40);
            renderer.ctx.fillStyle = "#ffde9c";
            renderer.ctx.font = "14px monospace";
            renderer.ctx.fillText(coreGame.notificationMsg, 270, 525);
        }
        
        requestAnimationFrame(animate);
    }
    
    requestAnimationFrame(animate);
    console.log("✅ Game initialized with upgrades!");
});
```
> В `main.js` добавить в нужный участок работу с миникартой
```javascript
// Добавить после создания coreGame, перед inputHandler:

// Создаем мини-карту
const minimap = new MiniMap(window.gameState, camera);
coreGame.minimap = minimap;

// В функции animate, после отрисовки всех систем, добавить:
if (coreGame.minimap) coreGame.minimap.draw(renderer.ctx);
```

> В `renderer.js` добавить в конец перед закрытием класса 
```javascript
// Добавить в класс GameRenderer
    drawMiniMap(gameState, camera) {
        const mapWidth = 150;
        const mapHeight = 150;
        const mapX = 630;
        const mapY = 440;
        const scale = 0.06;
        
        // Фон
        this.ctx.fillStyle = "rgba(0, 0, 0, 0.7)";
        this.ctx.fillRect(mapX, mapY, mapWidth, mapHeight);
        this.ctx.strokeStyle = "#ffde9c";
        this.ctx.lineWidth = 2;
        this.ctx.strokeRect(mapX, mapY, mapWidth, mapHeight);
        
        // Деревья
        this.ctx.fillStyle = "#2d8a2c";
        for (let tree of gameState.world.trees) {
            const mx = mapX + tree.x * scale;
            const my = mapY + tree.y * scale;
            if (mx >= mapX && mx <= mapX + mapWidth && my >= mapY && my <= mapY + mapHeight) {
                this.ctx.fillRect(mx, my, 2, 2);
            }
        }
        
        // Ягоды
        this.ctx.fillStyle = "#cc3366";
        for (let berry of gameState.world.berries) {
            const mx = mapX + berry.x * scale;
            const my = mapY + berry.y * scale;
            if (mx >= mapX && mx <= mapX + mapWidth && my >= mapY && my <= mapY + mapHeight) {
                this.ctx.fillRect(mx, my, 2, 2);
            }
        }
        
        // Враги
        this.ctx.fillStyle = "#ff3333";
        for (let enemy of gameState.enemies) {
            const mx = mapX + enemy.x * scale;
            const my = mapY + enemy.y * scale;
            if (mx >= mapX && mx <= mapX + mapWidth && my >= mapY && my <= mapY + mapHeight) {
                this.ctx.beginPath();
                this.ctx.arc(mx, my, 3, 0, Math.PI * 2);
                this.ctx.fill();
            }
        }
        
        // Игрок
        const px = mapX + gameState.player.x * scale;
        const py = mapY + gameState.player.y * scale;
        this.ctx.fillStyle = "#ffd700";
        this.ctx.beginPath();
        this.ctx.moveTo(px, py - 4);
        this.ctx.lineTo(px - 3, py + 3);
        this.ctx.lineTo(px + 3, py + 3);
        this.ctx.fill();
        
        // Область видимости
        const vx = mapX + camera.x * scale;
        const vy = mapY + camera.y * scale;
        this.ctx.strokeStyle = "#ffffff";
        this.ctx.lineWidth = 1;
        this.ctx.strokeRect(vx, vy, 800 * scale, 600 * scale);
        
        // Надпись
        this.ctx.fillStyle = "#ffde9c";
        this.ctx.font = "8px monospace";
        this.ctx.fillText("MINIMAP", mapX + 5, mapY + 12);
    }
```

> В `ui.js` добавить отрисовку карты в метод общей отрисовки 
```javascript
// В конце метода drawUI() добавить:
this.drawMiniMap(window.gameState, this.camera);
```


</details>

---

## 💼 **Команда Integration & QA **

<details>
<summary><strong>📁 Развернуть задание для команды QA</strong></summary>

### **Задача 1:**

> Создать `issue` с маркером (бадж) `task` & `features` с чек-боксом и описанием каждой задачи для всех команд.
> Сообщить о необходимости заполнить чек-боксы по задачам в `discussions`.
> Проследить за правильным распределением ссылок в html файле. 
> Починить ссылки если есть необходимость.

---

</details>

---


![divider](https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif)



</details>


> [!NOTE]
> Обновлено 21.04.2026

![Версия](https://img.shields.io/badge/версия-0.0.4-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![assets](https://img.shields.io/badge/assets-PNG-orange)
![audio](https://img.shields.io/badge/audio-MP3-blue)


<details> <summary><strong>📁 Часть 10: Полное обновление игры</strong></summary>

## 🎯 **Цель этапа**

Исправить все критические ошибки, улучшить интерфейс, добавить новый ресурс (камень) с полноценной графикой, и настроить баланс игры. Все изменения должны быть совместимы с существующей архитектурой.

---

## 📁 **Общая структура проекта после этапа**

```
js/
├── audio/
│   ├── sound.js          # SoundManager
│   └── effects.js        # EffectsManager
├── config/
│   ├── config.js         # Настройки мира (WORLD_WIDTH, WORLD_HEIGHT)
│   └── balance.js        # Баланс (скорости, урон, длительность дня)
├── state/
│   ├── experience.js     # Система опыта
│   ├── day-night.js      # День/ночь (упростить, убрать звезды)
│   ├── state.js          # GameState (добавить камни)
│   ├── craft.js          # CraftingSystem (ИСПРАВИТЬ ОШИБКУ)
│   └── achievement.js    # Достижения (добавить панель)
├── graphics/
│   ├── assets.js         # AssetLoader
│   ├── renderer.js       # GameRenderer (ИЗМЕНИТЬ ПОЛОСКИ, ДОБАВИТЬ КАМЕНЬ)
│   ├── camera.js         # GameCamera
│   └── visual.js         # VisualEffects
├── ui/
│   ├── input.js          # InputHandler (ИСПРАВИТЬ RESTART, ДОБАВИТЬ A)
│   └── minimap.js        # MiniMap (ПЕРЕНЕСТИ В ПРАВЫЙ УГОЛ)
├── core/
│   ├── ai.js             # GameAI
│   ├── saves.js          # SaveSystem (ИСПРАВИТЬ)
│   ├── core.js           # CoreGame (добавить сбор камня)
│   └── achievement.js    # AchievementSystem
└── main.js               # Главный файл (ИСПРАВИТЬ МУЗЫКУ)
```

---

## 🎨 **Команда Assets & Graphics**

<details>
<summary><strong>📁 Развернуть задание для команды Graphics</strong></summary>

### **Задача 1: Переместить мини-карту**

**Где найти:** `js/ui/minimap.js` → метод `draw()` или `js/graphics/renderer.js` → метод `drawMiniMap()`

**Что нужно сделать:**
- Мини-карта сейчас находится в левом нижнем углу и перекрывает кнопки GATHER и ATTACK
- Нужно переместить её в правый нижний угол
- Координаты: x = 620, y = 440
- Размер оставить 150x150

**Подсказки:**
- Найди переменные `mapX` и `mapY` в методе отрисовки мини-карты
- Измени их значения с `10, 440` на `620, 440`
- Также нужно изменить порядок отрисовки: сначала мини-карта, потом кнопки

**Ожидаемый результат:** Мини-карта находится в правом нижнем углу и не мешает нажимать кнопки.

---

### **Задача 2: Уменьшить полоски здоровья и голода**

**Где найти:** `js/graphics/renderer.js` → метод `drawHealthBars()` или `drawBar()`

**Что нужно сделать:**
- Найти метод, который рисует красную (HP) и оранжевую (Hunger) полоски
- Сейчас полоски длиной 200 пикселей, нужно уменьшить до 20 пикселей
- Разместить их рядом с иконками ❤️ и 🍗 (слева от цифр)
- Убрать текстовые подписи "HP: 85/100" - оставить только цифры

**Подсказки:**
- Метод `drawBar` принимает параметр `w` (ширина) - измени его значение на 20
- Полоски сейчас рисуются в координатах x=10, y=60 (HP) и y=82 (Hunger)
- Чтобы разместить рядом с иконками, используй координаты x=45 для HP и x=135 для Hunger
- Высота полоски должна быть 6-8 пикселей

**Ожидаемый результат:** Маленькие цветные полоски рядом с иконками, показывающие процент здоровья и голода без текста.

---

### **Задача 3: Добавить спрайт камня в загрузчик**

**Где найти:** `js/config/config.js` → объект `images` в `GameConfig`

**Что нужно сделать:**
- Добавить в список загружаемых изображений камень
- Путь: `stone: 'assets/images/stone.png'`
- Убедиться, что файл `stone.png` есть в папке `assets/images/`

**Подсказки:**
- Формат такой же как для `tree: 'assets/images/tree.png'`
- После добавления изображение будет доступно через `assetLoader.getImage('stone')`

**Ожидаемый результат:** Камень загружается при старте игры и готов к отрисовке.

---

### **Задача 4: Нарисовать камень (булыжник) на карте**

**Где найти:** `js/graphics/renderer.js` → создать метод `drawStone(x, y)`

**Что нужно сделать:**
- Создать новый метод `drawStone(x, y)` по аналогии с `drawTree()`
- Использовать загруженный спрайт камня если он есть
- Если спрайта нет, нарисовать серый круг как заглушку
- Размер: 32x32 пикселя (как дерево)

**Подсказки:**
- Скопируй метод `drawTree()` и измени:
  - Имя метода на `drawStone`
  - Имя изображения на `'stone'`
  - Цвет заглушки на серый (`#888888`)
- В методе `render()` добавь вызов `renderer.drawStone()` после отрисовки деревьев

**Ожидаемый результат:** На карте появляются серые камни с текстурой (или круглой заглушкой).

</details>

---

## 🎼 **Команда Sound & Effects**

<details>
<summary><strong>📁 Развернуть задание для команды Sound</strong></summary>

### **Задача 1: Исправить воспроизведение музыки при первом запуске**

**Где найти:** `js/main.js` → блок с `setTimeout` внутри `start()` метода `CoreGame`

**Проблема:** Музыка не играет при первом запуске, потому что звук ещё не загружен.

**Что нужно сделать:**
- Сейчас музыка запускается через `setTimeout` через 1 секунду
- Нужно проверять, что звук `ambient` действительно загружен
- Если не загружен - подождать ещё и попробовать снова

**Подсказки:**
- У `soundManager` есть свойство `sounds` (Map)
- Можно проверить `ambientSound.readyState >= 2` (указывает на готовность)
- Используй рекурсивный setTimeout с проверкой

**Ожидаемый результат:** Музыка начинает играть сразу после загрузки звуков, а не через фиксированную задержку.

---

### **Задача 2: Звук сбора камня**

**Где найти:** `js/audio/effects.js` → класс `EffectsManager`

**Что нужно сделать:**
- Добавить новый метод `addStonePickupEffect(x, y)`
- Использовать существующий звук 'gather'
- Эффект должен отличаться от сбора дерева (серый цвет вместо золотого)

**Подсказки:**
- Скопируй метод `addPickupEffect` и измени цвет на `#aaaaaa`
- В `core.js` в методе сбора камня вызови этот эффект

**Ожидаемый результат:** При сборе камня появляется серый партикл и проигрывается звук.

</details>

---

## 🎮 **Команда Game State & UI**

<details>
<summary><strong>📁 Развернуть задание для команды State & UI</strong></summary>

### **Задача 1: Добавить камни в GameState**

**Где найти:** `js/state/state.js` → класс `GameState`

**Что нужно сделать:**
- В конструкторе добавить `this.world.stones = []`
- В методе `generateWorld()` добавить генерацию камней (булыжников)
- Камни должны генерироваться кластерами, как деревья
- У каждого камня должно быть свойство `stone` (количество камня, 5-15 единиц)

**Подсказки:**
- Скопируй логику генерации деревьев, замени `trees` на `stones`
- Камни могут быть меньше по количеству (8-12 камней на кластер)
- Добавь метод `getStonesInRange(x, y, radius)` для поиска камней рядом
- Добавь метод `removeStone(stone)` для удаления после сбора

**Ожидаемый результат:** В мире появляются камни, их можно найти через `getStonesInRange`.

---

### **Задача 2: Добавить камень в инвентарь игрока**

**Где найти:** `js/state/state.js` → объект `player` в `GameState`

**Что нужно сделать:**
- Добавить свойство `stone: 0` в объект `player`
- Создать метод `addStone(amount)`, увеличивающий количество
- В методе `reset()` обнулять `stone` до 0

**Подсказки:**
- По аналогии с `addWood()` и `player.wood`
- Не забудь добавить stone в сохранения (команда Core)

**Ожидаемый результат:** У игрока есть счетчик камня, который можно изменять.

---

### **Задача 3: Добавить иконку камня в UI**

**Где найти:** `js/graphics/renderer.js` → метод `drawUIPanel()`

**Что нужно сделать:**
- После отображения древесины (🌲) добавить иконку для камня
- Использовать эмодзи 🪨
- Расположить справа от древесины (координаты примерно x=290)
- Отображать количество камня из `gameState.player.stone`

**Подсказки:**
- Используй такой же формат как для древесины: иконка + число
- Шрифт для числа используй `bold 18px monospace`
- Координаты: иконка - x=290, y=25; число - x=315, y=35

**Ожидаемый результат:** В верхней панели рядом с древесиной появилась иконка камня и счетчик.

---

### **Задача 4: Добавить панель достижений**

**Где найти:** `js/state/achievement.js` → класс `AchievementSystem`

**Что нужно сделать:**
- Добавить метод `drawPanel(ctx)` для отображения окна достижений
- Добавить метод `togglePanel()` для открытия/закрытия
- Панель должна показывать все достижения и прогресс по ним
- Открывается по клавише A

**Подсказки:**
- Используй `ctx.fillRect(200, 100, 400, 250)` для окна
- Для каждого достижения показывай: название, текущее значение, требуемое
- Добавь `this.panelOpen = false` в конструктор

**Ожидаемый результат:** При нажатии A открывается окно со списком достижений и прогрессом.

---

### **Задача 5: Исправить ошибку в CraftingSystem**

**Где найти:** `js/state/craft.js` → класс `CraftingSystem`

**Проблема:** Новые рецепты выдают ошибку, потому что в `this.recipes` нет проверки на существование.

**Что нужно сделать:**
- Проверить, что метод `craft()` правильно обрабатывает все рецепты
- Убедиться, что рецепты имеют все необходимые поля
- Добавить проверку `if (!recipe) return false`

**Подсказки:**
- Ошибка возникает когда `recipe` = `undefined`
- Добавь `console.log(itemId, recipe)` для отладки
- Убедись, что в `handleKey()` правильно передается ID рецепта

**Ожидаемый результат:** Крафт работает без ошибок, все рецепты доступны.

</details>

---

## 🤖 **Команда AI & Logic**

<details>
<summary><strong>📁 Развернуть задание для команды AI & Logic</strong></summary>

### **Задача 1: Исправить кнопку RESTART**

**Где найти:** `js/ui/input.js` → метод `handleClick()`

**Проблема:** Кнопка RESTART не работает, потому что координаты не совпадают с местом отрисовки.

**Что нужно сделать:**
- Кнопка RESTART теперь находится в правом верхнем углу (координаты x=680, y=10)
- Нужно обновить проверку клика по этой кнопке
- После рестарта камера должна вернуться к игроку

**Подсказки:**
- Старые координаты были `x > 690 && x < 780 && y > 545 && y < 580`
- Новые координаты: `x > 680 && x < 770 && y > 10 && y < 45`
- После вызова `this.coreGame.restart()` нужно сбросить камеру

**Ожидаемый результат:** При нажатии на кнопку RESTART игра перезапускается корректно.

---

### **Задача 2: Логика сбора камня**

**Где найти:** `js/core/core.js` → метод `gather()`

**Что нужно сделать:**
- Добавить поиск камней в радиусе `GATHER_RADIUS`
- При сборе камня добавлять `stone` в инвентарь
- Уменьшать запас камня у булыжника
- Удалять булыжник когда камень закончился

**Подсказки:**
- Скопируй логику сбора дерева, замени:
  - `getTreesInRange` → `getStonesInRange`
  - `trees[0].wood` → `stones[0].stone`
  - `addWood` → `addStone`
- Используй `gameBalance.GATHER_STONE_AMOUNT` (нужно добавить в balance.js)

**Ожидаемый результат:** При нажатии GATHER рядом с камнем, игрок получает камень в инвентарь.

---

### **Задача 3: Баланс сбора камня**

**Где найти:** `js/config/balance.js` → класс `GameBalance`

**Что нужно сделать:**
- Добавить константу `GATHER_STONE_AMOUNT = 4`
- Добавить константу `STONE_SPAWN_COUNT = 8`
- Увеличить длительность дня: `DAY_DURATION = 60` (было 30)

**Ожидаемый результат:** В игре появляются настройки для баланса камня и день становится длиннее.

</details>

---

## 🔰 **Команда Core Mechanics**

<details>
<summary><strong>📁 Развернуть задание для команды Core</strong></summary>

### **Задача 1: Рецепты крафта с камнем**

**Где найти:** `js/state/craft.js` → объект `recipes`

**Что нужно сделать:**
- Добавить рецепт для кирки (pickaxe): 15 дерева + 10 камня
- Кирка увеличивает добычу камня на +4
- Добавить рецепт для каменной стены: 5 камня (декоративно)
- Обновить отображение рецептов в меню крафта

**Подсказки:**
- В рецепте добавь поле `stone: 10` для кирки
- В методе `craft()` проверяй оба ресурса: `wood >= recipe.wood && stone >= recipe.stone`
- Создай свойство `this.coreGame.stoneBonus` для бонуса от кирки

**Ожидаемый результат:** Появляются новые предметы для крафта, требующие камень.

---

### **Задача 2: Исправить сохранения**

**Где найти:** `js/core/saves.js` → класс `SaveSystem`

**Что нужно сделать:**
- В метод `save()` добавить сохранение позиции игрока (x, y)
- Добавить сохранение времени суток (dayTimer)
- Добавить сохранение количества камня (stone)
- В метод `load()` добавить загрузку всех этих данных

**Подсказки:**
- Сейчас сохраняются только wood, day, hp, hunger, level
- Нужно добавить: `x`, `y`, `dayTimer`, `stone`
- После загрузки нужно обновить камеру и сбросить целевую точку игрока

**Ожидаемый результат:** При сохранении и загрузке восстанавливается позиция игрока, время суток и количество камня.

---

### **Задача 3: Упростить DayNightSystem (убрать звезды)**

**Где найти:** `js/state/day-night.js` → класс `DayNightSystem`

**Что нужно сделать:**
- Удалить массив `this.stars` и метод `initStars()`
- Удалить отрисовку звезд из метода `draw()`
- Оставить только затемнение экрана ночью
- Ночь должна становиться просто темной, без звезд

**Подсказки:**
- Метод `draw()` должен содержать только `ctx.fillStyle = rgba(0,0,30, nightAlpha)`
- Удали цикл `for (let star of this.stars)`
- Удали вызов `initStars()` из конструктора

**Ожидаемый результат:** Ночью экран просто темнеет, без мешающих звезд.

</details>

---

## 💼 **Команда Integration & QA**

<details>
<summary><strong>📁 Развернуть задание для команды QA</strong></summary>

### **Задача 1: Проверить все исправления**

**Что нужно проверить:**

1. **Мини-карта:**
   - [ ] Находится в правом нижнем углу
   - [ ] Не перекрывает кнопки GATHER/ATTACK

2. **Кнопка RESTART:**
   - [ ] Находится в правом верхнем углу
   - [ ] Перезапускает игру при нажатии
   - [ ] Камера возвращается к игроку

3. **Полоски HP/Hunger:**
   - [ ] Полоски стали короче (20px)
   - [ ] Полоски находятся рядом с иконками
   - [ ] Текст "HP:" и "Hunger:" убран

4. **Музыка:**
   - [ ] Играет при первом запуске
   - [ ] Играет после рестарта

5. **Камень:**
   - [ ] Камни генерируются на карте
   - [ ] Камни имеют спрайт (или серую заглушку)
   - [ ] Камни можно собирать (GATHER)
   - [ ] Количество камня отображается в UI
   - [ ] Камень сохраняется и загружается

6. **Крафт:**
   - [ ] Крафт работает без ошибок
   - [ ] Новые рецепты с камнем доступны
   - [ ] Кирка дает бонус к сбору камня

7. **Достижения:**
   - [ ] Панель открывается по клавише A
   - [ ] Показывает прогресс достижений

8. **День/Ночь:**
   - [ ] Ночью экран темнеет
   - [ ] Нет звезд
   - [ ] День стал длиннее (около 60 секунд)

### **Задача 2: Написать отчет об ошибках**

Если что-то не работает, опиши проблему в формате:
- **Где:** файл и строка (если известно)
- **Что происходит:** описание
- **Как должно быть:** ожидаемое поведение

### **Задача 3: Проверить совместимость**

Убедиться, что все изменения работают вместе:
- [ ] Камень не ломает генерацию деревьев
- [ ] Новые рецепты не конфликтуют со старыми
- [ ] Сохранения работают со всеми новыми полями
- [ ] UI не выходит за границы экрана

</details>



</details>


![divider](https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif)


