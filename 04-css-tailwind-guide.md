# CSS, Tailwind, and Frontend Fundamentals

## Table of Contents
1. [CSS Fundamentals](#css-fundamentals)
2. [Flexbox & Grid](#flexbox-grid)
3. [Responsive Design](#responsive)
4. [CSS Preprocessors](#preprocessors)
5. [Tailwind CSS](#tailwind)
6. [Modern CSS Features](#modern-css)
7. [Performance & Best Practices](#performance)
8. [Accessibility](#accessibility)

---

## CSS Fundamentals {#css-fundamentals}

### Selectors & Specificity

```css
/* Element selector */
p { color: blue; }

/* Class selector */
.highlight { background: yellow; }

/* ID selector (avoid in production) */
#main { width: 100%; }

/* Attribute selector */
input[type="text"] { padding: 10px; }
a[href^="https"] { color: green; }

/* Pseudo-class selector */
a:hover { text-decoration: underline; }
li:nth-child(2n) { background: #f0f0f0; }
input:focus { outline: 2px solid blue; }

/* Pseudo-element selector */
p::first-letter { font-size: 2em; }
::before { content: "→"; }
::selection { background: yellow; }

/* Combinators */
div > p { } /* Child combinator */
div p { }   /* Descendant combinator */
h1 + p { }  /* Adjacent sibling */
h1 ~ p { }  /* General sibling */

/* Attribute selectors */
[disabled] { opacity: 0.5; }
[aria-label*="close"] { cursor: pointer; }
```

**Specificity Calculation:**
- Inline styles: 1000
- ID: 100
- Class/attribute/pseudo-class: 10
- Element: 1

```css
/* Specificity: 0-2-1 (0 IDs, 2 classes, 1 element) */
div.container.active { }

/* Specificity: 0-3-0 */
.nav .item .link { }

/* Specificity: 1-0-0 (highest, avoid) */
#main { }

/* Use !important as last resort only */
.warning { color: red !important; }
```

### Box Model

```css
.box {
  /* Content */
  width: 200px;
  height: 100px;
  
  /* Padding (inside) */
  padding: 20px;
  padding-top: 10px;
  
  /* Border */
  border: 2px solid black;
  border-radius: 8px;
  
  /* Margin (outside) */
  margin: 20px;
  margin-bottom: 30px;
  
  /* Box sizing */
  box-sizing: border-box; /* Include padding & border in width */
}

/* Total width with border-box: 
   200px (content) + 40px (padding) + 4px (border) = 244px
*/
```

### Display Properties

```css
/* Block - Takes full width, respects margin */
.block { display: block; }

/* Inline - Only takes needed width, ignores vertical margin */
.inline { display: inline; }

/* Inline-Block - Like inline but respects all margins */
.inline-block { display: inline-block; }

/* Flex - Flexible container */
.flex-container { display: flex; }

/* Grid - 2D layout system */
.grid-container { display: grid; }

/* None - Hidden from layout */
.hidden { display: none; }
```

### Positioning

```css
/* Static (default) */
.static { position: static; }

/* Relative - Positioned relative to normal position */
.relative {
  position: relative;
  top: 10px;
  left: 20px;
}

/* Absolute - Positioned relative to positioned parent */
.absolute {
  position: absolute;
  top: 0;
  right: 0;
}

/* Fixed - Positioned relative to viewport (sticky nav) */
.fixed {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 1000;
}

/* Sticky - Hybrid of relative and fixed */
.sticky {
  position: sticky;
  top: 0;
}
```

---

## Flexbox & Grid {#flexbox-grid}

### Flexbox (One-Dimensional)

```css
.flex-container {
  display: flex;
  
  /* Direction */
  flex-direction: row; /* row, column, row-reverse, column-reverse */
  
  /* Wrapping */
  flex-wrap: wrap; /* wrap, nowrap, wrap-reverse */
  
  /* Main axis alignment (horizontal in row) */
  justify-content: space-between;
  /* flex-start, flex-end, center, space-between, space-around, space-evenly */
  
  /* Cross axis alignment (vertical in row) */
  align-items: center;
  /* flex-start, flex-end, center, stretch, baseline */
  
  /* Multiple lines alignment */
  align-content: center;
  
  /* Gap between items */
  gap: 20px;
  row-gap: 10px;
  column-gap: 15px;
}

.flex-item {
  /* Growth/shrink */
  flex: 1; /* Shorthand for grow, shrink, basis */
  flex-grow: 1; /* How much to grow vs siblings */
  flex-shrink: 1; /* How much to shrink */
  flex-basis: 200px; /* Base size before growing/shrinking */
  
  /* Order */
  order: 2; /* Change visual order */
  
  /* Individual alignment */
  align-self: flex-start;
}
```

**Common Flexbox Patterns:**

```css
/* Centering */
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

/* Equal width columns */
.columns {
  display: flex;
  gap: 20px;
}
.column {
  flex: 1;
}

/* Sticky footer */
body {
  display: flex;
  flex-direction: column;
  height: 100vh;
}
footer {
  margin-top: auto;
}

/* Navigation bar */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.nav-right {
  margin-left: auto;
}
```

### CSS Grid (Two-Dimensional)

```css
.grid-container {
  display: grid;
  
  /* Define columns */
  grid-template-columns: 200px 1fr 150px;
  /* Using fr (fraction) units: 1fr takes remaining space */
  
  /* Define rows */
  grid-template-rows: auto 1fr auto;
  
  /* Auto-fit for responsive */
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  
  /* Gap between items */
  gap: 20px;
  
  /* Named grid areas */
  grid-template-areas:
    "header header header"
    "sidebar main sidebar"
    "footer footer footer";
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }

/* Grid item positioning */
.item {
  grid-column: 1 / 3; /* Start at column 1, end at column 3 */
  grid-row: 2; /* Place at row 2 */
  grid-column: 1 / -1; /* Span all the way to last column */
}
```

**Grid vs Flexbox:**

| Use Case | Best Choice |
|----------|------------|
| Main page layout | Grid |
| Navigation menu | Flexbox |
| Centering content | Flexbox |
| Dashboard layout | Grid |
| List items | Flexbox |
| Complex 2D layouts | Grid |

---

## Responsive Design {#responsive}

### Media Queries

```css
/* Mobile first approach (best practice) */
.container {
  width: 100%;
  padding: 10px;
}

/* Small devices (tablets) */
@media (min-width: 640px) {
  .container {
    width: 640px;
  }
}

/* Medium devices */
@media (min-width: 768px) {
  .container {
    width: 750px;
  }
}

/* Large devices (desktops) */
@media (min-width: 1024px) {
  .container {
    width: 1000px;
  }
}

/* Extra large */
@media (min-width: 1280px) {
  .container {
    width: 1200px;
  }
}

/* Other media queries */
@media (max-width: 640px) { } /* Max width */
@media (orientation: landscape) { } /* Orientation */
@media (prefers-color-scheme: dark) { } /* Dark mode */
@media (prefers-reduced-motion: reduce) { } /* Accessibility */
@media print { } /* Print styles */
```

### Responsive Typography

```css
/* Fluid typography scales with viewport */
h1 {
  font-size: clamp(1.5rem, 5vw, 3rem);
  /* min: 1.5rem, preferred: 5% of viewport, max: 3rem */
}

p {
  font-size: clamp(1rem, 2vw, 1.25rem);
}

/* Responsive line height */
body {
  line-height: clamp(1.4, 1vw, 1.8);
}
```

### Responsive Images

```css
img {
  max-width: 100%;
  height: auto;
}

.responsive-image {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

---

## CSS Preprocessors {#preprocessors}

### Sass/SCSS

```scss
// Variables
$primary-color: #3498db;
$spacing: 1rem;
$breakpoint-mobile: 640px;

// Nesting
.card {
  padding: $spacing;
  
  .card-header {
    background: $primary-color;
    color: white;
  }
  
  &:hover {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  }
}

// Mixins
@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

.center-container {
  @include flex-center;
  height: 100vh;
}

// Functions
@function spacing($multiplier) {
  @return $spacing * $multiplier;
}

.large-padding {
  padding: spacing(2);
}

// Extends
%button-base {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.primary-btn {
  @extend %button-base;
  background: $primary-color;
}

// Media query mixin
@mixin responsive($breakpoint) {
  @media (max-width: $breakpoint) {
    @content;
  }
}

.responsive-text {
  font-size: 2rem;
  
  @include responsive($breakpoint-mobile) {
    font-size: 1rem;
  }
}
```

---

## Tailwind CSS {#tailwind}

### Setup & Configuration

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```javascript
// tailwind.config.js
module.exports = {
  content: [
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: '#3498db',
        secondary: '#2ecc71',
      },
      spacing: {
        '128': '32rem',
      },
    },
  },
  plugins: [],
}
```

### Utility-First Approach

```html
<!-- Traditional CSS -->
<div class="card">
  <h2 class="card-title">Title</h2>
  <p class="card-description">Description</p>
</div>

<!-- Tailwind (Utility-First) -->
<div class="bg-white rounded-lg shadow-md p-6">
  <h2 class="text-2xl font-bold mb-4">Title</h2>
  <p class="text-gray-600">Description</p>
</div>
```

### Essential Tailwind Classes

```html
<!-- Spacing -->
<div class="p-4 m-2 gap-6">Content</div>
<!-- p-4: padding 1rem, m-2: margin 0.5rem, gap-6: gap 1.5rem -->

<!-- Typography -->
<h1 class="text-4xl font-bold text-gray-900 leading-tight">
  Heading
</h1>

<!-- Colors -->
<div class="bg-blue-500 text-white border-red-300">Content</div>

<!-- Layout -->
<div class="flex justify-center items-center h-screen">
  <div class="grid grid-cols-3 gap-4 w-full max-w-4xl">
    Content
  </div>
</div>

<!-- Responsive -->
<div class="text-base sm:text-lg md:text-xl lg:text-2xl">
  Responsive text
</div>

<!-- States -->
<button class="bg-blue-500 hover:bg-blue-600 active:bg-blue-700 disabled:opacity-50">
  Click me
</button>

<!-- Dark mode -->
<div class="bg-white dark:bg-gray-900 text-black dark:text-white">
  Content
</div>
```

### Creating Reusable Components

```css
/* Using @apply to extract components */
@layer components {
  .btn {
    @apply px-4 py-2 rounded-lg font-semibold transition-colors;
  }
  
  .btn-primary {
    @apply btn bg-blue-500 text-white hover:bg-blue-600;
  }
  
  .btn-secondary {
    @apply btn bg-gray-200 text-gray-800 hover:bg-gray-300;
  }
  
  .card {
    @apply bg-white rounded-lg shadow-md p-6;
  }
}
```

### Responsive Design with Tailwind

```html
<!-- Mobile first, scales up -->
<div class="
  grid 
  grid-cols-1 
  sm:grid-cols-2 
  md:grid-cols-3 
  lg:grid-cols-4 
  gap-4
">
  <!-- 1 column on mobile, 2 on sm, 3 on md, 4 on lg -->
</div>

<!-- Container queries (new) -->
<div class="@container">
  <div class="@sm:flex @lg:gap-6">Content</div>
</div>
```

---

## Modern CSS Features {#modern-css}

### CSS Custom Properties (Variables)

```css
:root {
  --primary-color: #3498db;
  --spacing: 1rem;
  --border-radius: 8px;
}

.button {
  background: var(--primary-color);
  padding: var(--spacing);
  border-radius: var(--border-radius);
}

/* CSS Variables with fallback */
.box {
  color: var(--custom-color, blue);
}

/* Scoped variables */
.dark-theme {
  --primary-color: #2c3e50;
  --text-color: #ecf0f1;
}
```

### CSS Functions

```css
.adaptive {
  /* Responsive sizing */
  width: min(100%, 80rem);
  /* Minimum of 100% or 80rem */
  
  /* Maximum */
  margin: max(1rem, 5vw);
  
  /* Clamp */
  font-size: clamp(1rem, 2.5vw, 2rem);
}

.gradient {
  /* Multiple gradients */
  background: 
    linear-gradient(to right, red, blue),
    radial-gradient(circle, yellow, green);
}
```

### CSS Transitions & Animations

```css
/* Transitions */
.button {
  background: blue;
  transition: background 0.3s ease-in-out;
}

.button:hover {
  background: darkblue;
}

/* Animations */
@keyframes slide-in {
  from {
    transform: translateX(-100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

.element {
  animation: slide-in 0.5s ease-out forwards;
  animation-delay: 0.2s;
}
```

---

## Performance & Best Practices {#performance}

### CSS Performance

```css
/* ✅ DO: Use classes for styling */
.card { }

/* ❌ DON'T: Use ID selectors (high specificity) */
#card { }

/* ✅ DO: Use efficient selectors */
.button { }

/* ❌ DON'T: Use overly specific selectors */
body > div > .container > .card > button { }

/* ✅ DO: Group related styles */
.button {
  padding: 10px;
  border: none;
  background: blue;
}

/* ❌ DON'T: Repeat values */
.button { padding: 10px; }
.button { border: none; }
```

### CSS Optimization Tips

1. **Minimize HTTP requests** - Combine files
2. **Remove unused CSS** - Use tools like PurgeCSS (Tailwind does this)
3. **Minify CSS** - Use build tools
4. **Use CSS variables** - Reduce repetition
5. **Avoid `@import`** - Use `<link>` instead
6. **Optimize fonts** - Load only needed weights/characters
7. **Use shorthand** - `margin: 10px;` vs `margin-top: 10px;`

---

## Accessibility {#accessibility}

### Accessible CSS Practices

```css
/* Visible focus indicators */
button:focus-visible {
  outline: 2px solid #4A90E2;
  outline-offset: 2px;
}

/* Don't remove focus */
/* ❌ DON'T */
button:focus {
  outline: none;
}

/* ✅ DO */
button:focus {
  outline: 2px solid var(--primary-color);
}

/* Sufficient color contrast */
.text {
  color: #333333; /* Dark gray on white, good contrast */
}

/* Readable text */
body {
  font-size: 16px;
  line-height: 1.5;
  letter-spacing: 0.5px;
}

/* Respect motion preferences */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* Hide content from visual but not screen readers */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

---

## Best Practices Checklist

- [ ] Use semantic HTML with proper CSS
- [ ] Mobile-first responsive design
- [ ] Test on multiple devices and browsers
- [ ] Maintain sufficient color contrast (WCAG AA)
- [ ] Provide visible focus indicators
- [ ] Use rem/em for typography (scalable)
- [ ] Keep CSS DRY using variables and mixins
- [ ] Minimize specificity conflicts
- [ ] Optimize font loading
- [ ] Test performance with Lighthouse
- [ ] Use CSS Grid for complex layouts
- [ ] Use Flexbox for 1D layouts
- [ ] Implement dark mode support
- [ ] Document color palette and design tokens