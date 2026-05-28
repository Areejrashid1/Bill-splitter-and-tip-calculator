# ANSWERS.md

# 1. How to run

## Local Setup

This project was built using vanilla HTML, CSS, and JavaScript, so no framework installation is required.

### Steps to run locally

1. Download or clone the repository:

```bash
git clone <your-repository-url>
```

2. Open the project folder.

3. Open `index.html` in any modern browser.

No additional installations or dependencies are required.

---

# 2. Stack & design choices

## Frontend Stack Choice

I chose vanilla HTML, CSS, and JavaScript because the project requirements were relatively straightforward and did not require complex state management or routing.

Using vanilla JavaScript helped me:

* Keep the project lightweight
* Focus on core frontend logic
* Avoid unnecessary dependencies
* Improve my understanding of DOM manipulation and event handling

Since the app only contains a single screen with live calculations, a full frontend framework would have added unnecessary complexity.

---

## Design Decision 1 — Two-Column Layout

I used a two-column card layout where:

* Inputs stay on the left
* Results stay on the right

This decision improves usability because users can edit values while simultaneously seeing calculation updates without scrolling or losing focus.

Affected Part:

* Main `.container` grid layout

Implementation:

```css
grid-template-columns: 1fr 1fr;
```

---

## Design Decision 2 — Live Calculation Without Button

I intentionally removed the need for a "Calculate" button and instead updated results in real time as the user typed.

This creates a smoother and more modern user experience because:

* Users receive immediate feedback
* Fewer interactions are required
* The interface feels more responsive

Affected Part:

* JavaScript event listeners attached to inputs

Implementation:

```javascript
input.addEventListener("input", calculate);
```

---

# 3. Responsive & accessibility

## Responsive Behavior

### On a 360px phone screen:

* The layout changes from two columns to one column
* Sections stack vertically
* Font sizes shrink slightly
* The app remains fully usable without horizontal scrolling

Implementation:

```css
@media(max-width:768px)
```

### On a 1440px laptop screen:

* The layout displays side-by-side columns
* The result panel remains visible while editing inputs
* Spacing and typography scale comfortably for desktop viewing

---

## Accessibility Consideration Implemented

I added:

* Proper `<label>` elements connected to inputs
* Visible focus states on inputs and buttons
* Inline validation messages instead of alerts

This improves:

* Keyboard navigation
* Screen reader compatibility
* User clarity during errors

Example:

```html
<label for="bill">Bill Amount</label>
```

---

## Accessibility Consideration Skipped

I did not implement full ARIA live regions for announcing calculation updates to screen readers.

Reason:
I prioritized completing the core functionality and validation logic within the available time. With more time, I would add:

```html
aria-live="polite"
```

to dynamically updated result sections.

---

# 4. AI Usage

## Tools Used

* ChatGPT

---

## What I Used AI For

I used AI to:

* To understand the project description better
* To generate README.md
* The responsive CSS Styling was not working fine so i used AI to see where the issue was and to get corrected code
* To get list of all the edge cases for validating inputs


---

## Specific Change I Made To AI Output

My javascript code for updating currency in output section was not working so the AI initially generated:
* Static currency values hardcoded as "Rs"
* Outputs directly updated inside the calculation function
I modified this by:
* Adding a dynamic currency selector dropdown
* Creating a reusable `updateDisplay()` function
Why:
This reduced duplicated code and made currency switching update all displayed values consistently.

Before:
```javascript
tipAmountDisplay.textContent = `Rs ${tipAmount.toFixed(2)}`;

```
After:
```javascript
updateDisplay(tipAmount, grandTotal, perPerson);
```

This made the code cleaner and easier to maintain.

---

# 5. Honest gap

One part that is not fully polished is the handling of advanced financial rounding edge cases.

Currently:

* Values are rounded using `.toFixed(2)`
* Small floating-point precision issues can still occur in rare cases

With another day, I would:

* Implement more precise currency handling
* Add smarter bill splitting that distributes remaining cents fairly
* Improve accessibility with ARIA live regions
* Add animations and transitions for smoother interactions
* Include automated tests for validation edge cases
