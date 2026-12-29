# Changelog

All notable changes to `qalainau/filament-warp-chart` are documented here.

## [1.5.1] - 2026-12-29

Run `php artisan filament:assets` after this update. If you use `->cache()`, update now and clear your cache once (`php artisan cache:clear`).

### Changed

- `->cache()` keeps a `->data()` or `->pivot()` chart only when you pass `key:`. Without a key the chart is calculated every time. The key can be an array: `->cache(60, key: fn (Get $get) => [$get('rep')])`.

### Fixed

- `->cache()` could show a result that belonged to another user, filter or chart. Every user, tenant, page, database and chart definition now has its own entry. Record lists with link or cell closures are no longer kept.
- A chart is still drawn when the cache store is down or holds a broken entry.
- Treemaps are drawn again. In 1.5.0 they stayed blank.
- Names on light treemap tiles are written in dark text again, also when the color is an `oklch()` value.
- `minorUnits: true` no longer divides counts, or a right axis with a non-money format or another currency. It now also divides `ChartData::rightAxisSeries()` and the `maxValue()` of a gauge. `RecordColumn` money, `divideBy:` and `date()` settings now apply to `ChartData::records()`.
- Charts with more than 500 points: clicking or tapping shows the value of that point, every time, grid lines and reference bands stay behind the data, the marks change color with dark mode, goals per item are drawn, `->dataLabels()` works with `->canvas(true)`, and the highest and lowest points are always kept.
- `->zoomable()`: Shift + drag moves as far as the mouse, plain scrolling moves the page while zoomed, and the zoom stays on the same items when the data changes. Choosing another period no longer leaves an empty chart. A double click resets the zoom without drilling down.
- Scatter and bubble charts with more than about 100,000 points are drawn instead of failing, and pointing at overlapping bubbles picks the one on top.
- Reference bands stay see-through in exported images and in print.
- `->syncCrosshair()` no longer points to a different item when one of the charts is zoomed or uses other dates.

## [1.5.0] - 2026-12-29

Run `php artisan filament:assets` after this update.

All new options are off by default: charts that do not use them keep the exact same payload, config and HTML as before.

### Added

- **Automatic high-DPI Canvas 2D hybrid rendering & LTTB downsampling**: Cartesian (`bar`, `line`, `area`) and `scatter`/`bubble` charts with more than 500 points automatically render marks on a crisp high-DPI Canvas 2D layer with Largest-Triangle-Three-Buckets visual-preserving downsampling and a single delegated hit overlay (keeping SVG axes, targets, and PNG/print export intact). Control explicitly with `->canvas(bool|int)` and `->downsample(bool|int)`.
- **Query result caching**: `->cache($ttl, key:, store:)` caches resolved chart data with automatic isolation by tenant, locale, timezone, SQL + bindings, drill path, and linked selections.
- **Interactive crosshair & zoom/pan**: `->crosshair()` adds a vertical guideline and active point rings; `->syncCrosshair('group')` synchronizes hover crosshairs across charts on the page; `->zoomable()` enables drag-to-zoom, wheel zoom, Shift+drag pan, double-click reset, and a localized Reset zoom button.
- **Curves, reference lines/bands, negative coloring & tick cap**: `->smooth()` (Fritsch-Carlson monotone cubic spline), `->stepped()`, `->referenceLine()`, `->referenceBand()`, `->negativeColor()` / `ChartData::negativeColor()`, `ChartData::targetSeries()`, and `->maxTicks()`.
- **Minor currency units (cents)**: `->money('USD', minorUnits: true)` (or `divideBy:`) and `RecordColumn::make('total')->money('USD', minorUnits: true)` scale integer-cent values automatically.
- **Record columns & funnel drill-down**: `RecordColumn::make('date')->date('D, M j')`, passing `RecordColumn` objects directly to `ChartData::records()`, `->hideZeroSteps()` / `ChartData::step(..., hideWhenZero: true)`, and `->drillRecordsUsing(fn ($stage) => ...)`.

