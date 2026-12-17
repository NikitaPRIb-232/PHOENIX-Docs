[PHOENIX](../README.md) / Исходный код

# PHOENIX для Android

Эту папку можно открыть в Android Studio как самостоятельный проект. В ней находятся исходники приложения 1.1.1, Gradle Wrapper, ресурсы и тесты.

[APK и контрольная сумма](https://github.com/NikitaPRIb-232/PHOENIX-Docs/releases/tag/v1.1.1) · [Руководство пользователя](../06_Техническая_документация/Руководство%20пользователя/README.md) · [Документация и схемы](../06_Техническая_документация/README.md)

## Структура

| Путь | Назначение |
| --- | --- |
| [app/src/main/java/com/example/scratched](app/src/main/java/com/example/scratched) | Вход в приложение, навигация, управление экраном и профилем |
| [feature/chat](app/src/main/java/com/example/scratched/feature/chat) | Сеансы переписки и обработка сообщений |
| [transport](app/src/main/java/com/example/scratched/transport) | Соединения по Bluetooth Low Energy |
| [ui](app/src/main/java/com/example/scratched/ui) | Интерфейс и темы оформления |
| [app/src/main/res](app/src/main/res) и [design/svg](design/svg) | Ресурсы Android и оригиналы векторной графики |
| [app/src/test](app/src/test) | Локальные проверки |
| [app/src/androidTest](app/src/androidTest) | Тесты для Android-устройств |
| [docs/testing](docs/testing) | Материалы по тестированию отдельных компонентов |

## Сборка

1. Скачайте проект или клонируйте [PHOENIX-Docs](https://github.com/NikitaPRIb-232/PHOENIX-Docs).
2. Откройте папку `11_Исходный_код` в Android Studio и дождитесь синхронизации Gradle. Для контрольной сборки использованы JDK 21 и Android SDK 36. Минимальная версия для установки — Android 10 (API 29).
3. Из этой папки выполните команды в PowerShell.

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
```

В Linux и macOS используйте `./gradlew`. Установочный файл после успешной сборки находится в `app/build/outputs/apk/debug/app-debug.apk`. Для проверок с подключённым телефоном предусмотрена команда `.\gradlew.bat :app:connectedDebugAndroidTest`.

## Проверка от 17 декабря 2026 года

| Версия | Всего | Прошли | Не прошли |
| --- | ---: | ---: | ---: |
| [Исходная версия с несколькими BLE-соединениями](https://github.com/NikitaPRIb-232/PHOENIX-Docs/tree/ble-base-2026-12-04/11_%D0%98%D1%81%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D0%B9_%D0%BA%D0%BE%D0%B4) | 35 | 30 | 5 |
| PHOENIX 1.1.1 с интерфейсом | 41 | 36 | 5 |

Задача `assembleDebug` выполнена. Задача `testDebugUnitTest` завершилась с ошибкой на обеих версиях. Все шесть дополнительных тестов интерфейса прошли. На обеих версиях воспроизводятся следующие сбои.

| Класс | Тест |
| --- | --- |
| DirectChatLab1IntegrationTest | `earlyMessageIsNotCommittedBeforeHandshakeCompletes` |
| DirectChatLab1IntegrationTest | `whitespaceOnlyMessageIsNotPersisted` |
| ChatFramesLab1Test | `rejectsUnpairedUtf16SurrogateWithoutSilentDataLoss` |
| ChatFramesLab1Test | `rejectsNonFinalFrameAtExactLimit` |
| Variant4QuadraticBasisPathTest | `p3_positiveDiscriminantCalculatesTwoRoots` |

Последняя проверка относится к учебному заданию с квадратным уравнением. Результаты испытаний на телефонах приведены в разделе [Тестирование](../07_Тестирование/README.md).

## Обновление кода

Вносите изменения в эту папку. Перед коммитом проверьте сборку и результаты тестов, сравните изменения с предыдущей версией. При обновлении графики сохраняйте SVG и соответствующие ресурсы Android. Для нового выпуска обновите номер версии, ссылку на APK и контрольную сумму в [разделе демонстрации](../09_Презентационные_материалы/Демонстрация%20приложения/README.md).
