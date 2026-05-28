# Tip Calculator & Bill Splitter

A responsive single-screen web application that calculates:

* Total tip amount
* Grand total (bill + tip)
* Per-person share

The app updates calculations live as the user types, without requiring a calculate button.

---

# Features

* Live calculations
* Preset tip percentage buttons
* Custom tip percentage input
* Currency selector
* Inline form validation
* Reset button
* Responsive layout for mobile and desktop
* Accessible labels and focus states

---

# Technologies Used

* HTML5
* CSS3
* Vanilla JavaScript

No external libraries or frameworks were used.

---

# Run Locally

## Option 1 — Simple Method

1. Download or clone the repository
2. Open `index.html` in any modern browser

No installation required.

---

## Option 2 — Using VS Code Live Server (Optional)

If using VS Code:

1. Install the "Live Server" extension
2. Right-click `index.html`
3. Click:

```text
Open with Live Server
```

---

# Project Structure

```text
tip-calculator/
│
├── index.html
├── README.md
└── ANSWERS.md
```

---

# Validation Rules

* Bill amount must be greater than 0
* Tip percentage must be between 0% and 100%
* Number of people must be an integer greater than or equal to 1

Validation messages are displayed inline near the relevant fields.

---

# Rounding Policy

The application uses standard rounding to two decimal places using JavaScript’s:

```javascript
toFixed(2)
```

This ensures values are displayed in standard currency format.

---

# Responsive Design

* On smaller screens, the layout stacks vertically
* On larger screens, inputs and results display side-by-side

The app is designed to remain usable across phones, tablets, and desktops.

---

# Accessibility Considerations

Implemented:

* Proper form labels
* Visible focus states
* Inline validation feedback

Not implemented:

* Advanced ARIA live regions for screen reader announcements

---

# Author

Areej Rashid
