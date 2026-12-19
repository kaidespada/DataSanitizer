# Матрица приёмочных проверок DataSanitizer

Дата: 16.12.2026. ТЗ: [ПР4.md](ПР4.md), пункты 4 и 8. ТЗ не изменялось.

## 1. Условия и статусы

Windows 11 Pro x64, .NET SDK 11.0.100, target net8.0-windows. Intel Core i7-12650H, 16 логических процессоров, 16088 МиБ RAM. Подробности: `Evidence/environment.json`, `Evidence/dotnet-info.txt`.

PASS означает только фактическое прохождение указанного сценария на указанном уровне. FAIL означает подтверждённое отклонение; NOT RUN означает отсутствие требуемого прогона. N/A не используется: исключения из ТЗ не согласовывались. Отсутствие связанных сущностей и авторизации описано как состав модели, а не как исключение обязательного требования.

Интеграционные тесты запускают production-сервисы, EF Core SQLite и настоящее окно WPF внутри тестового процесса. Это не полный прогон опубликованного EXE. Для него выделена таблица 3. Прогоны используют новые тестовые каталоги; обычная пользовательская БД не изменялась. Перед UI-тестами дополнительные английские правила удаляются только из тестовой БД.

Основные доказательства: `Evidence/tests-before.log`, `Evidence/acceptance-before.json`, `Evidence/tests-after.log`, `Evidence/acceptance-results.json`. JSON хранит время и фактический результат каждой проверки. Подготовка данных и точные проверки: `tests/Acceptance/Program.cs`.

## 2. Выполненные интеграционные проверки

