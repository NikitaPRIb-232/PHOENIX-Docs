# PHOENIX · Проверка первого запуска приложения

## 1. Объект проверки

Компонент OnboardingFlowCoordinator управляет переходами между шагами начальной настройки приложения.

## 2. Проверяемый метод

**Версия исходного кода Phoenix:** исходный коммит `5d7dce13893030bd0bcceb7207293e9949928878`.

Исходный файл компонента:  
[OnboardingFlowCoordinator.kt](../../app/src/main/java/com/example/scratched/onboarding/OnboardingFlowCoordinator.kt)

### 2.1. Выбор метода компонента

В классе `OnboardingFlowCoordinator` несколько самостоятельных методов, поэтому для построения одного потокового графа выбран основной метод перехода между экранами:

```kotlin
fun navigateToNextStep()
```

Метод получает текущее состояние onboarding, выбирает следующее состояние с помощью `when`, обновляет `StateFlow` и при необходимости вызывает `completeOnboarding()`.

Вызов `getNextMissingState()` рассматривается как вызов отдельного метода. Его результат задаётся тестовой конфигурацией: например, отсутствующее Bluetooth-разрешение приводит к `OnboardingState.BLUETOOTH`, а выполнение всех требований — к `OnboardingState.COMPLETED`.

В условии завершения:

```kotlin
if (newState == OnboardingState.COMPLETED &&
    previousState != OnboardingState.COMPLETED) {
    completeOnboarding()
}
```

операторы `&&` рассматриваются как два последовательных предиката. Второй предикат вычисляется только тогда, когда первый истинен.


## 3. Краткое описание алгоритма

Метод `navigateToNextStep()` выполняет следующие действия:

1. Сохраняет текущее состояние в `previousState`.
2. Выбирает новое состояние с помощью `when`.
3. Записывает новое состояние в `_currentState`.
4. Проверяет, перешёл ли пользователь в `COMPLETED` из другого состояния.
5. Если да, вызывает `completeOnboarding()` и сохраняет завершение onboarding.

В `when` предусмотрено 11 вариантов текущего состояния:

| Текущее состояние | Следующее состояние |
|---|---|
| `WELCOME` | `ABOUT` |
| `ABOUT` | `getNextMissingState()` |
| `BLUETOOTH` | `getNextMissingState()` |
| `ENABLE_BLUETOOTH` | `getNextMissingState()` |
| `LOCATION` | `getNextMissingState()` |
| `ENABLE_LOCATION` | `getNextMissingState()` |
| `NOTIFICATION` | `ALL_SET` |
| `ALL_SET` | `COMPLETED` |
| `COMPLETED` | `getNextMissingState()` |
| `FAILED` | Текущее состояние без изменений |
| `REQUIRED_PERMISSION_REJECTED` | `getNextMissingState()` |

## 4. Потоковый граф

### 4.1. Нумерация узлов

| Узел | Операция |
|---:|---|
| 1 | Вход в метод |
| 2 | Чтение `previousState` |
| 3 | Выбор ветви `when` |
| 4 | Ветка `WELCOME` |
| 5 | Ветка `ABOUT` |
| 6 | Ветка `BLUETOOTH` |
| 7 | Ветка `ENABLE_BLUETOOTH` |
| 8 | Ветка `LOCATION` |
| 9 | Ветка `ENABLE_LOCATION` |
| 10 | Ветка `NOTIFICATION` |
| 11 | Ветка `ALL_SET` |
| 12 | Ветка `COMPLETED` |
| 13 | Ветка `FAILED` |
| 14 | Ветка `REQUIRED_PERMISSION_REJECTED` |
| 15 | Объединение ветвей, присваивание `_currentState` |
| 16 | Проверка `newState == COMPLETED` |
| 17 | Проверка `previousState != COMPLETED` |
| 18 | Вызов `completeOnboarding()` |
| 19 | Выход из метода |

### 4.2. Диаграмма

