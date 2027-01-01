# Privacy / Конфиденциальность

MVCleaner stores settings, exclusions, recovery records and activity history locally. They can contain private paths. Standard and MSI profiles use %LOCALAPPDATA%\CleanCore. Portable uses Data next to the EXE. Database backups stay in the profile. Separate recovery folders may remain on other volumes. Uninstalling the application preserves the profile.

No product telemetry. Optional update checks contact api.github.com for public repository and release metadata. GitHub receives normal connection information, including the network address. No account, hardware inventory or diagnostic report is sent. Automatic checks are off by default. Opening an external link hands it to your browser. External Windows tools, browsers and uninstallers have their own network and privacy settings.

Diagnostic reports are previewed locally. Review before sharing. They describe the build, platform, display, operation and available error code. Do not post raw logs, profile databases or CSV exports publicly.

Профиль, история, исключения и копии базы хранятся локально и могут содержать личные пути. При удалении MSI профиль сохраняется. Внешние корзины могут оставаться на других томах. Продуктовой телеметрии нет. По запросу или при включённой автопроверке GitHub получает обычный сетевой запрос, включая сетевой адрес. Сведения о ПК и отчёты в запрос не включаются. Внешние инструменты и сайты работают по собственным правилам. Перед передачей проверьте предпросмотр отчёта. Не публикуйте базы, пути, журналы и CSV.
Disk snapshots are opt-in. The local snapshots.db contains paths, file identities, sizes and timestamps. No file contents are copied. Use Disk usage → Where did my space go? → History and schedule to manage stored snapshots and disable scheduling. CSV reports may reveal paths.

Снимки создаются по запросу. В локальной базе snapshots.db хранятся пути, идентификаторы файлов, размеры и время снимков без содержимого файлов. Для управления снимками и расписанием откройте «Анализ дисков» → «Куда пропало место?» → «История и расписание». CSV может содержать личные пути.

The local slowdown check reads counters, process names and IDs, foreground window process ID, startup app metadata, power plan, SMART and selected Windows event records. The in-memory report is not saved or uploaded. It may show app and volume names. Review screenshots before sharing them.

Локальная диагностика замедлений читает счётчики, имена и идентификаторы процессов, идентификатор процесса активного окна, метаданные приложений автозагрузки, схему питания, SMART и отдельные события Windows. Отчёт остаётся в памяти, на диск не записывается и никуда не отправляется. Перед публикацией снимков экрана проверьте названия приложений и томов.

GameStudio stores local sensor readings, labels, frame intervals, selected CSV stream names and shader cache paths. Save backups include files, original paths and SHA-256 digests in the selected destination.

В GameStudio хранятся показатели датчиков, названия, интервалы кадров, выбранные имена потоков CSV и пути кешей. В выбранном каталоге копий сохраняются файлы, исходные пути и контрольные суммы SHA-256.
