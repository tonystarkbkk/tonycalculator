# Modern Scientific Calculator

A sleek, responsive **Standard & Scientific Calculator** built as a zero-dependency single-page web application using **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript**. Ready to deploy directly on **GitHub Pages**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

---

## Features

- **Standard & Scientific Modes**: Toggle effortlessly between a clean 4-column standard keypad and an expanded scientific keypad (`sin`, `cos`, `tan`, `ln`, `log`, `√`, `xʸ`, `x²`, `x!`, `1/x`, `π`, `e`, and `Ans`).
- **DEG / RAD Angle Switcher**: Switch between Degrees and Radians for trigonometric calculations.
- **Custom Shunting-Yard Expression Parser**: Safely evaluates complex expressions with nested parentheses, implicit multiplication (e.g., `2π` or `2(3+4)`), and floating-point precision cleanup without using `eval()`.
- **Persistent Calculation History**: Automatically saves up to 30 recent calculations in `localStorage`. Click any past entry to reload its result.
- **Light & Dark Theme**: Automatically detects your system preference and includes a manual theme toggle saved across sessions.
- **Full Keyboard & Clipboard Support**: Type directly from your physical keyboard with visual key-press highlights, and click any result to copy it to your clipboard.

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `0` – `9`, `.` | Input digits and decimal point |
| `+`, `-`, `*`, `/`, `^` | Basic arithmetic & exponentiation |
| `(`, `)` | Group expressions |
| `%`, `!` | Percentage and factorial |
| `Enter` or `=` | Evaluate expression |
| `Backspace` | Delete last character or function token |
| `Escape` or `Delete` | Clear (`C` / `AC`) |
| `Ctrl + C` / `Cmd + C` | Copy current result |

---

## Deploy on GitHub Pages

1. **Create a new repository** on [GitHub](https://github.com/new) (e.g., `scientific-calculator`).
2. **Upload files**: Upload `index.html` and `README.md` to the root of your repository.
3. **Enable GitHub Pages**:
   - Go to your repository's **Settings** → **Pages**.
   - Under **Build and deployment** → **Source**, select **Deploy from a branch**.
   - Choose the `main` branch and `/ (root)` folder, then click **Save**.
4. Your calculator will be live within a minute at:
   `https://<your-username>.github.io/<repository-name>/`

---

## Run Locally

No build tools or package installations are required. Simply clone the repository and open `index.html` in any modern web browser:

```bash
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
```

---

## License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).