### Performance

- Cached `Intl.DateTimeFormat`, `Intl.NumberFormat`, canvas `textWidth()`, and CSS color resolution in the browser; lazy-evaluated category labels; deferred screen-reader table rebuilds during range dragging and capped huge tables at 500 sampled rows; eliminated per-pixel `querySelectorAll` and redundant tooltip DOM rebuilds on hover.
- Grouped `perMonth()`, `perQuarter()`, and `perYear()` directly by month/year in SQL (SQLite, MySQL, MariaDB, PostgreSQL), reducing fetched rows by 30×–365× and removing per-day `CarbonImmutable::parse()` overhead.

### Fixed

- Waterfall zero steps now display unsigned (`$0` instead of `+$0`), and waterfall tooltips avoid obscuring the value label above each bar.
- Funnel data labels now follow the same compact formatting rule (`valuesFor`) as bar, line, and waterfall charts.

## [1.4.2] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- Text that starts with a full-width `＝`, `＋`, `－` or `＠`, or with one of these signs after spaces, is now also written as text in the CSV export, so a spreadsheet does not run it as a formula.

## [1.4.1] - 2026-12-13

### Fixed

- The values written on a chart (bullet, bar, line, waterfall, treemap, heatmap, sankey, and the middle of a donut) now all use the same short form. Before, only values of 10,000 and more were shortened, so one chart could show “$59.7K” next to “$9,690.36”. Now, when one value is shortened, all of them are (“$59.7K” and “$9.7K”). Tooltips and the data table still show the full amounts.

## [1.4.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.3.0] - 2026-12-06

### Added

- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.2.0] - 2026-12-03

All of them are off by default: charts that do not use them render exactly as before.

### Added

- Fiscal year and quarter grouping with `perFiscalYear()` and `perFiscalQuarter()`, including drill-down, comparisons and localized labels matching Warp Pivot.
- 100% stacked bars and areas with `percentStacked()`, original values and category shares in tooltips.
- A second value axis with `rightAxis()` or `ChartData::rightAxisSeries()`, its own scale and format.
- Browser-calculated running totals, moving averages and trend lines with `cumulative()`, `movingAverage()` and `trendline()`.
- Waterfall charts with `waterfall()`, `ChartData::step()` and `ChartData::total()` for changes, subtotals and a final balance.
- Funnel charts with `funnel()` for ordered stages and conversion shares.
- Scatter and bubble charts with `scatter()` and `bubble()`, using two or three main measures for coordinates and bubble area.

## [1.1.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.0.3] - 2026-11-30

### Fixed

- **Hard-to-read links with a light panel colour.** The drill-down trail ("All › January 2026 › …"), the filter badges of linked charts and the order links in the records table used the panel's `primary-600` as text colour. With Amber, Yellow, Lime or Green it was 2.5–3.2:1 against the background. They now use `primary-700` (the badges `primary-800`), at least 4.5:1 with every Filament colour. Dark mode, lines and fills are unchanged.

## [1.0.2] - 2026-11-28

### Fixed

- **"The chart could not be loaded." on a busy server.** When Livewire dropped or cancelled the answer for a lazy chart, a drill-down or a linked filter (it does this under load or when two requests overlap), the chart showed the error right away. It now asks once more and draws the chart; the message only appears when the second try gets no answer either.

## [1.0.1] - 2026-11-20

### Fixed

- Japanese and Chinese (Simplified and Traditional) texts no longer put a space between a name or a number and the characters next to it: “予算の95%” instead of “予算 の 95%” in tooltips, the text for screen readers, the share of a target and the flow bands. Korean keeps the space between words.

## [1.0.0] - 2026-11-20

### Added

