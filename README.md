# News to Excel

**English** | [Русский](README.ru.md) | [Қазақша](README.kk.md)

![version](https://img.shields.io/badge/version-3.5.0-0c6b47) ![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0c4634) ![Rust](https://img.shields.io/badge/Rust-1.101-8a5a3c)

A Windows program for people who collect news by hand. It turns messages from a work chat into rows of an Excel table and finds the sites that reprinted a story. The window is in Russian or English, light or dark.

![Search in progress: flags light up as countries answer](docs/screenshots/search.png)

## What it does

| Task | How it works |
|---|---|
| Chat to table | Copy messages in Telegram and press one button. Title, link, owner, country and date go to their own columns, repeats are skipped |
| Reading a chat | Your own Telegram bot can send new messages straight to the table |
| Finding reprints | Site search, Google News, Bing News and GDELT, from one day to one year, in several languages including Arabic and Chinese |
| Checking | The program opens articles and looks for the source in the text itself, and shows what it could not confirm in a separate list |
| Old files | Reads Telegram chat exports and tables saved as HTML |

The green strip at the top follows the calendar and the clock: snow in winter, petals in spring, dandelions in summer, falling leaves in autumn, and stars after dark. Now and then someone flies by.

![The strip in four seasons](docs/screenshots/seasons.png)

Language, colours, the table file, the chat, search sites and updates are in one settings tab.

![Settings tab in the dark window](docs/screenshots/settings.png)

## Updates

```mermaid
flowchart LR
  A[Program starts] --> B{Newer release here?}
  B -- no --> C[Keeps working]
  B -- yes --> N[Shows what was added]
  N -- Update button --> D[Downloads it]
  D --> E{SHA-256 matches?}
  E -- no --> C
  E -- yes --> F[Restarts as the new version]
```

The release file is an update for people who already have the program. It needs the files from the full folder and does not start on its own.

## What's new

<details open>
<summary><b>v3.5</b></summary>

- One story: the program asks each site with words of the title in its own language and recognises a reprint by its text, even under a different title
- All Big News Network sites are added from one link
- A button copies the list for a report: outlet, country, language and link
- The search no longer stops when Google or the translator refuses once

</details>

<details>
<summary><b>v3.4</b></summary>

- Article addresses are found on the sites themselves and in Bing, so the search depends less on Google
- Reprints are still found when Google asks to wait
- Sites that only name the source in the menu or at the bottom of every page are no longer taken for reprints

</details>

<details>
<summary><b>v3.3</b></summary>

- Settings have their own tab
- Dark window, by choice or following Windows
- Livelier landscape: chimney smoke, tree lights, day and night, passing guests
- A new version is offered with a list of changes and installs with a button

</details>

<details>
<summary><b>v3.2</b></summary>

- The window speaks English and Russian
- New program icon

</details>

<details>
<summary><b>v3.1</b></summary>

- Updates arrive from this page
- A landscape for every season in the strip
- TV listings no longer appear among reprints

</details>

<details>
<summary><b>v3.0</b></summary>

- New program written in Rust, one small file and no installer
- Search in Arabic, Persian and Chinese
- Seasons and holiday greetings

</details>

## Author

[Koncha Artyom](https://github.com/artyom129). Font: Golos. Third-party licenses are in [licenses](licenses).
