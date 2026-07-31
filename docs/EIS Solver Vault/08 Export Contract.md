# Контракт экспорта

Пакетный экспорт доступен через `Файл → Экспорт...`. Пользователь выбирает
состав данных и родительскую папку. Приложение создаёт новый каталог:

```text
EIS-Solver-export-YYYYMMDD-HHMMSS/
```

Если каталог с таким временем уже существует, к имени добавляется числовой
суффикс. Запись атомарная: сначала пакет полностью собирается во временной
папке в том же родительском каталоге, затем переименовывается. При ошибке
временная папка удаляется, незавершённый конечный пакет не остаётся.

## Выходные файлы

| Путь | Назначение |
|---|---|
| `summary.csv` | одна строка на каждый загруженный опыт |
| `workbook.xlsx` | общая книга Excel с пятью листами |
| `manifest.json` | версия, язык, выбор пользователя и список файлов пакета |
| `NNN_<имя>/source_<имя>` | неизменённая копия исходного файла |
| `NNN_<имя>/spectrum_and_fit.csv` | исходный спектр, fitted-кривая и относительный остаток |
| `NNN_<имя>/all_results.csv` | все попытки схем для опыта |
| `NNN_<имя>/best_parameters.csv` | параметры лучшей модели и локальные ошибки |
| `NNN_<имя>/parser_metadata.csv` | метаданные парсера и найденные колонки |
| `NNN_<имя>/kk_check.csv` | сводка Lin-KK для опыта |
| `NNN_<имя>/reliable_decision.json` | полный надёжный inference либо явное пустое решение |
| `NNN_<имя>/report.txt` | текстовый отчёт на выбранном языке интерфейса |
| `NNN_<имя>/nyquist.png` | график Найквиста |
| `NNN_<имя>/bode.png` | график Боде |
| `NNN_<имя>/residuals.png` | график остатков |
| `NNN_<имя>/kk_check.png` | реконструкция и ошибка Lin-KK |

Папка опыта всегда получает порядковый трёхзначный префикс. Имя очищается от
символов, запрещённых Windows, поэтому один и тот же пакет переносим между
macOS и Windows. Исходник получает префикс `source_`, чтобы файл с именем
`report.txt` не мог затереть созданный отчёт.

## Листы книги Excel

```mermaid
flowchart TD
    Export[XLSX workbook] --> Summary
    Export --> AllResults[All Results]
    Export --> BestParams[Best Parameters]
    Export --> ParserMetadata[Parser Metadata]
    Export --> KKCheck[KK Check]
```

## Стабильный состав данных

Названия колонок CSV/XLSX и листов книги остаются английскими и стабильными,
даже если интерфейс и текстовый отчёт русские.

Это позволяет безопасно читать пакет скриптами, не ломает шаблоны таблиц и
даёт будущим модулям Chem Suite стабильный контракт.

## Спектр и fitted-кривая

`spectrum_and_fit.csv` содержит частоту, действительную и мнимую части,
`-Im(Z)`, модуль и фазу исходного спектра. При наличии лучшей модели рядом
записываются те же компоненты предсказания и относительный комплексный
остаток. Если опыт ещё не подобран, fit-поля остаются пустыми.

## Manifest

`manifest.json` имеет формат `eis-solver-batch-export-v1` и хранит:

- версию приложения и локальное время создания;
- язык интерфейса;
- точный набор выбранных выходов;
- исходный путь, канал, fit-status и папку каждого опыта;
- список фактически созданных файлов внутри каждой папки.

## Состав сводной таблицы

One row per loaded file:

- file path and name;
- source format;
- selected channel;
- number of points;
- KK status and KK metrics;
- scale guesses;
- best circuit;
- fit error;
- AIC/BIC;
- status and flags.

## Состав таблицы всех результатов

One row per attempted circuit:

- circuit string;
- success/fail;
- status;
- fit error;
- AIC/BIC;
- parameter error;
- flags or error message.

## Состав таблицы лучших параметров

One row per best-fit parameter:

- parameter name;
- value;
- confidence;
- relative error percent.

## Состав таблицы проверки Крамерса—Кронига

One row per loaded file:

- status;
- success flag;
- RMSE percent;
- max error percent;
- Lin-KK `mu`;
- number of RC terms;
- flags;
- error message.
