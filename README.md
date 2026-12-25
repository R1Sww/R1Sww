<div align="center">

# Rispy

**Разработка приложений для Windows · C++20 · графика и системный код**

[![GitHub](https://img.shields.io/badge/GitHub-R1Sww-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/R1Sww)
[![HYLENT](https://img.shields.io/badge/проект-HYLENT%200.5.0-2ea043?style=flat-square&logo=windows&logoColor=white)](https://github.com/R1Sww/Hylent)
[![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D6?style=flat-square&logo=windows&logoColor=white)](#)

</div>

---

Привет! Я **Rispy** — разрабатываю проекты для Windows: от пользовательских утилит до системного и графического кода. Мне интересны производительность, аккуратные интерфейсы и надёжная работа с памятью и графикой.

## Сейчас в работе

### HYLENT 0.5.0

**Внешний компаньон для Counter-Strike 2 (out-of-process).** Отдельное приложение с собственным оверлеем **Direct2D + DirectComposition + Direct3D 11**, без инъекций в игру. Все записи проходят через guarded write-gate.

- 12-вкладочное матовое меню с рабочей прокруткой (клик/драг), бинды и профили; HYLENT слева; `ui_scale`, явные диапазоны и русские подписи
- ESP, радар, 3D-чамсы (quarter-res bloom, полупрозрачные одним проходом), glow и key overlay
- переписанный антисмок: блокировка `m_bSmokeEffectSpawned` в полёте, ownership и read-back
- объёмный дым (R=187, H=145), огонь `C_Inferno` с маской горения, ростом и затуханием (найдена и исправлена живая C_Inferno)
- единый симулятор гранат: helper, predict и lineups с гравитацией 0.4, силой броска, скоростью игрока и статическими коллизиями
- BVH-триггер по фактическому пересечению модели с прицелом + прострел стен по толщине/материалу; аимбот в центр головы; автонож с раздельными дистанциями ЛКМ/ПКМ; BHOP и другие функции движения
- 0.5.1: усилена безопасность recovery/process/reader; таблица оффсетов 118 полей, провенанс дампов
- 0.5.0: 12 вкладок, рабочая прокрутка, сплошной расширяющийся огонь молотова, заполненный смок без купола, стабильные лежащие предметы, кэш скиннинга и свежая view-матрица, BVH-триггер со стенами; новые live-проверки; QPC и idle-backoff

**Стек:** C++20 · Win32 · Direct2D · Direct3D 11 · DirectComposition · CMake · MSVC

[![Репозиторий](https://img.shields.io/badge/репозиторий-HYLENT-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/R1Sww/Hylent)
[![Релиз](https://img.shields.io/badge/релиз-v0.5.0-2ea043?style=flat-square)](https://github.com/R1Sww/Hylent/releases/tag/v0.5.0)

> Исходный код HYLENT приватен и открывается по приглашению. Используйте проект только на локальных серверах с ботами.

## Другие проекты

<table>
<tr>
<td width="50%" valign="top">

### V-Route

Windows-приложение для запуска выбранных программ через уже работающий локальный прокси. Поддерживает HTTP, HTTPS, SOCKS4 и SOCKS5, не меняет системный прокси и не устанавливает драйверы.

**Python · Windows**

[Открыть репозиторий](https://github.com/R1Sww/V-Route)

</td>
<td width="50%" valign="top">

### MSHelper

Портативный настольный помощник для работы с MasterSCADA: пользовательские настройки, история и статистика хранятся локально, установка Python не требуется.

**Python · Windows**

[Открыть репозиторий](https://github.com/R1Sww/MShelper)

</td>
</tr>
</table>

## Инструменты

`C++20` · `Python` · `Win32 API` · `Direct2D` · `Direct3D 11` · `DirectComposition` · `CMake` · `Git` · `PowerShell`