| ID | Требование | Предусловия и тестовые данные | Шаги | Ожидаемый результат | Фактический результат | Статус и доказательство |
| --- | --- | --- | --- | --- | --- | --- |
| DB01 | F02; 4.1.3 | Новый изолированный каталог | Initialize; прочитать правила; Initialize повторно | Три исходных правила; повтор без потери данных | SQLite migration and 3 seed rules; second initialization preserves rows | PASS; acceptance-results.json: DB01 |
| DB02 | F02 | Правило Value/Zero/Mean; имя с пробелами | Сохранить; прочитать; изменить Mean на Median; открыть новый сервис | Одна запись с прежним Guid; имя обрезано; изменение сохранено | Create, read, trim, update and reopen SQLite context | PASS; acceptance-results.json: DB02 |
| DB03 | F02; правило уникальности ЛР7 | Есть Value/Zero | Сохранить value/Zero с другим Guid; затем Value/Empty | Дубликат отклонён; другое условие разрешено | Case-insensitive duplicate rejected; different trigger accepted | PASS; acceptance-results.json: DB03 |
| DB04 | F02 | Правило DB02 существует | Удалить по Guid; перечитать; повторить удаление | Записи нет; остальные сохранены; повтор безопасен | Delete persisted; repeated delete safe | PASS; acceptance-results.json: DB04 |
| VAL01 | F02; БР_02 | Пробелы; 121 символ; Text+Mean; min>max; NaN; Int32 min=1.5; неизвестный enum | По очереди передать 7 правил в SaveAsync | Все отклонены до записи | 7 invalid rules rejected before writing | PASS; acceptance-results.json: VAL01 |
| DB05 | F02; 4.3; N02 | Копия тестовой БД открыта Mode=ReadOnly; фабрика с IOException | Сохранить сервисом и ICommand редактора; инициализировать VM с ошибкой БД | Записи нет; понятные сообщения; процесс не падает | Read-only DB rejects save with editor message; initialization failure handled | PASS; acceptance-results.json: DB05 |
| DB06 | F02; 4.3 | Изолированная БД после CRUD | Выполнить PRAGMA integrity_check | Ответ ok | PRAGMA integrity_check=ok; database in isolated writable data directory | PASS; acceptance-results.json: DB06 |
| PATH01 | 4.3; локальные данные | DATASANITIZER_DATA_DIR содержит точку с запятой | Создать БД фабрикой; проверить файл | Корректный путь; параметры подключения не повреждены | SQLite connection string escapes semicolon in configured directory | PASS; acceptance-results.json: PATH01 |
| T01-CSV | F01 | numeric.csv: Class/Value, 4 строки | Вызвать InspectAsync; проверить заголовки, тип и строки | Два заголовка; 4 строки; Value типа Int32 | CSV headers, 4 rows, Int32 type | PASS; acceptance-results.json: T01-CSV |
| T01-XLSX | F01 | sample.xlsx: первый лист, 2 строки | Прочитать InspectAsync | Class/Value; 2 строки | XLSX first sheet: 2 columns, 2 rows | PASS; acceptance-results.json: T01-XLSX |
| T01-SIZE | F01; T01 частично | boundary.csv длиной 524288000 байт | Вызвать только CheckFile | Лимит размера не отклоняет файл | Exactly 524288000 bytes accepted by size validator; not full-file import | PASS; acceptance-results.json: T01-SIZE |
| T02 | F01; T02 | bad.json; over.csv 501 МиБ; несуществующий путь | Попытаться выполнить InspectAsync | Каждый отклонён с причиной | JSON, 501 MiB and nonexistent file rejected | PASS; acceptance-results.json: T02 |
| T03-MEAN | F02; F03; БР_02; T03 | Value=[0,2,4,10]; Double/Zero/Mean | Выполнить RunAsync; прочитать первую замену | 16/3 без участия нуля; 4 строки; 1 замена; 0 ошибок | 0 replaced by 5,333333333333333; all 4 rows retained | PASS; acceptance-results.json: T03-MEAN |
| T03-MEDIAN | F02; F03; T03 | Value=[0,2,4,10]; Double/Zero/Median | Выполнить RunAsync | Ноль заменён на 4 | Median without zero = 4 | PASS; acceptance-results.json: T03-MEDIAN |
| T03-DELETE | F03; T03 | Три строки, одна пустая Value; Empty/DeleteRow | Выполнить RunAsync | 1 удалена; 0 ошибок; 2 оставлены | Null row deleted, not counted as validation error | PASS; acceptance-results.json: T03-DELETE |
| T03-INT32 | F02; F03; T03 | Value=[0,2,4,10]; Int32/Mean | Вычислить среднее и проверить результат | Дробная статистика не удаляет строку; все 4 сохранены | Int32 mean keeps all rows | PASS; acceptance-results.json: T03-INT32 |
| T04 | F03; N02; БР_03; T04 | 100 строк: 10 с лишним полем, 25 неверных чисел | Обработать; проверить счётчики, результат и лог | 35 ошибок; 65 строк опубликовано; ошибки в журнале | 35/100 invalid including 10 malformed rows: accepted; 65 output rows; error log exists | PASS; acceptance-results.json: T04 |
| T05 | F03; N02; БР_03; T05 | Предыдущий успех; 100 строк, 36 неверных | Запустить ошибочный файл; сравнить старый CSV и число файлов | Отказ; временный CSV удалён; предыдущий неизменен | 36/100 rejected, partial file removed, previous result unchanged | PASS; acceptance-results.json: T05 |
| EMPTY | F01; F03 | Только заголовок; отдельно заголовки A,a | Обработать пустой набор; проанализировать дубликаты заголовков | Сообщения Нет строк данных и повторяющиеся заголовки | Header-only data and duplicate headers rejected | PASS; acceptance-results.json: EMPTY |
| T06 | F04; БР_04; T06 | 100 строк: A=60, Value=1; B=40, Value=2 | CalculateAsync по Class; проверить 5 строк результата | По 20 строк; среднее 1.4; дисперсия 0.24; из них следует 12A/8B | 5 folds, 20 rows each; binary values imply A=12/B=8, mean 1.4, variance 0.24 | PASS; acceptance-results.json: T06 |
| T06-NEG | F04; T06 | Два класса по 2 примера | CalculateAsync | Предупреждение о недостатке пяти примеров | Insufficient class count rejected | PASS; acceptance-results.json: T06-NEG |
| T07-QUEUE | F05; БР_01; T07 частично | FileSystemWatcher; один локальный CSV | Дополнить файл; измерить write-to-callback | Callback не позднее 500 мс для одиночного изменения | File write to callback 363 ms (includes OS notification; single event scenario) | PASS; acceptance-results.json: T07-QUEUE |
| T08 | F05; N02; T08 | Заголовки Class,Value; ожидаются Renamed,Value | RunAsync с несовместимой схемой | Отказ до публикации нового результата | Changed required schema rejected before output | PASS; acceptance-results.json: T08 |
| CANCEL | 4.3; N02 | Заранее отменённый CancellationToken | Запустить RunAsync | Операция отклонена без нового результата | Pre-cancelled processing produces no result | PASS; acceptance-results.json: CANCEL |
| T10-CSV | F07; T10 частично | Успешный результат numeric.csv | ExportCsvAsync; сравнить байты | Экспорт идентичен результату | Exported CSV equals successful result byte-for-byte | PASS; acceptance-results.json: T10-CSV |
| UI01 | F01; F03; F06 | Реальное окно WPF в интеграционном процессе; только три исходных правила | Показать окно; SelectFile sensors.csv; RunAsync; снять RenderTargetBitmap | Окно видно; таблица получена; 12 столбиков; снимок не пуст | Real WPF window shown; source inspected; pipeline bound to 12 histogram bars; rendered screenshot saved | PASS; acceptance-results.json: UI01 |
| SEARCH | Доп. функция ЛР7; F02 | Три исходных правила | Ввести каТЕГ; несуществующее; сброс; медиан | Фильтр по столбцу и действию; пустой результат; сброс без изменения БД | Search by mixed-case column, operation, no-result and reset checked in WPF collection view | PASS; acceptance-results.json: SEARCH |
| T11 | F07; БР_05; T11 | Новая VM без результата | Проверить CanExport; попытаться экспортировать CSV | Экспорт недоступен; файл не создан | Before processing export disabled and no CSV created | PASS; acceptance-results.json: T11 |
| UI-EDITOR | F02 | Редактор с пустым столбцом | Вызвать SaveCommand; дождаться ValidationMessage | Понятная ошибка обязательного поля | Editor ICommand exposes required-field validation message | PASS; acceptance-results.json: UI-EDITOR |
| T07-LOCK | F05; N02; T07 частично | CSV заблокирован FileShare.None; схема известна | RunAsync(true); через 500 мс снять блокировку; дождаться | Ожидание стабилизации; повтор примерно через 2 секунды; успех | Locked file shows waiting status; unlocked after 500 ms; retry succeeds after 2101 ms | PASS; acceptance-results.json: T07-LOCK |
| T08-UI | F05; N02; T08 | Успешный CSV и доступный экспорт | Переименовать обязательный столбец; RunAsync(true) | Ошибка схемы; старые сводка и экспорт сохранены | Schema failure preserves successful summary and export state | PASS; acceptance-results.json: T08-UI |
| SOURCE | F07; N02 | Успешный CSV с русскими заголовками | Попытаться экспортировать поверх источника; сравнить текст | Отказ; исходный файл не изменён | CSV export over source rejected; source unchanged | PASS; acceptance-results.json: SOURCE |
| N04 | F01; N04 частично | CSV немного больше 100 МиБ, первые 100 строк корректны | Замерить SelectFileAsync до обновления VM | 100 строк получены не дольше 2000 мс на этом этапе | 100 MiB CSV structure to bound VM: 90 ms (not human input-to-paint measurement) | PASS; acceptance-results.json: N04 |
| N01 | F06; N01 частично | 100000 строк; два класса; числовые правила | RunAsync вручную; UpdateLayout; проверить ChartBars | 12 столбиков и успех не дольше 2500 мс на этом этапе | 100000 rows through pipeline and WPF layout: 1227 ms; monitor end-to-end not measured | PASS; acceptance-results.json: N01 |
| TEMP-CLOSE | 4.7 частично | Окно после последней успешной обработки | Закрыть окно; проверить последний рабочий файл | Файл текущего результата удалён | Current working result removed on close | PASS; acceptance-results.json: TEMP-CLOSE |

