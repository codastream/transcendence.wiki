# Tailwind

## Presentation

Tailwind CSS is a CSS framework. It provides utility classes that map directly to CSS properties.

> [!NOTE]
> It differs from semantic frameworks (like Bootstrap) that provide pre-styled components

**Key Benefits for this project:**
* **Speed:** Rapid UI prototyping and development (especially with Vite hot reload)
* **Consistency:** Configuration file allows the theme to remain consistent across the application.
* **Bundle Size:** When configured correctly, Tailwind purges unused CSS in production

## Setup

```bash
npm install -D tailwindcss postcss autoprefixer
```

Generate the configuration file

```bash
npx tailwindcss init -p
```

### Configuration

> [!IMPORTANT]
> Configuring "content" with all template pages (.tsx, ...) allows Tailwind to tree-shake unused styles

### Directives

Add directives to the main global CSS file

```css
@import 'tailwindcss';
```


## Syntax
The syntax generally follows the format: `{property}-{value/scale}` or `{state}:{property}-{value}`

> [!NOTE] 
> Pseudo classes (`:`) and pseudo-elements (`::`) have specific prefixes

### Important categories

| Category | Prefix Examples | Description |
| :--- | :--- | :--- |
| **Layout** | `flex`, `grid`, `block`, `hidden` | Controls display type and layout systems. |
| **Spacing** | `m-` (margin), `p-` (padding) | Controls whitespace. Uses a scale (e.g., `p-4` = 1rem). |
| **Sizing** | `w-` (width), `h-` (height) | Controls element dimensions. |
| **Typography** | `text-`, `font-`, `leading-` | Controls font size, weight, and line height. |
| **Borders** | `border-`, `rounded-` | Controls border width, color, and border-radius. |
| **Effects** | `shadow-`, `opacity-` | Adds box shadows and transparency. |
| **Pseudo-classes** | `:hover`, `:focus`, `:active`, `:required`, `:disabled` | Style according to state |

## Colors

- default color palette : `slate`, `gray`, ..
- opacity modifier : `bg-red-500/50`

## Responsive design

- *mobile-first* approache : Utility classes apply to the smallest breakpoint by default.

**Breakpoints prefixes**
* `sm`: 640px
* `md`: 768px
* `lg`: 1024px
* `xl`: 1280px
* `2xl`: 1536px

## Theme and customization

in `tailwind.config.js`

- we can overwrite default values
- `extend` allows adding new `colors`, `spacing` .. classes

### Custom styles

```html
<div class="top-[117px] bg-[#bada55]">
  Precise positioning
</div>
```

#### `@layer` directive

- ensure proper cascade order
- help reduce size of class

<details markdown="1">
<summary>Example</summary>

```css
@layer components {
  .btn-primary {
    @apply py-2 px-4 bg-blue-500 text-white font-semibold rounded-lg shadow-md hover:bg-blue-700 focus:outline-none;
  }
}
```

</details>

## Do's & Don'ts

| ✅ Do | ❌ Don't |
| :--- | :--- |
| Use `theme.extend` to add custom colors or spacing. | Hardcode hex colors repeatedly in your components (e.g., `text-[#123456]`). |
| Extract repeating patterns into reusable Components (in React) rather than CSS classes. | Use `@apply` for everything just to make things "look like" standard CSS. |
| Use the standard spacing scale (`p-4`, `m-2`) for consistency. | Use arbitrary values (`p-[13px]`) unless absolutely necessary for pixel-perfect design. |
| Rely on the `flex` and `grid` utilities for layout. | Use absolute positioning or floats for main structural layout. |

## Resources

| Type | Resource | Notes |
| :---: | :--- | :--- |
| 📄 | [Official Documentation](https://tailwindcss.com/docs) | The primary source of truth. |
| ⚡ | [Tailwind Cheat Sheet](https://nerdcave.com/tailwind-cheat-sheet) | Interactive search for class names. |
| 🎥 | [Tailwind Labs YouTube](https://www.youtube.com/c/TailwindLabs) | Official tutorials and "Best Practices" series. |