```mermaid
flowchart TD
    N1([1. Начало]) --> N2[2. previousState = currentState]
    N2 --> N3{3. when previousState}

    N3 -->|WELCOME| N4[4. newState = ABOUT]
    N3 -->|ABOUT| N5[5. newState = getNextMissingState]
    N3 -->|BLUETOOTH| N6[6. newState = getNextMissingState]
    N3 -->|ENABLE_BLUETOOTH| N7[7. newState = getNextMissingState]
    N3 -->|LOCATION| N8[8. newState = getNextMissingState]
    N3 -->|ENABLE_LOCATION| N9[9. newState = getNextMissingState]
    N3 -->|NOTIFICATION| N10[10. newState = ALL_SET]
    N3 -->|ALL_SET| N11[11. newState = COMPLETED]
    N3 -->|COMPLETED| N12[12. newState = getNextMissingState]
    N3 -->|FAILED| N13[13. newState = previousState]
    N3 -->|REQUIRED_PERMISSION_REJECTED| N14[14. newState = getNextMissingState]

    N4 --> N15
    N5 --> N15
    N6 --> N15
    N7 --> N15
    N8 --> N15
    N9 --> N15
    N10 --> N15
    N11 --> N15
    N12 --> N15
    N13 --> N15
    N14 --> N15

    N15[15. Обновление currentState] --> N16{16. newState == COMPLETED?}
    N16 -->|Нет| N19([19. Конец])
    N16 -->|Да| N17{17. previousState != COMPLETED?}
    N17 -->|Нет| N19
    N17 -->|Да| N18[18. completeOnboarding]
    N18 --> N19
```

## 5. Цикломатическая сложность

Для расчёта используются три формулы:

- `V(G) = R`, где `R` — количество областей графа;
- `V(G) = E - N + 2`, где `E` — количество дуг, `N` — количество узлов;
- `V(G) = P + 1`, где `P` — количество предикатных узлов.

### 5.1. Подсчёт узлов и дуг

Количество узлов:

`N = 19`.

Количество дуг:

- начало → чтение состояния → `when`: 2;
- `when` → 11 ветвей: 11;
- 11 ветвей → общий узел: 11;
- общий узел → первый предикат: 1;
- первый предикат → выход или второй предикат: 2;
- второй предикат → выход или `completeOnboarding`: 2;
- `completeOnboarding` → выход: 1.

Итого:

`E = 2 + 11 + 11 + 1 + 2 + 2 + 1 = 30`.

### 5.2. Расчёт тремя способами

**Способ 1. По количеству областей**

Граф содержит 13 областей, включая внешнюю область.

`V(G) = R = 13`.

**Способ 2. По количеству дуг и узлов**

`V(G) = E - N + 2 = 30 - 19 + 2 = 13`.

**Способ 3. По предикатным узлам**

Многоальтернативный `when` с 11 исходами эквивалентен 10 последовательным бинарным выборам. Дополнительно имеются два предиката в составном условии `&&`.

`P = 10 + 2 = 12`.

`V(G) = P + 1 = 12 + 1 = 13`.

**Итог:** цикломатическая сложность выбранного метода равна **13**. Для построенного графа требуется базовое множество из 13 независимых путей.

## 6. Базовое множество независимых путей

В таблице перечислены 13 путей. Каждый следующий путь добавляет новую дугу или новый вариант прохождения предикатов относительно ранее выбранных путей.

| Путь | Последовательность узлов | Смысл |
|---|---|---|
| P1 | 1–2–3–4–15–16(нет)–19 | `WELCOME → ABOUT` |
| P2 | 1–2–3–5–15–16(нет)–19 | `ABOUT → BLUETOOTH` |
| P3 | 1–2–3–5–15–16(да)–17(да)–18–19 | `ABOUT → COMPLETED`, завершение сохраняется |
| P4 | 1–2–3–6–15–16(нет)–19 | `BLUETOOTH → BLUETOOTH` |
| P5 | 1–2–3–7–15–16(нет)–19 | `ENABLE_BLUETOOTH → ENABLE_BLUETOOTH` |
| P6 | 1–2–3–8–15–16(нет)–19 | `LOCATION → LOCATION` |
| P7 | 1–2–3–9–15–16(нет)–19 | `ENABLE_LOCATION → ENABLE_LOCATION` |
| P8 | 1–2–3–10–15–16(нет)–19 | `NOTIFICATION → ALL_SET` |
| P9 | 1–2–3–11–15–16(да)–17(да)–18–19 | `ALL_SET → COMPLETED` |
| P10 | 1–2–3–12–15–16(да)–17(нет)–19 | `COMPLETED → COMPLETED` |
| P11 | 1–2–3–12–15–16(нет)–19 | `COMPLETED → BLUETOOTH` |
| P12 | 1–2–3–13–15–16(нет)–19 | `FAILED → FAILED` |
| P13 | 1–2–3–14–15–16(нет)–19 | `REQUIRED_PERMISSION_REJECTED → BLUETOOTH` |