Повторный прогон: 35 PASS, 0 FAIL. Это количество тестов таблицы 2, не количество полностью принятых требований ТЗ. В первом прогоне DB01/DB02/DB03/DB04/PATH01 и часть UI зависели от сломанной миграции; T03-INT32 и TEMP-CLOSE выявили самостоятельные дефекты. Промежуточный прогон также выявил недостаток подготовки тестов: правило Value мешало русскому CSV; тесты изолированы. Непроведённые условия не превращались в PASS.

## 3. Опубликованный EXE

Пакет: Release, win-x64, self-contained, .NET 8. Фактический запуск из `artifacts/publish/win-x64` без отладчика. Методика: `tools/Test-Published.ps1`. Доказательство: `Evidence/published-ui.log` и снимки.

| ID | Требование | Предусловия и данные | Шаги | Ожидаемый результат | Фактический результат | Статус / доказательство |
| --- | --- | --- | --- | --- | --- | --- |
| PUB01 | Запуск; 4.5 | Новый published-data каталог; self-contained EXE | Запустить EXE из папки публикации | Главное окно без падения | Создано окно DataSanitizer, процесс управляется UI Automation | PASS; published-ui.log; published-startup.png |
| PUB02 | F01, F03 | Исходные правила; examples/sensors.csv | Ввести путь через UIA; нажать анализ и конвейер | Успех; экспорт разрешён | Таблица обработана; экспорт CSV активен | PASS; published-ui.log; published-main.png |
| PUB05 | Поиск ЛР7 | Три исходных правила | Ввести Категория; очистить поиск кнопкой | 1 из 3; затем 3 из 3 | Счётчики совпали | PASS; published-ui.log |
| PUB03 | F06, часть T09 | Успешная очистка | Выбрать вкладку График | Непустая гистограмма | Гистограмма отображена; снимок просмотрен | PASS; published-chart.png |
| PUB04 | F07, T10 PNG | Успешный график | Открыть диалог PNG; ввести путь и сохранить | Читаемый PNG 800x420 | Диалог открыт; SetFocus элемента имени файла недоступен; PNG не создан | NOT RUN; published-ui.log |

