# Оновлена Робота State Machine (processTrainingIMU)

Нова конфігурація з `GroundTime` та `CycleTime` працює значно елегантніше: більше ніяких "завислих" таймінгів. Ми точно знаємо час на землі в момент відриву палиці, а загальний час циклу — в момент наступного удару. І саме в цей найлогічніший момент фіксуємо крок!

```mermaid
stateDiagram-v2
    direction TB
    [*] --> PHASE_IDLE : Старт тренування

    PHASE_IDLE --> PHASE_IMPACT : 📌 ПОЧАТОК КРОКУ (acc >= forceThresholdSq)
    note right of PHASE_IDLE
        ⏱️ СТАРТ відліку всього (t_impact = now)
    end note
    
    PHASE_IMPACT --> PHASE_PUSH : 🔻 КІНЕЦЬ ПІКУ УДАРУ (acc < 0.3 * поріг)
    note right of PHASE_IMPACT
        (Палиця стоїть на землі)
    end note
    
    PHASE_PUSH --> PHASE_RELEASE : 🚀 ВІДРИВ ПАЛИЦІ (по acc АБО horiz_acc)
    note right of PHASE_PUSH
        🏁 ФІКСАЦІЯ: GroundTime = now - t_impact
        (Палиця полетіла вперед)
    end note

    PHASE_RELEASE --> PHASE_IMPACT : 📌 НОВИЙ УДАР (acc >= forceThresholdSq)
    note left of PHASE_RELEASE
        🏁 ФІКСАЦІЯ: CycleTime = now - t_impact_old
        💾 ВИКЛИК: commitStep(GroundTime, CycleTime)
        ⏱️ СТАРТ нового кроку (t_impact = now)
    end note
    
    %% Таймаути
    PHASE_IMPACT --> PHASE_IDLE : ⏳ Таймаут
    PHASE_PUSH --> PHASE_IDLE : ⏳ Таймаут
    PHASE_RELEASE --> PHASE_IDLE : ⏳ Таймаут
```

### Життєвий цикл одного кроку (таймінги)

Уявіть, що ви починаєте йти:

1. **`PHASE_IDLE` ➝ `PHASE_IMPACT` (ПАЛИЦЯ Б'Є ПО ЗЕМЛІ)**
   - Зберігається основна мітка початку кроку `t_impact = now`. У цей момент фактично починається хід годинника і для часу на землі, і для загального часу циклу.
   - Починаємо відстежувати силу удару (`peakImpactAcc`) та кут нахилу (`strikeAngle`).

2. **`PHASE_IMPACT` ➝ `PHASE_PUSH` (Вібрація від удару стихла)**
   - Пік сили удару знайдено. Ми просто чекаємо на відрив палиці. Оскільки вона міцно вперта в землю, її горизонтальне прискорення близьке до `0`, а вертикальне рівне `1G`.

3. **`PHASE_PUSH` ➝ `PHASE_RELEASE` (ВІДРИВ)**
   - Умова спрацювала: або різкий ривок вверх (`acc > 1.44G`), або різкий помах палиці вперед паралельно землі (`getHorizontalAcc() > 0.5G`).
   - 🏁 **СТАЄ ВІДОМИМ `GroundTime`**. (Час від удару до цього моменту).

4. **`PHASE_RELEASE` ➝ `PHASE_IMPACT` (НАСТУПНИЙ УДАР)**
   - Палиця перелетіла по повітрю і знову вдарила землю.
   - 🏁 **СТАЄ ВІДОМИМ `CycleTime`**. (Час від попереднього удару до цього).
   - 💾 **`commitStep(GroundTime, CycleTime)`**. Ми надсилаємо всю довершену статистику.
   - Годинник стартує з нуля: `t_impact = now`. Цикл повторюється!