Пути P3 и P9 проверяют переход в `COMPLETED` из состояния, отличного от `COMPLETED`. Путь P10 проверяет ситуацию, когда новое состояние уже равно `COMPLETED`, но предыдущее состояние также было `COMPLETED`: повторное сохранение завершения не выполняется. Путь P11 проверяет обратный переход из `COMPLETED`, когда обязательное разрешение было отозвано.

## 7. Тестовые варианты для OnboardingFlowCoordinator

Для проверки используются реальные `PermissionsManager`, `BluetoothStateManager` и `LocationStateManager`, но их окружение контролируется тестовыми адаптерами. Для хранилища используется тестовая реализация интерфейса `OnboardingStatusRepository`.

Инструментальные тесты используют `UiAutomation` для временного изменения runtime-разрешений приложения. После каждого теста исходные разрешения восстанавливаются. Для проверки ветви уведомлений требуется Android 13 или новее.

| ID | Исходные условия и действия | Ожидаемый результат |
|---|---|---|
| P1 | Первый запуск; вызвать `startAppFlow()`, затем `navigateToNextStep()` | `WELCOME → ABOUT`, завершение не сохраняется |
| P2 | Перейти в `ABOUT`, отозвать `BLUETOOTH_SCAN`, вызвать переход | Новое состояние `BLUETOOTH` |
| P3 | Перейти в `ABOUT`, все разрешения доступны; изменить тестовое хранилище на `firstTime=false`, `completed=true`, вызвать переход | `COMPLETED`, вызов `markComplete()` |
| P4 | Последующий запуск с отсутствующим Bluetooth-разрешением; вызвать переход из `BLUETOOTH` | Остаётся `BLUETOOTH` |
| P5 | Получить `ENABLE_BLUETOOTH`, Bluetooth остаётся выключенным; вызвать переход | Остаётся `ENABLE_BLUETOOTH` |
| P6 | Отозвать `ACCESS_FINE_LOCATION`, Bluetooth включён; вызвать переход из `LOCATION` | Остаётся `LOCATION` |
| P7 | Все разрешения выданы, служба геолокации выключена; вызвать переход из `ENABLE_LOCATION` | Остаётся `ENABLE_LOCATION` |
| P8 | Первый запуск, обязательные разрешения выданы, `POST_NOTIFICATIONS` отозвано; дойти до `NOTIFICATION` и вызвать переход | `ALL_SET` |
| P9 | Первый запуск, все разрешения выданы; дойти до `ALL_SET` и вызвать переход | `COMPLETED`, `markComplete()` вызывается один раз |
| P10 | Последующий запуск, все требования выполнены; текущее состояние `COMPLETED`; вызвать переход | Остаётся `COMPLETED`, повторный `markComplete()` не вызывается |
| P11 | Получить `COMPLETED`, затем отозвать `BLUETOOTH_SCAN` и вызвать переход | Возврат в `BLUETOOTH`, завершение повторно не сохраняется |
| P12 | Bluetooth-адаптер сообщает `NOT_SUPPORTED`; перейти в `FAILED`, вызвать переход | Состояние `FAILED` сохраняется |
| P13 | Получить `BLUETOOTH`, передать отказ обязательного разрешения в `onHandlePermissionsResult()`, затем вызвать переход | `REQUIRED_PERMISSION_REJECTED → BLUETOOTH` |

### 7.1. Сравнение ожидаемых и фактических результатов

Инструментальные тесты добавлены в проект, но в среде подготовки отчёта не запускались: для них требуется Android-устройство или эмулятор с API 33+ и Android instrumentation runner.

Поэтому фактический результат по P1–P13 пока обозначен как **«не запускался»**, а не как PASS. После запуска в Android Studio в таблицу необходимо внести фактическое состояние и результат каждого теста.

Команда запуска в Windows PowerShell:

```powershell
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=com.example.scratched.onboarding.OnboardingFlowCoordinatorBasisPathTest"
```

Класс тестов:

`app/src/androidTest/java/com/example/scratched/onboarding/OnboardingFlowCoordinatorBasisPathTest.kt`


## Вывод

Для метода `navigateToNextStep()` компонента `OnboardingFlowCoordinator` построен потоковый граф из 19 узлов и 30 дуг. Цикломатическая сложность составила 13, что определило размер базового множества независимых путей. Подготовлены 13 инструментальных тестов, однако их фактический запуск требует Android-устройства или эмулятора с API 33+.