- `WarpChart`, a schema component: bar (also horizontal and stacked), line, area, bar and line together, pie, donut and a big number. It goes anywhere a schema goes: forms, infolists, pages, action modals.
- Data from an Eloquent query (`->query()`, `->relationship()`, `->tableQuery()`), grouped per day, week, month, quarter or year, by a column or by a `BelongsTo`, with count, sum, average, lowest and highest. Days are cut in the viewer's timezone, also across daylight saving changes. The same results on SQLite, MySQL, MariaDB and PostgreSQL.
- Data you build yourself (`->data()`), from a `ChartData` or the array shape of Filament's chart widget; with `Get $get` it follows the form as people type.
- Drill-down (`->drillDown()`, `->drillToRecords()`): click a bar to see what is behind it, level by level, down to a list of the records with links.
- Comparison with the previous year or the previous period, and budget or target lines (`->compareToPreviousYear()`, `->compareToPreviousPeriod()`, `->target()`).
- Linked charts (`->selectable()`, `->reactsTo()`): clicking a value in one chart refetches the others. A Livewire event `warp-chart-selected` lets tables and other components follow.
- `WarpChartWidget` for dashboards (reads the dashboard filters), `WarpChartAction` and `WarpChartBulkAction` to open a chart in a modal from a table row, the table header or the selected rows.
- Charts are redrawn whenever Livewire renders the page with new data, drawn only once they are visible (hidden tabs, opening modals), and follow the width of their container. Light and dark mode, keyboard access, a data table for screen readers.
- Colors in order or by name (`->colors(['Paper' => '#eda100'])`), so a category has the same color in every chart. “Other” is always gray.
- The day, week or month that is not over yet is drawn paler and its tooltip says so.
- `->js()`: data worked out in the browser from the fields of the form, so a chart follows every keystroke without a request. `->dataLabels()`: the values written on the bars.
- `->exportable()`: an Export menu with the chart as a PNG image, its data as CSV, and printing (to save a PDF), all made in the browser.
- `->pivot()`: a chart of a Warp Pivot (1.8 or later) — its rows as categories and drill-down levels, its columns as series, its values as what is measured.
  - When the rows are dates (`sold_on:month`, also day, week, quarter and year), the periods without a value are filled with 0, so the axis does not jump (2025-12, then 2026-03). With `->period()` the whole period is filled, otherwise everything between the first and the last period of the data.
- A value axis in a currency without decimals (`->money('JPY')`, `->money('KRW')`, or `->money('USD', 0)`) counts in whole numbers, also when there is nothing to draw (no more ¥0.2, ¥0.4). Currencies with decimals such as USD are unchanged.
- A chart that can be clicked says so in one line above it (`->hints(false)` to hide), and a chart with one series names its value axis (`->valueLabel()`).
- Actual against target: `->bullet()` (a row per category with a bar, a target line and the share reached) and `->gauge()` (a half-circle meter, one per category side by side), with `->bands([60, 90])` and `->maxValue()`. Lay one out per rep with `->groupByRelation('salesRep')` and a target per rep.
- `->rangeSelector()`: a small chart of the whole period under a date chart; drag across it to choose the period above, with the mouse, by touch or with the keyboard. With a name, the chosen period goes to other charts (`->followRange('period')`) and, through `warp-chart-selected`, to any Livewire component (`ChartRequest::parseRange()`).
- `->treemap()`: the shares of the total as tiles that drill down like bars.
- `->heatmap()`: rows × columns in shades of one color. `->perWeekdayAndHour('ordered_at')` (and `Dimension::weekday()`, `Dimension::hour()`) counts the busy hours of the week in the viewer's timezone, on all four databases.
- `->sankey()` with `->flow('source', 'stage', 'outcome')`: records flowing from step to step; click a band or a box to list its records. `ChartData::flow()` for your own flows.
- Filament multi-tenancy: query charts are scoped to the current tenant.
- Ten languages: English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, simplified and traditional Chinese.
- **Static analysis**: the setting methods of the plugin class are declared as returning the plugin, so `$panel->plugin(…::make()->…())` passes Larastan.
