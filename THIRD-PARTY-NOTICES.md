# Third-party notices

The Hearing Aid Database demo uses these open-source parts. Each keeps its own license, and nothing in this repository's [LICENSE](LICENSE) changes that.

| Part | Used for | License |
|---|---|---|
| [Electron](https://www.electronjs.org/) 37 | Runs the Windows program | MIT |
| [Chromium](https://www.chromium.org/) (inside Electron) | Shows the program's pages | BSD-style and others, listed in `LICENSES.chromium.html` in the program folder |
| [PDF.js](https://mozilla.github.io/pdf.js/) 3.11 | Reads PDF invoices, statements and price lists | Apache License 2.0 |
| [pdf-lib](https://pdf-lib.js.org/) 1.17 by Andrew Dillon, with pako, @pdf-lib/standard-fonts, @pdf-lib/upng and tslib inside it | Makes the order sheets | MIT (pako: MIT and Zlib; tslib: 0BSD) |
| [Tesseract.js](https://github.com/naptha/tesseract.js) 5.1 and tesseract.js-core | Reads pictures of cards and scanned paper | Apache License 2.0 |
| @tesseract.js-data/eng | English reading data for Tesseract.js | MIT (the data itself: Apache License 2.0) |
| [Nodemailer](https://nodemailer.com/) 7 | Sends the reminder emails | MIT No Attribution (MIT-0) |
| [Atkinson Hyperlegible Next](https://github.com/googlefonts/atkinson-hyperlegible-next), made by the Braille Institute | The easy-read letters under Personalize | SIL Open Font License 1.1 |
| [potion-base-8M](https://huggingface.co/minishlab/potion-base-8M) by MinishLab (a small part of it) | Word meanings for the Help box | MIT |
| [QR Code Generator for JavaScript](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase | The square code on the Phone view page | MIT |

The full license texts come with each part: inside the program folder for the Windows program, and at the links above. For the letters and the word meanings, they're in the program too: press **Help**, then **About, terms and privacy**. "QR Code" is a registered trademark of DENSO WAVE INCORPORATED.

The Apache License 2.0 is at https://www.apache.org/licenses/LICENSE-2.0, and the MIT license is at https://opensource.org/license/mit.

## Product photos

The photos of domes, tips and receivers on the order pages belong to their manufacturers: Phonak, Oticon, Bernafon, ReSound, Signia and Widex. They're only there to show which part is which. They're not part of this project's own work, and the [LICENSE](LICENSE) doesn't cover them.