Снимок окна с графиком не является доказательством экспорта PNG. Неудачные попытки автоматизации сохранены в диагностических логах, а не объявлены дефектом приложения.

## 4. Полнота обязательной приёмки T01-T12

| Тест / требование | Предусловия, данные и оставшиеся шаги | Ожидается | Факт и статус | Доказательство / причина |
| --- | --- | --- | --- | --- |
| T01 / F01 | CSV/XLSX, допустимый файл ровно 500 МиБ; импортировать полностью | Импорт всех допустимых форматов/размеров | NOT RUN в полном объёме; малые CSV/XLSX PASS, проверка размера PASS | Полный 500-МиБ импорт не выполнялся |
| T01 / N04 | CSV 100 МиБ; замерить от выбора до отрисовки структуры | Не более 2 секунд | NOT RUN для точного критерия; VM-этап 90 мс | N04 в JSON; input-to-paint не измерен |
| T02 / F01 | JSON и 501 МиБ; открыть | Отказ с причиной | PASS на уровне сервиса | T02 в JSON |
| T03 / F02 | 0,2,4,10; Mean/Median/DeleteRow; несовместимый Text | 5.33; 4; удаление; запрет Text | PASS на уровне сервиса и валидации | T03-*, VAL01 |
| T04 / F03, N02 | 100 строк, 35 ошибок, из них 10 с лишними полями | 65 корректных строк; лог; успех | PASS на уровне сервиса | T04 в JSON и тестовые Logs |
| T05 / F03, N02 | 36 ошибок из 100; есть старый результат | Отказ; старый файл сохранён | PASS на уровне сервиса | T05 в JSON |
| T06 / F04 | 60 A и 40 B; 5 фолдов | По 12 A, 8 B; статистика | PASS на уровне сервиса | T06 и T06-NEG в JSON |
| T07 / F05 | Одиночное событие; краткая блокировка; отдельно серия событий и длительная блокировка | Очередь до 500 мс; повтор через 2 с; возобновление | NOT RUN в полном объёме; одиночный callback 363 мс и краткий lock 2101 мс PASS | Интенсивная серия и длительный lock не проверены; K03 |
| T08 / F05, N02 | Изменить заголовок после успеха | Ошибка схемы; старый результат доступен | PASS сервис/VM | T08, T08-UI; журнал пишется сервисом |
| T09 / N01 | 100000 строк; событие ОС; замерить до видимого графика | Не более 2.5 секунды | NOT RUN для полного критерия; ручной этап 1227 мс | N01 в JSON; время от события ОС не измерено |
| T10 / F07 | После успеха сохранить CSV и PNG опубликованным EXE | Валидные файлы последнего результата | NOT RUN в полном объёме; CSV сервиса PASS | T10-CSV, PUB04 |
| T11 / БР_05 | Нет успешного результата; попытаться экспортировать | Экспорт недоступен; файлов нет | PASS на уровне VM | T11 в JSON |
| T12 / N03 | Отключённая сеть; контроль трафика; импорт/мониторинг/экспорт | Всё работает; исходящих запросов нет | NOT RUN | Сеть не отключалась; анализ исходников не заменяет трассировку |

## 5. Остальные пункты ТЗ и лабораторной

