# Amplify ETFs

One searchable catalog of Amplify ETFs. Sort, filter and compare the funds by return, yield and cost, pick several into a Watchlist and see which holdings repeat across them. Live at https://daggerok.github.io/Amplify/

<a id="toc"></a>

- [Contents](#english)
  - [How to use](#how-to-use)
  - [Features](#features)
  - [Getting started](#getting-started)
  - [License](#license)
  - [Data reference](#reference)
    - [Column types and filters](#column-filters)
    - [Updating the data](#updating-the-data)
      - [Data sources](#data-sources)
      - [Metrics and caveats](#metrics)
      - [Update controls](#update-controls)
      - [Examples](#examples)
    - [TypeScript and verification](#verification)
    - [Brands table](#brands-table)
    - [Sibling applications](#sibling-applications)
- [Оглавление](#russian)
  - [Как пользоваться](#kak-polzovatsya)
  - [Возможности](#vozmozhnosti)
  - [Запуск для разработки](#zapusk)
  - [Лицензия](#licenziya)
  - [Справочник по данным, на английском](#reference)
    - [Типы колонок и фильтры](#column-filters)
    - [Обновление данных](#updating-the-data)
      - [Источники данных](#data-sources)
      - [Метрики и оговорки](#metrics)
      - [Настройки обновления](#update-controls)
      - [Примеры](#examples)
    - [TypeScript и проверка](#verification)
    - [Таблица брендов](#brands-table)
    - [Соседние приложения](#sibling-applications)

---

<a id="english"></a>

<a id="how-to-use"></a>
## How to use

1. Open https://daggerok.github.io/Amplify/
2. Find funds with the search box or the filter row under the headers. A click on a header sorts by it, for example by `TR 1Y`, a second click turns the order around
3. Tick `Use` on the funds you want, the choice is remembered in this browser
4. Open the `Watchlist` tab: the holdings of the ticked funds are added up by security, and `# ETFs` says how many of the funds hold it
5. Open `Overview`, `Holdings`, `History` or `Distributions` for the fund you ticked last. A click on a ticker in the `ETFs` column of the Watchlist switches these tabs to that fund
6. Copy tickers or export the shown rows from the `☰` menu. The 📖 button opens the Guide with every column explained

[back to contents](#toc)

<a id="features"></a>
## Features

**Catalog**
- One row per Amplify ETF: NAV, net assets, expense ratio, dividend and SEC yield, payment frequency, place in the 52-week range, inception, number of holdings and history rows
- Returns: year to date, 1 year, 3, 5 and 10 years as a total (TR) and per year (CAGR), since inception, with the Return As Of date
- Sort by any column. The table starts with the largest Net Assets, an unavailable value is a dash and sorts last in both directions
- `Columns` menu to show or hide columns
- `Sticky #` keeps the rank of a fund when filters hide its neighbours
- `Asset classes` menu when the brand has more than one class
- A closed fund keeps its row with a `Closed` badge, the search finds it by the word `closed`

**Search and filters**
- Search by ticker, fund name, category, exchange, CUSIP or ISIN, on the other tabs by the rows of that tab. Every tab keeps its own search
- A click on the empty search box, or `/`, opens a hint with examples from the funds of this brand
- Filter row under the headers: AND, OR, NOT, ranges, dates, regex and empty-value rules, all listed in [Column types and filters](#column-filters)
- Column type badges with auto-detection, a click changes the type
- `Clear Filters`, a button above the table while something narrows it

**Watchlist and fund tabs**
- Tick `Use` fund by fund, or the switch on `All ETFs` for the whole catalog
- Watchlist adds up the holdings of the ticked funds, one row per security: `# ETFs`, `Weight Sum`, `Max Weight`
- Repeated holdings show the overlap: the more of your funds hold a stock, the more its rise helps and its fall hurts. The real effect also depends on the weight of the stock in each fund
- Funds whose holdings did not load are named with a `Retry` button, holdings older than 10 days are named with their date
- Overview, Holdings, History and Distributions of the chosen fund

**Export and tools**
- `Copy Tickers` copies the tickers of the shown rows
- `Export .csv` saves the shown rows of the open tab with all their columns
- `Export .txt` saves only the tickers of the shown rows, one per line in the shown order, each once. It is off on a table without a `Ticker` column
- `Upload / Drop N-PORT XML` reads the holdings of a fund from its SEC Form N-PORT-P file in the browser, until the page is reloaded
- `Blacklist` hides funds from the catalog and the selection
- `Clear` resets the chosen parts of the saved state, the theme stays
- Light, dark and auto theme
- 📖 Guide: how the page works and a reference of every column, with one search
- The selection, sort, filters, columns, blacklist and theme are kept only in this browser

**Data**
- A ready static feed in `api/amplify`, no server and no sign-in. The sources are in [Data sources](#data-sources)
- GitHub Actions updates it at least twice on every workday and once on Saturday, the hours are in [Update controls](#update-controls)
- The [ETFs hub](https://daggerok.github.io/ETFs/) shows the funds of all brands in one table from the same feeds

[back to contents](#toc)

<a id="getting-started"></a>
## Getting started

```bash
bunx degit daggerok/Amplify#main ./Amplify && cd Amplify
bun install
bun run serve                      # http://localhost:1234
bun test
bun run build                      # the static site into dist/
./scripts/update-data.ts -l 3      # update 3 funds as a test
./scripts/update-data.ts --help    # every control with its default
```

- Stack: Bun, Parcel, Tailwind CSS 4 and plain TypeScript, the app is `src/main.tsx`
- `bun run serve` and `bun run build` copy `api/` into `dist/api`. The committed feed is complete, the site works with no update run
- `bun run build-github-pages` builds for the `/Amplify/` public URL
- Data: `scripts/update-data.ts` writes `api/amplify`, the defaults are in `scripts/update-data.config.json`. More: [Updating the data](#updating-the-data)
- Tickers published from TradingView are left alone by the data runs on GitHub for 60 minutes, more: [Values from TradingView](https://github.com/daggerok/investments#tradingview)
- A pull request runs the tests and the build, a push to `main` and a finished data run publish the site to GitHub Pages

[back to contents](#toc)

<a id="license"></a>
## License

MIT, see [LICENSE](LICENSE)

Amplify ETFs™ and the fund names/tickers referenced here are trademarks of Amplify Investments LLC. This is an independent, unofficial tool; it is not affiliated with, endorsed by, or sponsored by Amplify ETFs. All data is reproduced from Amplify's own public website and data feed, with public SEC EDGAR filings and Yahoo Finance as fallbacks, for some tickers also from TradingView, for research purposes. All other trademarks, including index names, are the property of their respective owners. Nothing here is investment advice

[back to contents](#toc)

---

<a id="russian"></a>

Каталог ETF Amplify с поиском. Сортируй, фильтруй и сравнивай фонды по доходности, дивидендам и расходам, добавляй несколько в Watchlist и смотри, какие позиции в них повторяются. Открыто на https://daggerok.github.io/Amplify/ - интерфейс только на английском

<a id="kak-polzovatsya"></a>
## Как пользоваться

1. Открой https://daggerok.github.io/Amplify/
2. Найди фонды через строку поиска или строку фильтров под заголовками. Клик по заголовку сортирует по нему, например по `TR 1Y`, второй клик меняет порядок на обратный
3. Отметь `Use` у нужных фондов, выбор запоминается в этом браузере
4. Открой вкладку `Watchlist`: позиции отмеченных фондов сложены по бумагам, а `# ETFs` показывает, сколько из этих фондов держат бумагу
5. Открой `Overview`, `Holdings`, `History` или `Distributions` для фонда, отмеченного последним. Клик по тикеру в колонке `ETFs` на вкладке Watchlist переключает эти вкладки на тот фонд
6. Скопируй тикеры или выгрузи показанные строки через меню `☰`. Кнопка 📖 открывает Guide с объяснением каждой колонки

[к оглавлению](#toc)

<a id="vozmozhnosti"></a>
## Возможности

**Каталог**
- Одна строка на каждый ETF Amplify: NAV, активы фонда, коэффициент расходов, дивидендная доходность и SEC yield, частота выплат, место в диапазоне 52 недель, дата запуска, число позиций и строк истории
- Доходность: с начала года, за 1 год, за 3, 5 и 10 лет всего (TR) и в год (CAGR), с запуска фонда, с датой Return As Of
- Сортировка по любой колонке. Таблица начинается с самых больших Net Assets, недоступное значение показано прочерком и всегда стоит в конце
- Меню `Columns` для показа и скрытия колонок
- `Sticky #` сохраняет место фонда в списке, когда фильтры скрывают соседей
- Меню `Asset classes`, когда у бренда больше одного класса активов
- Закрытый фонд остаётся в таблице с меткой `Closed`, поиск находит его по слову `closed`

**Поиск и фильтры**
- Поиск по тикеру, названию фонда, категории, бирже, CUSIP или ISIN, на других вкладках по строкам этой вкладки. У каждой вкладки свой поиск
- Клик по пустой строке поиска или клавиша `/` открывает подсказку с примерами из фондов этого бренда
- Строка фильтров под заголовками: И, ИЛИ, НЕ, диапазоны, даты, регулярные выражения и правила для пустых значений, всё перечислено в разделе [Типы колонок и фильтры](#column-filters)
- Метки типов колонок с автоопределением, клик меняет тип
- `Clear Filters`, кнопка над таблицей, пока что-то её сужает

**Watchlist и вкладки фонда**
- Отмечай `Use` у отдельных фондов или включи переключатель на `All ETFs` для всего каталога
- Watchlist складывает позиции отмеченных фондов, одна строка на бумагу: `# ETFs`, `Weight Sum`, `Max Weight`
- Повторяющиеся позиции показывают пересечение: чем больше твоих фондов держат акцию, тем сильнее помогает её рост и вредит падение. Настоящий эффект зависит ещё и от веса акции в каждом фонде
- Фонды, чьи позиции не загрузились, названы рядом с кнопкой `Retry`, позиции старше 10 дней названы с их датой
- Overview, Holdings, History и Distributions выбранного фонда

**Экспорт и инструменты**
- `Copy Tickers` копирует тикеры показанных строк
- `Export .csv` сохраняет показанные строки открытой вкладки со всеми колонками
- `Export .txt` сохраняет только тикеры показанных строк, по одному в строке в показанном порядке, каждый один раз. Он выключен на таблице без колонки `Ticker`
- `Upload / Drop N-PORT XML` читает позиции фонда из его файла SEC Form N-PORT-P прямо в браузере, до перезагрузки страницы
- `Blacklist` скрывает фонды из каталога и из выбранных
- `Clear` сбрасывает выбранные части сохранённого состояния, тема остаётся
- Светлая, тёмная и автоматическая тема
- 📖 Guide: как работает страница и справочник по каждой колонке, с одним поиском
- Выбранные фонды, сортировка, фильтры, колонки, чёрный список и тема хранятся только в этом браузере

**Данные**
- Готовые статические данные в `api/amplify`, без сервера и без входа. Источники в разделе [Источники данных](#data-sources)
- GitHub Actions обновляет их не реже двух раз каждый рабочий день и один раз в субботу, часы в разделе [Настройки обновления](#update-controls)
- [Хаб ETFs](https://daggerok.github.io/ETFs/) показывает фонды всех брендов в одной таблице из тех же данных

[к оглавлению](#toc)

<a id="zapusk"></a>
## Запуск для разработки

```bash
bunx degit daggerok/Amplify#main ./Amplify && cd Amplify
bun install
bun run serve                      # http://localhost:1234
bun test
bun run build                      # статический сайт в dist/
./scripts/update-data.ts -l 3      # обновить 3 фонда для проверки
./scripts/update-data.ts --help    # все настройки со значениями по умолчанию
```

- Стек: Bun, Parcel, Tailwind CSS 4 и обычный TypeScript, приложение в `src/main.tsx`
- `bun run serve` и `bun run build` копируют `api/` в `dist/api`. Данные в репозитории полные, сайт работает без запуска обновления
- `bun run build-github-pages` собирает сайт для публичного адреса `/Amplify/`
- Данные: `scripts/update-data.ts` пишет `api/amplify`, значения по умолчанию в `scripts/update-data.config.json`. Подробнее: [Обновление данных](#updating-the-data)
- Тикеры, опубликованные из TradingView, обновления на GitHub не трогают 60 минут, подробнее: [Значения из TradingView](https://github.com/daggerok/investments#tradingview)
- Pull request запускает тесты и сборку, push в `main` и завершённое обновление данных публикуют сайт на GitHub Pages

[к оглавлению](#toc)

<a id="licenziya"></a>
## Лицензия

MIT, см. [LICENSE](LICENSE)

Amplify ETFs™ и упомянутые здесь названия и тикеры фондов - товарные знаки Amplify Investments LLC. Это независимый неофициальный инструмент без связи, одобрения или спонсорства со стороны Amplify ETFs. Все данные взяты из собственного открытого сайта и потока данных Amplify, с открытыми отчётами SEC EDGAR и Yahoo Finance как запасными источниками, для некоторых тикеров также из TradingView, в исследовательских целях. Все остальные товарные знаки, включая названия индексов, принадлежат их владельцам. Здесь нет инвестиционных рекомендаций

[к оглавлению](#toc)

---

<a id="reference"></a>

Data reference: filters, sources, metrics and controls, in English only

<a id="column-filters"></a>
## Column types and filters

Every column of the ETF catalog and of the Watchlist, Holdings, History and Distributions tabs has a type: text (`ABC`), number (`123`), percentage (`%`), money (`$`), date (`D`), date and time (`DT`) or time of day (`T`). The type is detected from the texts the column shows (80% of the filled cells must agree, otherwise text) and is written in the badge next to the column title: click it to cycle the type, Shift+click to return to auto-detection. Dates are read as `2024-06-15`, `6/15/2024`, `15.06.2024`, `Jun 15, 2024` or `15-Jun-2024`, date and time as `2024-06-15T09:30:00Z` or `2024-06-15 09:30`, time as `09:30`, `16:00:00` or `9:30 PM`

A row of filter inputs sits under the column headers (the `Filters` button hides it; `Clear Filters`, a button above the table while something narrows it, empties these filters and the search). Filters of different columns are combined with AND, the search box applies on top, and Copy Tickers and the exports use the filtered rows. Filters and type overrides are remembered in the browser. `Sticky #` (next to `Filters`, off by default, remembered in the browser) numbers the rows by their rank in the table sorted by the current column before the column filters, so a filtered fund keeps its rank and the numbers keep gaps; the sort, the search and the category and blacklist choices rank again. The catalog starts sorted by Net Assets, largest first, unavailable values sort last in both directions, and every export starts with the `#` column. The action buttons (Copy Tickers, Upload / Drop N-PORT XML, Export .csv, Export .txt, Clear, Blacklist) sit in the `☰ Actions` menu at the right end of the toolbar: `Enter`, `Space` or the down arrow opens it, the arrows move between the items, `Esc` or a click outside closes it. The 📖 button right before ☰ opens the Guide: how the page works and a reference of every column with its type badge and header tooltip, found by one search; ✕, `Esc` or a click on the dim page closes it. The red `Clear` item opens a dialog that lists what can be reset (the selection, searches, sort order, open tab, shown asset classes, shown columns, column filters and types, `Filters` on or off, `Sticky #`, remembered table views and the blacklist), all ticked the first time and afterwards as they were left at the last OK; `Enter` confirms, `Esc` or a click outside cancels, the theme is always kept, so the page looks like a first visit (also after a reload)

Inside one filter: a space means AND, a comma means OR, a leading `!` means NOT, `?` matches an empty or unavailable value and `!?` a value that is there; a value that is unavailable matches only `?` and negated conditions. An unquoted space ends the value, so quote values that contain one (`>="2024-06-15 09:30"`)

| Type | Examples |
| --- | --- |
| Text | `bank` contains, `"two words"`, `!bank`, `=exact`, `^starts`, `ends$`, `/regex/`, `tech, health` |
| Number, percentage, money | `>10`, `>=10 <50`, `=22` (matches what rounds to 22), `!=22`, `10..50`, `..50`, `10..`, `>1B` and `K` `M` `B` `T` suffixes, an optional `$` or `%` |
| Date, date and time | `>2024-06-01`, `2024` (the whole year), `2024-06` (the whole month), `2024-01..2024-06`, `today`, `yesterday`, `-7d..` (the last 7 days), `+2w`, `-3m`, `-1y` |
| Time | `>09:30`, `09:30..16:00`, `=12:00` (the whole minute) |

The `Columns` menu next to `Filters` lists every column of the ETF table from the first to the last, all of them shown by default, with a search box and the `All`, `Clear`, `Toggle` and `Reset` buttons. `Use` and `Ticker` are listed but locked. Hiding a column only removes it from the table: the filters, the sorting, the exports and Copy Tickers still use it. The choice is remembered in the browser (localStorage, never the data) and the menu is shown on the ETF catalog only

When the brand has more than one asset class, they are one `Asset classes` multi-select next to the `All ETFs` pill: every class is selected by default (= all ETFs), `Only` or unchecking narrows the table, and the `All ETFs` pill is lit only while nothing narrows it (all or none of the classes checked); clicking the pill clears the selection. The choice is remembered in the browser (localStorage, never the data)

[back to contents](#toc)

<a id="updating-the-data"></a>
## Updating the static Amplify data

```bash
bun install --frozen-lockfile
./scripts/update-data.ts
```

Defaults for every control live in `scripts/update-data.config.json` (flat object, all values strings). Run `./scripts/update-data.ts -h` (or `--help`) to print every control with usage examples. Environment variables override the file (an explicitly set variable wins even when empty and clears the control), and an `AMPLIFY_` prefixed name wins over the plain one.

The **Update Amplify ETF data** GitHub Actions workflow runs on its schedule, see [Update controls](#update-controls), and on demand. Precedence: file defaults < `advanced` JSON < nonblank inputs < protected Actions variable/env. A blank input inherits the file value, and `advanced` accepts any control from the table below as a JSON object of scalars. The workflow and the CLI share the same `resolveControls` function, and the output is always `api/amplify`: `index.json` (catalog, counts, per-fund metrics), `funds/<TICKER>/meta.json` and the paginated `funds/<TICKER>/holdings/NNN.json` and `funds/<TICKER>/history/NNN.json` pages, the same layout as every sibling feed. A fund that is not refreshed keeps its published files; a full unfiltered pass also removes funds the provider no longer lists at all (see Metrics and caveats). All supplied filters use **AND** logic

<a id="data-sources"></a>
### Data sources

The app reads the static feed `./api/amplify`, built from: Amplify's public Firestore data feed for the catalog, holdings, NAV, yields and official performance, with SEC EDGAR N-PORT-P as a holdings fallback and Yahoo Finance daily prices/history/dividends

| Block | Source |
| --- | --- |
| Catalog (active Amplify ETFs) | Firestore project `amplify-etfs-data-feed` (`fund_category` collection) behind <https://amplifyetfs.com/> |
| Fund facts, daily NAV, market price, net assets, premium/discount, yields, month-end/quarter-end NAV returns | Per-fund Firestore documents of the same project (`fund_metadata`, `daily`, `yields`, `performance_monthly`, `performance_quarterly`) |
| Holdings per fund | The latest Firestore `holdings` document; SEC EDGAR Form N-PORT-P when Firestore has none (`EDGAR_FALLBACK`): the registrant comes from the SEC fund ticker table (the filing must name the fund's own series) or, for a fund missing there, from the EDGAR full-text search (the series name must equal the fund name exactly); the newest report period is read first from the trust's own EDGAR folder and used only when strictly newer than the published holdings; the previously published sheet as the last resort |
| Daily history, dividends | Yahoo Finance chart prices, adjusted closes and dividend events (`SKIP_YAHOO`, `HISTORY_RANGE`) |
| Previously published data | `api/amplify`, merged with fresh history; a fund whose source fails is kept exactly as published |

The Firestore `distributions` and `history` collections answer `403 Missing or insufficient permissions` to the public key, so distributions come from Yahoo dividend events (the Firestore rows would win for the same ex-date if access ever opens) and the price history comes from Yahoo. International partner funds listed by Amplify (K-DIVO, K-QDVO, HK-BLOK) publish only net assets in Firestore and have no Yahoo or SEC data, so their holdings, history, prices and returns stay empty; they carry `status: "aum-only"` and a Yahoo "symbol not found" is treated as an honest absence, not a failure.

<a id="metrics"></a>
### Metrics and caveats

- Each fund carries a derived `metrics` object in `index.json` that powers the catalog columns: `ytd`, `tr1y`, `cagr3y`/`cagr5y`/`cagr10y`, `tr3y`/`tr5y`/`tr10y` as `(1 + CAGR)^n - 1`, `siAnn`, `secYield` and `dividendYield`, plus the mandatory `returnsBasis` (non-empty text, same as `returns.derivedFrom`: official NAV or Yahoo derived) and `performanceAsOf` (ISO date the returns are as of: the official table date, or the last Yahoo close for Yahoo-derived returns, never the NAV date; `null` only when unknown), both always last in the object
- Returns are the official Amplify NAV month-end/quarter-end figures (YTD and 1Y are period returns, 3Y, 5Y, 10Y and since inception are annualized); only missing metrics are derived from Yahoo adjusted closes at the same reporting date and the `derivedFrom` label says which basis applies. A range-limited `HISTORY_RANGE` never produces a since-inception figure
- The history series is Yahoo daily market price (close and adjusted close), not official NAV
- `dividendYield` is the trailing distribution yield published by Amplify (a published `0.00%` stays an official zero: AHBM, AWAY, BNAV, CNBS, ROBX, STBQ, TKNQ, XQBT and XWNG publish exactly that); when Amplify publishes none it is the trailing 12 months of Yahoo distributions over the market price, `null` with under 12 months of history. `secYield` is the published 30-day SEC yield
- `dividendYieldBasis` (in `metrics`, right after `dividendYieldText`) is a short code for the definition behind `dividendYield`, `null` exactly when `dividendYield` is `null`; the code always travels with the yield it describes, and rows retained from earlier runs get it from the published `yields.dividendYieldKind`:

  | Code | Amplify meaning |
  | --- | --- |
  | `official-trailing-12m` | the trailing distribution yield published by Amplify (Firestore `yields`), including a published `0.00%` |
  | `computed-trailing-12m` | trailing 12 months of Yahoo distributions over the market price (Amplify publishes none) |
  | `indicated` | only for a retained row whose published kind text is not recognized; the updater itself does not estimate |
  | `official-distribution-rate`, `official-other` | allowed by the shared standard, not used by Amplify |

- `PERFORMANCE_*` filters compare YTD and 1Y returns and the 3Y, 5Y and 10Y annualized (CAGR) values; `TOTAL_RETURN_*` filters compare YTD and 1Y as published and 3Y, 5Y and 10Y as `(1 + CAGR)^n - 1`
- Swing metrics (shared `swing` block, the formulas of the Stocks feed) from the split-adjusted, not dividend-adjusted daily `Close` column of the published history, with the last close as the price; `null` (never `0`) when the history is too short:
  - `pctFrom52wHigh` - last close against the highest close of the last 52 weeks, in percent
  - `athPrice`, `athDate`, `athBasis` - highest close of the whole history, its date and the history it covers (`daily closes since <first date>`)
  - `pctFromAth` - last close against `athPrice`, in percent
  - `volatility1y` - annualized volatility of the last 252 daily log returns, in percent (needs 253 closes)
  - `sigmaFromMean60d` - distance of the last close from the mean of the last 60 closes, in sample standard deviations
  - `high60d`, `low60d` - highest and lowest of the last 60 closes
- Dividend metrics (shared `dividends` block, the formulas of the Stocks feed) from the Yahoo Finance dividend events of the daily chart since listing (split adjusted; the published distribution table is not), one request per fund the run updates; a failed or truncated chart keeps the published values; `null` (never `0`) when unknown:
  - `dividendRate` - the last N regular distributions (N 52, 12, 4, 2, 1 by `payFrequency`) counted back from the newest while it is within 1.5 periods of the last bar, else the regular ones of the last 12 calendar months; a special distribution (more than 3 times the usual one) is left out, a cut of a quarterly or slower payer counts at its new level
  - `dividendGrowth`, `dividendGrowth3y`, `dividendGrowth5y` - last complete calendar year against 1, 3, 5 years earlier (3 and 5 as a yearly rate), the listing year is never a base
  - `dividendStreak` - complete calendar years in a row with a higher sum
  - `dividendCut10y` - `true` when a year of the last 10 paid more than 20% less than its base year and the next year did not come back
  - `paymentsPerYear` - the regular distributions summed in `dividendRate`
  - `payFrequency` - `weekly`, `monthly`, `quarterly`, `semiannual`, `annual` or `irregular` from the calendar months of the distributions with ex-dates in the last 12 months; `null` for a fund under a year old that is not visibly monthly
- Benchmark metrics (shared `benchmark` block) against SPY and QQQ from the same Yahoo daily chart (`close` for price metrics, `adjclose` for total-return metrics), read from the same Yahoo request as the dividend metrics, plus one SPY and one QQQ chart per run; horizons start on the calendar date 1, 3, 5 or 10 years before the last bar; a failed or incomplete chart keeps the published values; `null` (never `0`) for a fund younger than the horizon:
  - `perf1y`, `perf3y`, `perf5y`, `perf10y`, `perfSi` - price return over the horizon and since listing (split adjusted, dividends not included), in percent
  - `maxDrawdown1y`, `maxDrawdown3y`, `maxDrawdown5y`, `maxDrawdown10y` - deepest fall from a running peak of the adjusted close, in percent
  - `vsSpy1y` ... `vsSpy10y`, `vsQqq1y` ... `vsQqq10y` - total-return CAGR minus the benchmark's over the same dates, in percentage points a year
  - `beta1ySpy`, `corr1ySpy`, `beta1yQqq`, `corr1yQqq` - beta and correlation of the last 252 daily log returns against the benchmark
  - `upCapture3ySpy`, `downCapture3ySpy`, `upCapture3yQqq`, `downCapture3yQqq` - upside and downside capture over the last 36 complete months, in percent
  - `relStrength3mSpy`, `relStrength3mQqq` - 3-month price return minus the benchmark's, in percentage points
  - `stressReturnSpy`, `stressBasisSpy`, `stressReturnQqq`, `stressBasisQqq` - total return during the benchmark's latest fall of 10% or more in the last 5 years, and that episode (`SPY -19% 2025-02-19 to 2025-04-08`)
  - `benchmarkAsOf` - last date the fund and SPY (else QQQ) have in common
- Price ranges (shared `price-ranges` block, the rules of the Stocks feed and of the workspace pattern `price-ranges-feed`) in `api/amplify/ranges.json`, not in `index.json`: per fund the lowest and highest daily close (split adjusted, not dividend adjusted) of nine windows `1W`, `1M`, `1Q`, `6M`, `1Y`, `2Y`, `3Y`, `5Y`, `10Y`, with the last close (`close`, `asOf`) and the first one (`since`), one fund per line. Read from the same Yahoo request as the dividend metrics (no extra request). A window starts 7 days (1W) or 1 to 120 calendar months before the last close and includes that day; a window the fund is too young for is `null` in `low` and `high` (never a range since listing). A failed or truncated chart keeps the published entry, a fund without data has none, `generatedAt` moves only when a range moved
- Candles (shared `candles` block, the rules of the Stocks feed and of the workspace pattern `candles-feed`) in `api/amplify/candles.json`, not in `index.json`: per fund the last three candles (the one before the previous, the previous, the current) of `D`, `W`, `M`, `Q`, `Y` by daily closes (split adjusted, not dividend adjusted; a candle is `[start, low, high, close]`, a week starts on Monday, `null` for a period without bars) and the highest close before the previous and before the current month (`ath`), with the last close (`close`, `asOf`) and the first one (`since`), one fund per line. Read from the same Yahoo request as the dividend metrics (no extra request). A failed or truncated chart keeps the published entry, a fund without data has none, `generatedAt` moves only when a candle moved
- `AUM` compares against the latest daily net assets; the `nano`, `micro`, `small`, `mid` and `large` presets use upper bounds that are exclusive; `TER` compares the published expense ratio in %. Amplify publishes a single figure: it is the net ratio (`terValue`, `expenseRatio.net`), and `terGrossValue` / `expenseRatio.gross` stay `null` because no gross figure is published
- A configured filter skips funds that do not publish the metric: unavailable is never treated as 0, and no value is ever invented as zero (missing weights, market values and prices stay empty or `null`; in an N-PORT sheet a missing weight, market value or share count is an empty cell)
- A fund younger than one year (calendar anniversary of its inception, inclusive) publishes no 1-year or since-inception return, and no 3, 5 or 10-year one before those anniversaries, official or derived; an unknown inception date keeps the values. The percent figures are published as percent: nothing is rescaled (`0.5` means 0.5%)
- Dates are read as plain calendar text (ISO, U.S. `MM/DD/YYYY` and month-name dates), never through the local time zone, so local runs match CI
- Holdings tickers: Firestore qualifies a non-U.S. listing with its exchange (`BHP AU`) and keeps a bare symbol for a U.S. listing; cash, currency and Treasury lines (`holding_type` cash, cash_fx or treasury, or a `CASHPEN` style identifier) publish Ticker `-`, so a currency code never lands on a U.S. symbol in the Watchlist (PEN is Penumbra, NOK the Nokia ADR)
- **Fund-level consistency:** a fund is either fully updated or fully kept as published. If any source of a fund fails (Firestore document, Yahoo, SEC; HTTP errors and timeouts, not "document not found") the fund's files and index row stay byte-for-byte as published (`kept` in the run output), and a fund that was never published is not published half-way. The workflow commits after a partial run, which is safe because no fund is ever half-updated. An honest empty answer (missing document, empty collection, no performance table) is a `null`, never a reason to copy an old value, and the returns, `returnsBasis` and `performanceAsOf` always belong together
- **Status:** each row and `meta.json` carry `status`: `active`, `pre-launch` (placeholder or future-dated daily document, e.g. CPU: NAV, price, net assets and a future inception date are not published, the expected date is kept as `inception.expectedInceptionDate`), `delisted` (`DelistDate` reached, e.g. SMAP: values are the last official ones) or `aum-only`
- A SEC N-PORT filing replaces published holdings only when its report date is strictly newer (undated published holdings are kept). Its sheet has exactly the published columns (the `SEDOL` column holds the position's SEDOL when the filing gives one, else `-`); identifiers are the position's own (a derivative never takes its reference security's CUSIP or ticker), and a ticker is set only for a U.S. equity traded in USD and never on two different securities; SEC requests share one paced gate (at least 150 ms between starts) and a 403 or 429 from SEC is retried; every request has a 45 s timeout that also covers the body
- **Exit code and deadline:** non-zero when any fund fails or when every examined fund was kept because a source failed. The run stops taking new funds after 25 minutes (workflow limit: 30) and still writes the index; the cursor does not move then
- `NEW FUNDS: A, B` is printed (and added to the Actions step summary) when a fund is published for the first time, also when its first read failed and a later run succeeds; `NEW FUNDS (not published yet): C` names new catalog funds whose first read failed. A catalog-only row (`dataFile: null`) of a ticker the active catalog no longer lists is dropped. `DROPPED FUNDS: A` is printed and added to the summary as well
- With no filters the full active catalog is refreshed. Funds the provider still lists but marks inactive or with category `Unknown` are not refreshed and not removed; only funds absent from `fund_category` are purged, at most max(3, 10% of the published funds) per run (a larger drop is refused and reported)
- With no filters the full active catalog is rebuilt

<a id="update-controls"></a>
### Update controls

| Control | Default | Meaning |
| --- | --: | --- |
| `MAX_FETCHES` | `0` | `0` means all selected funds and removes the cursor; a positive value is a resumable batch: N funds that pass the filters, in ticker order after the cursor (`api/amplify/update-state.json`), wrapping around; the cursor does not move when the batch has failures. A `TICKERS` run never reads, moves or deletes it |
| `REQUEST_SLEEP` | `0` | Minimum seconds between request starts of each worker lane (N workers give about N times the throughput), retries included |
| `CONCURRENCY` | `6` | Funds fetched in parallel, one request in flight per worker for Firestore, Yahoo and SEC alike, so peak in-flight requests equal CONCURRENCY (legacy alias `AMPLIFY_DATA_CONCURRENCY`) |
| `TICKERS` | all | Space-, comma- or semicolon-separated ticker allowlist, e.g. `DIVO IDVO SILJ BLOK`; an entry that is neither in the active catalog nor a published fund is an error before any fund request (nothing is written); a published fund that is not active (closed, inactive) is not fetched and keeps its data |
| `CATEGORY` | all | Fund categories to include, comma-separated (`Income`, `Thematic`, `Core`, `International`) |
| `AUM` | `:` | Net Assets range `min:max`. Each bound may be a USD amount or `K`/`M`/`B`/`T`, or one of `nano`, `micro`, `small`, `mid`, `large` |
| `TER` | `:` | Net expense-ratio range in % (Amplify publishes a single ratio) |
| `DIVIDEND_YIELD` | `:` | Trailing distribution yield range in %; funds without one are excluded |
| `SEC_YIELD` | `:` | 30-day SEC yield range in % |
| `HOLDINGS_PAGE_SIZE` | `250` | Holdings rows per JSON page |
| `HISTORY_PAGE_SIZE` | `1000` | Daily history rows per JSON page (alias `HISTORICAL_PAGE_SIZE`) |
| `MAX_RETRIES` | `2` | Retries (at least 1) for network errors, timeouts, HTTP 429 and 5xx (SEC: also 403); other 4xx fail immediately |
| `HISTORY_RANGE` | `max` | Yahoo daily history range: `max` or `Ny` (for example `5y`), sent as explicit `period1`/`period2`; a window keeps the older published history (its adjusted closes rescaled by the overlapping days), and a window that does not join it keeps the fund as published |
| `SEC_UA` | the line of `~/.config/daggerok/sec-ua` | SEC User-Agent with your contact (`<your name> <your email>`); SEC policy requires automated tools to declare one. Never in a repo file. Order: the environment variable `SEC_UA` (your shell; in the workflow the repository secret `SEC_UA`, masked, passed only to the updater step, never a workflow input), else the one line of `~/.config/daggerok/sec-ua` (outside every repo: the first run of `investments/scripts/update-data.sh` asks for it once and saves it there), else blank: no request reaches SEC EDGAR, the EDGAR fallback is skipped with one `[ notice    ]` line and the published data is kept. Redacted in logs |
| `SKIP_YAHOO` | `false` | Skip Yahoo history and dividends; retain published data |
| `EDGAR_FALLBACK` | `true` | SEC N-PORT-P holdings fallback for funds without Firestore holdings |
| `PERFORMANCE_YTD` / `_1Y` / `_3Y` / `_5Y` / `_10Y` | `:` | Return range in % per period (3Y, 5Y and 10Y are annualized); the colon is required |
| `TOTAL_RETURN_YTD` / `_1Y` / `_3Y` / `_5Y` / `_10Y` | `:` | Cumulative total-return range in % per period; the colon is required |
| `VERBOSE` | `false` | Print per-fund retry and fallback notices (`1`, `true`, `yes`, `y`, `on` enable it) |
| `USE_SYSTEM_CA` | `auto` | TLS trust store: `auto` restarts the updater once with Bun's `--use-system-ca` when a request fails with an untrusted-certificate error; `true` always uses the system CA store; `false` never restarts. Not an individual workflow input: use `advanced`, the config file or the CLI environment. |

`TICKERS` combines with the other filters using AND logic; it does not override them. A fund filtered out keeps its published files, so a filtered run never shrinks the feed. A blank (whitespace-only) workflow input inherits the file value. `EDGAR_FALLBACK`, `SEC_UA` and `VERBOSE` are reached in the workflow through `advanced` (the workflow has 24 individual inputs plus `advanced`).

The data commit of the workflow (and of `investments/scripts/update-data.sh`) is the shared `scripts/data-commit.ts`: a run whose values did not change commits nothing (our own `generatedAt`-like stamps are ignored, issuer dates such as `asOf` are data), every data commit is `chore(data): update data`, and 10 or more data commits in a row at the tip of `main` become one commit (`--force-with-lease`, the files stay the same and no other commit is rewritten; repository variable `SQUASH_AFTER`, `0` = never).

The data schedule of the workflow: it starts every workday at 8:06, 12:11, 16:21 and 22:11, and on Saturday at 8:06 New York time, minutes computed for this repo from measured run times so that the data apps sharing a source start one after another instead of all at once. `scripts/slot-guard.ts` lets one successful run serve a slot (from one planned start to the next, read from the workflow's own cron lines): a late or second automatic start (the schedule, or a dispatch with `advanced` `{"starter":"..."}`) ends green in seconds, a manual run always runs.

<a id="examples"></a>
### Examples

```bash
./scripts/update-data.ts -l 3   # for tests: 3 funds, same as MAX_FETCHES=3
TICKERS="DIVO IDVO SILJ BLOK" ./scripts/update-data.ts
SKIP_YAHOO=true HISTORY_RANGE=5y ./scripts/update-data.ts
MAX_FETCHES=3 REQUEST_SLEEP=0.5 MAX_RETRIES=1 ./scripts/update-data.ts
AUM="mid:" TER=":0.75" DIVIDEND_YIELD="4:" ./scripts/update-data.ts
TOTAL_RETURN_1Y="15:" ./scripts/update-data.ts
```

[back to contents](#toc)

<a id="verification"></a>
## TypeScript and verification

The browser app lives in `src/`: `index.html` is the markup, `index.css` Tailwind CSS 4 with the component styles, `main.tsx` the TypeScript app. Parcel bundles them into `dist/`. Bun runs TypeScript out of the box, so there is no `tsconfig.json` and no `typescript` package, and none is added. `.github/workflows/github-pages.yml` deploys `dist/` to GitHub Pages

Verification before every publish:

```bash
bun install --frozen-lockfile
bun test
bun build --target=bun scripts/update-data.ts --outfile=/dev/null
git diff --check
```

`bun test` runs `scripts/update-data.test.ts`, small samples inside the file, and checks that the config file has exactly the controls of the updater. It does not check types

[back to contents](#toc)

<a id="brands-table"></a>
## Brands table

| Brand | Where to get the data |
| --- | --- |
| **AAM** | [aamlive.com](https://www.aamlive.com/ETF) \| [AAM](https://daggerok.github.io/AAM/) |
| **abrdn (Aberdeen)** | [aberdeeninvestments.com](https://www.aberdeeninvestments.com/en-us/investor/funds/etfs) \| [aberdeen](https://daggerok.github.io/aberdeen/) |
| **Amplify** | [amplifyetfs.com](https://amplifyetfs.com/) \| [Amplify](https://daggerok.github.io/Amplify/) |
| **ARK Invest** | [ark-funds.com](https://www.ark-funds.com/our-etfs/) \| [ARK](https://daggerok.github.io/ARK/) |
| **Capital Group** | [capitalgroup.com](https://www.capitalgroup.com/advisor/investments/exchange-traded-funds.html) \| [Capital-Group](https://daggerok.github.io/Capital-Group/) |
| **Fidelity** | [fidelity.com](https://www.fidelity.com/etfs) \| [Fidelity](https://daggerok.github.io/Fidelity/) |
| **First Trust** | [ftportfolios.com](https://www.ftportfolios.com/Retail/etf/etflist.aspx) \| [First-Trust](https://daggerok.github.io/First-Trust/) |
| **Franklin Templeton** | [franklintempleton.com](https://www.franklintempleton.com/investments/options/exchange-traded-funds) \| [Franklin](https://daggerok.github.io/Franklin/) |
| **Global X** | [globalxetfs.com/explore](https://www.globalxetfs.com/explore) \| [Global-X](https://daggerok.github.io/Global-X/) |
| **Goldman Sachs** | [am.gs.com](https://am.gs.com/en-us/individual/funds?locale=en-us&audience=individual&sf=funds&filters=funds%7CETF&limit=100) \| [Goldman-Sachs](https://daggerok.github.io/Goldman-Sachs/) |
| **Invesco** | [invesco.com](https://www.invesco.com/us/en/financial-products/etfs.html) \| [Invesco](https://daggerok.github.io/Invesco/) |
| **iShares** | [ishares.com](https://www.ishares.com/) \| [iShares](https://daggerok.github.io/iShares/) |
| **JPMorgan** | [am.jpmorgan.com](https://am.jpmorgan.com/us/en/asset-management/adv/products/fund-explorer/etf) \| [JPMorgan](https://daggerok.github.io/JPMorgan/) |
| **NEOS** | [neosfunds.com](https://neosfunds.com/#explore-etfs) \| [Neos](https://daggerok.github.io/Neos/) |
| **Northern Trust** | [etfs.ntam.northerntrust.com](https://etfs.ntam.northerntrust.com/us/en/individual/funds) \| [Northern-Trust](https://daggerok.github.io/Northern-Trust/) |
| **Pacer ETFs** | [paceretfs.com](https://www.paceretfs.com/products/) \| [Pacer](https://daggerok.github.io/Pacer/) |
| **Parametric** | [eatonvance.com](https://www.eatonvance.com/products/etfs.html) \| [Parametric](https://daggerok.github.io/Parametric/) |
| **ProShares** | [proshares.com](https://www.proshares.com/our-etfs/find-proshares-etfs) \| [ProShares](https://daggerok.github.io/ProShares/) |
| **Schwab** | [schwabassetmanagement.com](https://www.schwabassetmanagement.com/products) \| [Schwab](https://daggerok.github.io/Schwab/) |
| **SP Funds** | [sp-funds.com](https://www.sp-funds.com/) \| [SP-Funds](https://daggerok.github.io/SP-Funds/) |
| **SPDR** | [ssga.com](https://www.ssga.com/us/en/intermediary/etfs/fund-finder) \| [SPDR](https://daggerok.github.io/SPDR/) |
| **Sprott ETFs** | [sprottetfs.com](https://sprottetfs.com/) \| [Sprott](https://daggerok.github.io/Sprott/) |
| **Tema ETFs** | [temaetfs.com](https://temaetfs.com/funds) \| [Tema](https://daggerok.github.io/Tema/) |
| **Themes ETFs** | [themesetfs.com/etfs](https://themesetfs.com/etfs) \| [Themes](https://daggerok.github.io/Themes/) |
| **VanEck** | [vaneck.com](https://www.vaneck.com/us/en/etf-mutual-fund-finder/) \| [VanEck](https://daggerok.github.io/VanEck/) |
| **Vanguard** | [investor.vanguard.com](https://investor.vanguard.com/etf/list) \| [Vanguard](https://daggerok.github.io/Vanguard/) |
| **VictoryShares** | [vcm.com VictoryShares ETFs](https://www.vcm.com/products/victoryshares-etfs/victoryshares-etfs-list) \| [VictoryShares](https://daggerok.github.io/VictoryShares/) |
| **WisdomTree** | [wisdomtree.com](https://www.wisdomtree.com/investments) \| [WisdomTree](https://daggerok.github.io/WisdomTree/) |
| **Xtrackers** | [etf.dws.com](https://etf.dws.com/en-us/etf-products/) \| [Xtrackers](https://daggerok.github.io/Xtrackers/) |

[back to contents](#toc)

<a id="sibling-applications"></a>
## Sibling applications

| Application | Data provider | Repository |
| --- | --- | --- |
| AAM | Official AAM catalog/detail HTML + full holdings XLS + SEC N-PORT holdings fallback + Yahoo market history/dividends | [AAM](https://github.com/daggerok/AAM) |
| abrdn (Aberdeen) | Official Aberdeen gateway + SEC N-PORT holdings fallback + Yahoo history/dividends | [aberdeen](https://github.com/daggerok/aberdeen) |
| Amplify | Amplify ETFs Firestore data feed + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [Amplify](https://github.com/daggerok/Amplify) |
| ARK Invest | ark-funds.com fund pages + overview/NAV-history/performance JSON + official daily holdings CSV + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance distributions/history fallback | [ARK](https://github.com/daggerok/ARK) |
| Capital Group | Official Capital Group fund data + SEC N-PORT holdings fallback + Yahoo history fallback | [Capital-Group](https://github.com/daggerok/Capital-Group) |
| Fidelity | SEC EDGAR N-PORT-P + Yahoo Finance | [Fidelity](https://github.com/daggerok/Fidelity) |
| First Trust | ftportfolios.com official ETF list + fund summary, holdings, distribution and price-history export pages + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history fallback | [First-Trust](https://github.com/daggerok/First-Trust) |
| Franklin Templeton | franklintempleton.com ETF listings + product pages + SEC EDGAR N-PORT-P | [Franklin](https://github.com/daggerok/Franklin) |
| Global X | globalxetfs.com Next.js catalog and fund pages + dated full-holdings CSV | [Global-X](https://github.com/daggerok/Global-X) |
| Goldman Sachs | am.gs.com fund data API (catalog, fund details, daily full holdings) + SEC EDGAR N-PORT-P holdings fallback | [Goldman-Sachs](https://github.com/daggerok/Goldman-Sachs) |
| Invesco | invesco.com fund pages and sitemap + official Invesco fund API (monthly returns, NAV, AUM, yields, daily holdings, expense ratio) + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [Invesco](https://github.com/daggerok/Invesco) |
| iShares | iShares (BlackRock) product workbooks | [iShares](https://github.com/daggerok/iShares) |
| JPMorgan | am.jpmorgan.com fund explorer + product-data JSON | [JPMorgan](https://github.com/daggerok/JPMorgan) |
| NEOS | neosfunds.com lineup table + official fund pages + daily holdings CSV | [Neos](https://github.com/daggerok/Neos) |
| Northern Trust | etfs.ntam.northerntrust.com funds list + per-fund CSV/JSON downloads | [Northern-Trust](https://github.com/daggerok/Northern-Trust) |
| Pacer ETFs | paceretfs.com product catalog and fund pages (Cloudflare WAF; r.jina.ai proxy fallback) + SEC EDGAR N-PORT-P (Pacer Funds Trust) + Yahoo Finance history/dividends | [Pacer](https://github.com/daggerok/Pacer) |
| Parametric | eatonvance.com ETF catalog and Parametric product pages + SEC EDGAR N-PORT-P holdings + Yahoo Finance history/dividends | [Parametric](https://github.com/daggerok/Parametric) |
| ProShares | proshares.com ETF finder + fund pages + official data host | [ProShares](https://github.com/daggerok/ProShares) |
| Schwab | schwabassetmanagement.com product pages + CSV exports | [Schwab](https://github.com/daggerok/Schwab) |
| SP Funds | sp-funds.com homepage catalog, fund pages and daily holdings CSV + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance history/dividends | [SP-Funds](https://github.com/daggerok/SP-Funds) |
| SPDR | SSGA / State Street public feeds | [SPDR](https://github.com/daggerok/SPDR) |
| Sprott ETFs | sprottetfs.com fund pages + SEC EDGAR N-PORT-P (Sprott Funds Trust) + Yahoo Finance history/dividends | [Sprott](https://github.com/daggerok/Sprott) |
| Tema ETFs | Tema official fund pages + dated daily holdings CSV; SEC EDGAR N-PORT-P holdings fallback only + Yahoo Finance price/history/dividend fallback | [Tema](https://github.com/daggerok/Tema) |
| Themes ETFs | themesetfs.com catalog + daily holdings CSV + Yahoo Finance history/dividends + SEC N-PORT-P holdings fallback | [Themes](https://github.com/daggerok/Themes) |
| VanEck | vaneck.com ETF finder + product pages | [VanEck](https://github.com/daggerok/VanEck) |
| Vanguard | Vanguard product pages + SEC EDGAR N-PORT-P | [Vanguard](https://github.com/daggerok/Vanguard) |
| VictoryShares | VCM VictoryShares catalog and product JSON + SEC EDGAR N-PORT-P holdings fallback + Yahoo Finance adjusted-market-price history | [VictoryShares](https://github.com/daggerok/VictoryShares) |
| WisdomTree | WisdomTree product table + SEC EDGAR N-PORT-P + Yahoo Finance | [WisdomTree](https://github.com/daggerok/WisdomTree) |
| Xtrackers | Official DWS catalog/US sitemap + PDP/XLSX + SEC N-PORT-P holdings fallback + Yahoo Finance daily prices/history/dividends | [Xtrackers](https://github.com/daggerok/Xtrackers) |

[back to contents](#toc)
