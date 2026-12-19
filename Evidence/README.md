# Доказательства ЛР8

Дата: 16.12.2026. Здесь находятся только реальные результаты команд и испытаний. PASS ограничен описанными действиями.

| Файл | Что подтверждает |
| --- | --- |
| `LR8-assignment.txt` | Текст задания из локального PDF, извлечённый pypdf; не изменяет само задание |
| `source-before-LR8.zip` | Локальная резервная копия исходников до исправлений; не включается в передачу |
| `build-before.log` | Исходный отказ NU1100 из-за PackageSourceMapping |
| `build-restored.log` | Сборка после настройки NuGet |
| `build-final.log` | Итоговая Release-сборка |
| `tests-before.log`, `acceptance-before.json` | Первый фактический прогон с дефектами |
| `tests-after.log`, `acceptance-results.json` | Повторный прогон 35 тестов |
| `published-ui.log` | Проверки реального self-contained EXE, включая причину NOT RUN для PNG |
| `published-driver.log` | Вывод PowerShell-драйвера; кодировка консоли может отличаться, основной UTF-8 лог published-ui.log |
| `published-startup.png`, `published-main.png`, `published-chart.png` | Снимки настоящего опубликованного процесса через PrintWindow; просмотрены при подготовке работы |
| `wpf-main.png` | Рендер настоящего окна в интеграционном процессе, не снимок отдельного EXE |
| `export.csv` | Реальный CSV, полученный экспортом сервисом |
| `fixtures/sample.xlsx` | Небольшой синтетический XLSX для повторения теста |
| `publish.log`, `publish-manifest.json` | Публикация и состав папки с размерами/SHA-256 |
| `environment.json`, `dotnet-info.txt` | Среда испытаний |
| `source-scan.txt` | Поиск сетевых API и конфигурационных значений в исходниках; CancellationToken и XAML URI не являются секретами/сетевыми вызовами |
| `package-check.json` | Проверка ZIP, обязательных файлов и запрещённых путей |
| `document-check.json` | Проверка согласованности отчёта и матрицы |

Тестовые каталоги `test-data-*`, `published-data-*` и большие CSV остаются локальными и не входят в ZIP. В пакет попадает только небольшой XLSX из fixtures. Журналы тестовой БД можно открыть локально в соответствующем `test-data-*/Logs`. Проверка integrity_check зафиксирована в JSON тестов, отдельного снимка SQLite не подменяет.

Снимок гистограммы не является экспортом PNG. `published-export.png` не создан: проверка сохранения через диалог NOT RUN. Пустые заглушки вместо доказательств не создавались.
