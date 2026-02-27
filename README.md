# Web Calculator

A fully functional scientific calculator built with HTML, CSS, and JavaScript. Features a modern interface with theme support, multilingual capabilities, and calculation history.

![Calculator Preview](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

## Table of Contents

- [Features](#features)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Keyboard Layout](#keyboard-layout)
- [Settings](#settings)
- [Technical Details](#technical-details)
- [Browser Compatibility](#browser-compatibility)

## Features

### Basic Operations
- Addition (+)
- Subtraction (−)
- Multiplication (×)
- Division (÷)

### Scientific Functions
- **Trigonometric**: sin, cos, tan
- **Logarithmic**: log (base 10), ln (natural log)
- **Mathematical**:
  - Square root (√)
  - Exponential (eˣ)
  - Absolute value (|x|)
  - Factorial (x!)
  - Power (xʸ)
- **Constants**: π (pi), e (Euler's number)
- **Special**:
  - Random number (rand)
  - Inverse (1/x)
  - Answer recall (ANS)
  - Toggle sign (±)

### Additional Features
- **Calculation History**: Automatically saves all calculations to localStorage
- **Theme Support**: Light and Dark themes
- **Multilingual**: English and Arabic (العربية) with RTL support
- **Sound Effects**: Optional click sounds on button press
- **Responsive Design**: Works on desktop and mobile devices

## Getting Started

1. Clone or download this repository
2. Open `index.html` in any modern web browser
3. Start using the calculator!

```
bash
# If you have a local server, you can run:
# Using Python
python -m http.server 8000

# Using Node.js
npx serve
```

Then navigate to `http://localhost:8000` in your browser.

## Usage

### Basic Calculations
1. Click number buttons to enter values
2. Click operation buttons (+, −, ×, ÷)
3. Press `=` to evaluate the expression
4. Press `AC` to clear all input
5. Press `⌫` to delete the last character

### Scientific Functions
1. Click the function button (e.g., sin, cos, sqrt)
2. Enter the argument in parentheses
3. Press `=` to calculate

### Using History
1. Click the "History" button to view past calculations
2. Click any history item to reuse that expression
3. Click "Clear History" to delete all history

## Keyboard Layout

| Row 1 | ( | ) | x! | xʸ | ÷ | × |
|-------|---|---|----|----|---|---|
| Row 2 | sin | cos | tan | log | − | + |
| Row 3 | 7 | 8 | 9 | √ | ln | AC |
| Row 4 | 4 | 5 | 6 | eˣ | |x| | ⌫ |
| Row 5 | 1 | 2 | 3 | π | e | = |
| Row 6 | 0 | . | rand | 1/x | ANS | ± |

## Settings

Access settings by clicking the "Settings" button.

### Theme
- **Light**: Default light background with blue accents
- **Dark**: Dark background for low-light environments

### Language
- **English**: Left-to-right text direction
- **العربية (Arabic)**: Right-to-left text direction

### Sound
- Toggle on/off for button click sounds

## Technical Details

### File Structure
```
.
├── index.html    # Main HTML structure
├── index.css     # Styling and themes
├── index.js      # Calculator logic
├── sound/
│   └── click-sound.wav  # Button click sound
└── README.md     # This file
```

### Technologies Used
- **HTML5**: Semantic markup
- **CSS3**: Flexbox, Grid, CSS Custom Properties
- **JavaScript (ES6+)**: Modern JS features
- **localStorage**: Persistent data storage

### Key Functions
- `calculateExpression(expr)`: Evaluates mathematical expressions
- `handleFunction(fn)`: Handles scientific function buttons
- `changeTheme()`: Toggles between light/dark themes
- `changeLanguage(lang)`: Switches UI language
- `updateHistory()`: Manages calculation history

## Browser Compatibility

| Browser | Version |
|---------|---------|
| Chrome  | 60+     |
| Firefox | 55+     |
| Safari  | 11+     |
| Edge    | 79+     |

## License

This project is for educational purposes.

## Author

Created for CSC 440 - Web II Course