# .hack//fragment Character Stat Calculator

A standalone, interactive character-building tool for **.hack//fragment**. Explore how character creation choices and level progression affect player statistics, compare builds, and plan your character before entering The World.

![Platform](https://img.shields.io/badge/platform-Web%20Browser-167D9A) ![Dependencies](https://img.shields.io/badge/dependencies-none-success) ![Offline](https://img.shields.io/badge/offline-supported-success)

## Features

- Real-time calculation of 18 player statistics.
- Six playable character classes: Twin Blade, Blademaster, Heavy Blade, Heavy Axe, Long Arm and Wavemaster.
- Customizable height, width, color and gender.
- Adjustable character level with a numeric input and slider.
- Side-by-side build comparison using a pinned reference character.
- Interactive stat progression graph.
- CSV export of calculated statistics.
- Dark blue and cyan interface inspired by .hack//fragment.
- Fully offline operation with no external libraries, accounts or installations.

## Getting started

1. Download [index.html](./index.html) from this repository using the download button on GitHub.
2. Open the downloaded HTML file in a modern web browser such as Firefox, Chrome or Edge.
3. Select your character's traits and level. Statistics update automatically.

The application is self-contained. No web server, internet connection or additional software is required beyond a browser.

## Hosting with GitHub Pages

In the repository settings, select **Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. Once published, open the URL displayed by GitHub Pages. The `index.html` file serves as the entry point.

## Character customization

| Attribute | Available options |
| --- | --- |
| Class | Twin Blade, Blademaster, Heavy Blade, Heavy Axe, Long Arm, Wavemaster |
| Height | Short, Medium, Tall |
| Width | Small, Medium, Large |
| Color | Red, Blue, Yellow, Green, Brown, Purple |
| Gender | Male, Female |
| Level | Adjustable using the level controls |

## Comparing builds

1. Configure your first character.
2. Select **Pin build for comparison**.
3. Change the character traits or level to explore another build.
4. Review the resulting differences in the statistics panel.
5. Select **Clear comparison** when finished.

Use the statistic selector in the level progression section to visualize how an individual stat changes as your character levels up. Select **Export CSV** to save the calculated results.

## Calculation methodology

The calculator is based on the *Fragment Character Stats* workbook, including its character base-stat and level-growth lookup tables. It contains 648 character trait combinations and 108 growth profiles.

The calculation follows the workbook's model:

```text
Stat = Base Stat + (Level - 1) × Growth Rate
```

The original workbook's upper caps are preserved: 9,999 for HP and SP, and 99 for other statistics. The calculator has been checked against the workbook's saved reference character; independent in-game validation remains pending.

## Compatibility

The HTML application is designed for modern browsers on Windows, Linux, macOS and mobile devices, including Steam Deck browsers. No platform-specific executable is required.

## Repository contents

| File | Description |
| --- | --- |
| `index.html` | Complete standalone application, including its interface, calculation engine and lookup data. |
| `README.md` | Project documentation and usage instructions. |
| `LICENSE` | MIT License for original project contributions. |
| `.gitignore` | Excludes local editor and operating system files. |

## Contributing

Feedback, bug reports and verified character-stat corrections are welcome. When reporting a calculation discrepancy, include the character class, height, width, color, gender, level, expected result and actual result, along with any supporting reference data.

## Acknowledgments

The calculator is based on an original *Fragment Character Stats* spreadsheet compiled using community-provided research and gameplay information.

Special thanks to the .hack community for its continued research, documentation, testing, and preservation efforts.

## License

The original application code, spreadsheet formulas, and original contributions to this project are licensed under the [MIT License](LICENSE). The license does not grant rights to third-party intellectual property.

.hack and .hack//fragment belong to their respective rights holders.

This is an unofficial fan project and is not affiliated with, endorsed by, or sponsored by the original developers or publishers.
