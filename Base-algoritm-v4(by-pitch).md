# Блок-схема `processTrainingIMU`

State Machine (блок-схема) алгоритму детекції кроку

```mermaid
flowchart TD
    Start((Нові дані з IMU:\nacc, pitch)) --> CheckLimit

    CheckLimit{pitch >= 83.0°?}
    CheckLimit -- Так --> Drop[Ігнорувати дані\nКінець функції]
    CheckLimit -- Ні --> Calcs[Розрахунок horizontal\nacceleration]

    Calcs --> Step2[Збереження acc у\nковзне вікно stepAccWindow]
    Step2 --> SwitchState{Який поточний\nstepPhase?}

    %% PHASE IDLE
    SwitchState -- PHASE_IDLE --> IdleAccCheck{acc >=\nforceThresholdSq?}
    
    IdleAccCheck -- Так\nПочаток нового кроку! --> IdleCommitCheck{Попередній крок\nіснує?}
    IdleCommitCheck -- Так --> Commit[Виклик commitStep\nз попередніми даними]
    IdleCommitCheck -- Ні --> SetupImpact
    Commit --> SetupImpact[Встановити stepPhase = PHASE_IMPACT\nlocalMaxPitch = pitch\npeakImpactAcc = acc\nt_impact = now]
    SetupImpact --> EndFn
    
    IdleAccCheck -- Ні --> IdleSwingHelper{Вже був t_release?}
    IdleSwingHelper -- Так\nМи ще в маху --> Sum[Акумулюємо horizAcc\nдля середнього значення]
    IdleSwingHelper -- Ні --> EndFn
    Sum --> EndFn

    %% PHASE IMPACT
    SwitchState -- PHASE_IMPACT --> ImpactPitchCheck{pitch >\nlocalMaxPitch?}
    ImpactPitchCheck -- Так --> UpdateImpact[Оновити локальний максимум:\nlocalMaxPitch = pitch\npeakImpactAcc = acc\nt_impact = now]
    ImpactPitchCheck -- Ні --> ImpactEndCheck
    UpdateImpact --> ImpactEndCheck{acc < forceThreshold\nАБО\npitch < localMax - 1°?}
    
    ImpactEndCheck -- Так\nПік пройдено! --> GroundSetup[Встановити stepPhase = PHASE_GROUND\nstrikeAngle = localMaxPitch\nlocalMinPitch = pitch]
    GroundSetup --> EndFn
    ImpactEndCheck -- Ні --> EndFn

    %% PHASE_GROUND
    SwitchState -- PHASE_GROUND --> GroundMinCheck{pitch <\nlocalMinPitch?}
    GroundMinCheck -- Так --> UpdateMin[Оновити локальний мінімум:\nlocalMinPitch = pitch]
    GroundMinCheck -- Ні --> GroundEndCheck
    UpdateMin --> GroundEndCheck{pitch >\nlocalMinPitch + 1°?}
    
    GroundEndCheck -- Так\nВідрив палиці! --> ReleaseSetup[Встановити stepPhase = PHASE_IDLE\nliftAngle = localMinPitch\npeakLiftAcc = getMax з вікна\nt_release = now]
    ReleaseSetup --> EndFn
    GroundEndCheck -- Ні --> EndFn
    
    EndFn((Кінець))
    
    %% Styling
    classDef state fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;
    classDef decision fill:#0f172a,stroke:#eab308,stroke-width:2px,color:#f8fafc;
    classDef action fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#f8fafc;
    classDef drop fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#f8fafc;

    class SwitchState,IdleAccCheck,IdleCommitCheck,IdleSwingHelper,ImpactPitchCheck,ImpactEndCheck,GroundMinCheck,GroundEndCheck decision;
    class SetupImpact,Commit,UpdateImpact,GroundSetup,UpdateMin,ReleaseSetup action;
    class Drop drop;
    class Start,EndFn state;
```
