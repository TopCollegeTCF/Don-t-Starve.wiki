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

## 🎨 **Команда Assets & Graphics (2-3 человека)**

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