| Пункт / ID | Методика и ожидаемый результат | Факт | Статус / доказательство |
| --- | --- | --- | --- |
| 1-3: назначение, локальная работа | Сверить предметную область и сценарий импорта/очистки | Назначение совпадает; файлы обрабатываются локально | PASS для функционального сценария PUB02; автономность отдельно T12 |
| 4.1.3: формат, заголовки, триггеры, типы | Проверить CSV UTF-8, XLSX, пустые данные, Mean/Median, несовместимые типы | Исполнено на малых данных | PASS; T01-CSV/XLSX, EMPTY, T03-*, VAL01 |
| 4.2: сохранность результата | Превысить порог и изменить схему после успеха | Старый результат не заменён | PASS; T05, T08-UI |
| 4.2: ошибочная запись CSV | Ввести неверное число разделителей; отдельно malformed quotes | Ошибки разделителей обработаны; кавычки вне прогона | NOT RUN в полном объёме; T04 PASS для числа полей |
| 4.2: ошибка экспорта и повтор | Выбрать недоступный каталог, затем доступный | Ожидается сохранность результата | NOT RUN; не выполнен UI-сценарий |
| 4.3: права и данные | Создать БД в пользовательском каталоге; запретить запись на тестовом подключении | Обычная запись работает, read-only отвергнут с сообщением | PASS; DB01, DB05, DB06 |
| 4.3: безопасная отмена | Отменить при вычислении/ожидании/экспорте | Только заранее отменённый token проверен | NOT RUN в полном объёме; CANCEL PASS для pre-cancel |
| 4.4: конфигурация | Записать ОС, CPU, RAM и свободное место | Windows 11; i7-12650H; 16 потоков; 16088 МиБ | PASS; environment.json; тест разных экранов NOT RUN |
| 4.5: библиотеки | Сопоставить csproj/исходники с ТЗ | ScottPlot 5 отсутствует, график WPF | FAIL; K01; DataSanitizer.csproj, MainViewModel.cs |
| 4.6: упаковка | Проверить EXE, DLL, README, версию, дату и примеры в ZIP | Проверяется tools/package.py | PASS только после успешного Evidence/package-check.json |
| 4.7: рабочие файлы | Закрыть окно; отдельно проверить старт после аварии | Текущий файл удалён; стартовой очистки нет | FAIL для полного требования; TEMP-CLOSE PASS; K02 |
| 4.7: хранение/канал передачи | Согласовать канал и защиту архива от изменения | Контрольные суммы подготовлены; внешней передачи не было | NOT RUN для передачи; канал не согласован |
| 4.8: одна итерация | Сверить semaphore; нагрузить повторными событиями | processGate ограничивает обработку в одной VM | NOT RUN для гонок/очереди; анализ исходников |
| 5: документация | README, архитектура, руководство, методика и протокол; диаграммы | Документы в MD; схемы предыдущих работ встроены в MD | NOT RUN для формальной проверки полноты UML-комплекта преподавателем |
| 6: экономика | Не выдавать оценки за измерения | Расчёт прибыли не добавлялся | Описательная часть; отдельной приёмочной проверки нет |
| 7: этапы | Сохранить исходные материалы; выполнить тестирование и публикацию | ЛР7 сохранена; ЛР8 создана | PASS для создания комплекта; полная приёмка отдельно |
| 8: приёмка | Пройти все T01-T12 и передать комплект | Есть ограничения и непроведённые условия | NOT RUN в полном объёме; полное соответствие не заявлено |
| Доп. CRUD ЛР7 | Создать, изменить, прочитать, удалить; проверить UI отмены | Сервисный CRUD пройден; UI-отмена не выполнена | NOT RUN в полном UI-объёме; DB02-04 PASS |
| Доп. поиск ЛР7 | Совпадения, пустой результат, сброс | Интеграционно и частично в EXE пройден | PASS; SEARCH, PUB05 |
| Доп. анимации ЛР7 | Осмотреть появление панели, выбор правила и смену статуса | XAML содержит DoubleAnimation/ColorAnimation; покадрового теста нет | NOT RUN для визуального критерия |
| Повторный запуск с записью | Сохранить правило, полностью закрыть и снова открыть опубликованный EXE | Повторён только DbContext, не процесс | NOT RUN; DB02 не заменяет перезапуск EXE |
| Связи сущностей | Сверить модель с ТЗ | Одна сущность CleaningRules, FK отсутствуют; CRUD связанных сущностей не предусмотрен | Описание применимости, без исключения требований ТЗ |

## 6. Решение по приёмке

Устранены блокирующая ошибка миграции, потеря Int32-строки после статистической замены и неудаление текущего рабочего результата при закрытии. Выполнены сборка, публикация и запуск EXE. Полная приёмка не завершена: K01/K02 и NOT RUN требуют отдельных действий. Для зачёта нельзя заменять эти строки общим PASS.
