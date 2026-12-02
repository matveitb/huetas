# Сторонние утилиты (git submodules)

Здесь только ссылки на публичные репозитории GitHub, их код в этот репозиторий не копируется.
Скачать содержимое:

```bash
git submodule update --init --depth 1
```

| Папка | Репозиторий | Назначение |
|---|---|---|
| med17-edc17/medc17-checksum-tool | ConnorHowell/medc17-checksum-tool | контрольные суммы MED17/EDC17 |
| med17-edc17/bosch-med17-block-reader | fanyi3315/bosch-med17-block-reader | разбор блоков дампа MED17 |
| med17-edc17/GlobalsFinder | EliasTuning/GlobalsFinder | поиск глобальных базовых регистров MED9/MED17 |
| med17-edc17/IDA-PRO---MED17-python-script | fknbrkn/IDA-PRO---MED17-python-script | скрипт IDA Pro для MED17 |
| med17-edc17/med17-CALLA-instrtuction-calculator | fknbrkn/med17-CALLA-instrtuction-calculator | генератор инструкции CALLA (TriCore) |
| med17-edc17/info_EDC17C84_checksum | AlekseyMamontov/info_EDC17C84_checksum | контрольные суммы EDC17C84 |
| med17-edc17/edc17cp42-checksum | 3globys-jpg/edc17cp42-checksum | контрольные суммы EDC17CP42 |
| maps-editors/openremap-core | v-arapidis/openremap-core | определение ЭБУ, поиск таблиц, сравнение файлов |
| maps-editors/ECU-Studio-AI | PCTestAdmin/ECU-Studio-AI | поиск таблиц без определения, экспорт XDF/A2L |
| maps-editors/ZedSuite | LeZed97/ZedSuite | редактор таблиц |
| maps-editors/LinOLS | 2CRPerformance/LinOLS | бесплатный аналог WinOLS |
| maps-editors/ols-parser | jinglinsen/ols-parser | парсер проектов WinOLS .ols |
| maps-editors/winols-mcp | NXT-Tronic/winols-mcp | MCP-сервер для Lua API WinOLS |
| maps-editors/a2l2xdf | bri3d/a2l2xdf | конвертер A2L → XDF |
| maps-editors/a2llib | ihedvall/a2llib | парсер A2L |
| maps-editors/a2lparser | mrom1/a2lparser | парсер A2L на Python |
| tricore/ghidra-tc1797 | christianobora/ghidra-tc1797 | процессор TC1797 для Ghidra |
| tricore/ghidra_tc1797 | markusheitz/ghidra_tc1797 | процессор TC1797 для Ghidra |
| tricore/TC1791_CAN_BSL | bri3d/TC1791_CAN_BSL | загрузчик BSL по CAN для TriCore |
| tricore/Simos18_SBOOT | bri3d/Simos18_SBOOT | загрузчик Simos18, документация и утилиты |

Код утилит не проверялся. Перед запуском прочитать исходники.
