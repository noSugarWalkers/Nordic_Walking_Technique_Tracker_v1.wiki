# Робота State Machine (processTrainingIMU)

Щоб зрозуміти як працює оновлена логіка і як рахується один повний «крок», давайте подивимось на цю графічну схему і прочитаємо сценарій нижче.

```mermaid
stateDiagram-v2
    direction TB
    [*] --> PHASE_IDLE : Старт тренування

    PHASE_IDLE --> PHASE_IMPACT : 📌 УДАР (acc >= forceThresholdSq)
    
    PHASE_IMPACT --> PHASE_PUSH : 🔻 КІНЕЦЬ УДАРУ (acc < 0.3 * поріг)
    note right of PHASE_IMPACT
        ⏱️ СТАРТ: PushTime
        ⏱️ ФІНІШ: SwingTime (і КОМІТ ПОПЕРЕДНЬОГО кроку)
    end note
    
    PHASE_PUSH --> PHASE_RELEASE : 🚀 ВІДРИВ (acc > LIFT_ACC_THRESH)
    note right of PHASE_PUSH
        ⏱️ СТАРТ: SwingTime
        ⏱️ ФІНІШ: PushTime (збережено для коміту)
    end note

    PHASE_RELEASE --> PHASE_IMPACT : 📌 НОВИЙ УДАР (acc >= forceThresholdSq)
    note left of PHASE_RELEASE
        ⚠️ SwingTime ще ТРИВАЄ, хоча 
        палиця вже торкнулась землі!
    end note
    
    %% Таймаути
    PHASE_IMPACT --> PHASE_IDLE : ⏳ Таймаут > 2 сек
    PHASE_PUSH --> PHASE_IDLE : ⏳ Таймаут > 2 сек
    PHASE_RELEASE --> PHASE_IDLE : ⏳ Таймаут > 2 сек
```

### Життєвий цикл одного кроку (таймінги)

Уявіть, що ви починаєте йти:

1. **`PHASE_IDLE` ➝ `PHASE_IMPACT` (Палиця б'ється об землю)**
   - Зчитується **тільки** максимальна сила удару (`peakImpactAcc`) та кут (`strikeAngle`). Відлік часу *ще не йде*.

2. **`PHASE_IMPACT` ➝ `PHASE_PUSH` (Вібрація від удару стихла, ви обперлися)**
   - 🏁 **СТАРТ `PushTime`**. Це саме той момент, про який ви просили: `acc < forceThresholdSq * IMPACT_FALL_RATIO`.

3. **`PHASE_PUSH` ➝ `PHASE_RELEASE` (Ви відштовхнулися і відірвали палицю)**
   - 🛑 **КІНЕЦЬ `PushTime`**. Зберігаємо тривалість відштовхування (`last_push_duration = поточний PushTime`).
   - 🏁 **СТАРТ `SwingTime`**. Час перенесення пішов.
   - Перші 100 мс після цього фіксують найкращу силу відриву (`peakLiftAcc`).

4. **`PHASE_RELEASE` ➝ `PHASE_IMPACT` (Ви зробили крок і ЗНОВУ вдарили палицею)**
   - Удар щойно стався, але **`SwingTime` продовжує рахуватись!** 
   - Під час цієї `PHASE_IMPACT` (нового удару) ми фіксуємо *новий* кут і *нову* силу удару.

5. **`PHASE_IMPACT` ➝ `PHASE_PUSH` (Вібрація НОВОГО удару стихла)**
   - 🛑 **КІНЕЦЬ `SwingTime`**. Вітаємо, період вашого кроку повністю закрито! 
   - 💾 **`commitStep(PushTime, SwingTime)`**. Ось тільки ТУТ викликається звітність: вона бере збережений `PushTime` (наш пункт 3), щойно закритий `SwingTime`, а також силу наступного удару під час якого ми перебували.
   - Одразу після цього починається відлік `PushTime` для *нового* кроку.

### Чому цикл замкнений саме так?
Тому що ви захотіли, щоб `SwingTime` закінчувався, а `PushTime` починався **в один і той самий момент** (перехід `IMPACT ➝ PUSH`). Тобто, немає жодної "дірки" у часі. `PushTime` + `SwingTime` = ідеальний загальний час циклу (каденс), який покриває всі 100% часу між відштовхуваннями.
