![icon.png](icon.png)
# Date-Relativity
## Snippets For Alfred - Fast Date Calculation Via Snippets

[![Production Release](https://img.shields.io/github/actions/workflow/status/cdouglasnet/Date-Relativity-Snippets-For-Alfred/ci.yml?branch=main&label=Production%20Release)](https://github.com/cdouglasnet/Date-Relativity-Snippets-For-Alfred/actions/workflows/ci.yml?query=branch%3Amain)
[![Version](https://img.shields.io/github/v/release/cdouglasnet/Date-Relativity-Snippets-For-Alfred?label=Version)](https://github.com/cdouglasnet/Date-Relativity-Snippets-For-Alfred/releases)
[![Alfred](https://img.shields.io/badge/Alfred-5%2B-5C1F87)](https://www.alfredapp.com/)
[![License](https://img.shields.io/github/license/cdouglasnet/Date-Relativity-Snippets-For-Alfred?label=License)](LICENSE)
[![counter](https://img.shields.io/github/downloads/cdouglasnet/Date-Relativity-Snippets-For-Alfred/latest/total)](https://github.com/cdouglasnet/Date-Relativity-Snippets-For-Alfred/releases)
[![counter](https://img.shields.io/github/downloads/cdouglasnet/Date-Relativity-Snippets-For-Alfred/total)](https://github.com/cdouglasnet/Date-Relativity-Snippets-For-Alfred/releases)

## Using the snippets

Import `Date Relativity.alfredsnippets` into Alfred, then type a snippet keyword
where you want the date inserted. The snippet collection uses `xx` as its
keyword prefix, so add `xx` before a keyword to trigger it. For example:

| Type    | Inserts                      | Example  |
|---------|------------------------------|----------|
| `xx//`  | Today’s date                 | 12/22/26 |
| `xx3d`  | The date 3 days from today   | 12/25/26 |
| `xx4w`  | The date 4 weeks from today  | 1/19/27  |
| `xx4m`  | The date 4 months from today | 12/22/30 |
| `xx4y`  | The date 4 years from today  | 12/22/30 |
| `xxp3d` | The date 3 days ago          | 12/19/26 |

The numeric shortcuts cover common future offsets (days, weeks, months, and
years), plus selected longer day offsets. Past offsets use the `p` form, such
as `p3d`; there are also named shortcuts for yesterday, tomorrow, and the
previous or next day, week, month, and year. Relative dates are calculated
when the snippet is expanded. Month shortcuts use calendar months, **while week
shortcuts represent seven-day increments.**

Additionally, the collection includes shortcuts for +/- 30, 60, 90, 120 days from today. For example, `xx30d` will insert the date 30 days from today, while `xxp30d` will insert the date 30 days ago.

Use without a number like `xxnd` Next Day, `xxnw` Next Week, `xxnm` Next Month, `xxny` Next Year, `xxpd` Previous Day, `xxpw` Previous Week, `xxpm` Previous Month, `xxpy` Previous Year.

The collection also includes shortcuts for today's date in short, medium,
long, full, and sortable formats.

### Change the `xx` prefix

In Alfred Preferences, open **Features > Snippets**, select the Date Relativity
collection, and change its **Keyword Prefix**. For example, changing `xx` to
`dr` means the four-day shortcut becomes `dr4d`. The prefix applies to all
keywords in the collection.

<img src="img.png" width="128" height="128" alt="Date Relativity icon">

## 🧑‍💻 Version Change Summary

v0.0.1 - Initial Release
Date Snippets for Alfred to quickly calculate relative dates.

## ⚖️ License

MIT License — see [LICENSE](LICENSE).

Enjoy!
#### [CDoug](https://github.com/cdouglasnet)