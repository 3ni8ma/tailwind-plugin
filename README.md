# @3ni8ma/tailwind-plugin

[![npm version](https://img.shields.io/npm/v/@3ni8ma/tailwind-plugin)](https://www.npmjs.com/package/@3ni8ma/tailwind-plugin)
[![license](https://img.shields.io/npm/l/@3ni8ma/tailwind-plugin)](LICENSE)
[![downloads](https://img.shields.io/npm/dm/@3ni8ma/tailwind-plugin)](https://www.npmjs.com/package/@3ni8ma/tailwind-plugin)

Additional utility classes for Tailwind CSS — glassmorphism, text gradients, glow effects, masks, and design tokens. One plugin, zero config, works with any Tailwind project.

## Why

Building glassmorphism from scratch means writing 10+ lines of backdrop-filter, rgba, and border properties every time. This plugin gives you `.glass`, `.glow-4`, `.text-gradient`, and more — drop-in classes that just work.

## Installation

```bash
npm install @3ni8ma/tailwind-plugin
```

## Usage

Add to your `tailwind.config.js`:

```js
import glassmorphism from '@3ni8ma/tailwind-plugin'

export default {
  plugins: [glassmorphism],
}
```

### Custom glow color

```js
import glassmorphism from '@3ni8ma/tailwind-plugin'

export default {
  plugins: [
    glassmorphism({ glowColor: '16, 185, 129' }), // emerald
  ],
}
```

## Utilities

### Glassmorphism

| Class | Effect |
|-------|--------|
| `.glass` | Frosted glass — light, subtle transparency |
| `.glass-dark` | Frosted glass — dark mode friendly |
| `.glass-strong` | Heavier blur + more opacity for emphasis |

```html
<div class="glass rounded-2xl p-6">
  <h2 class="text-gradient bg-gradient-to-r from-pink-500 to-violet-500">
    Frosted card
  </h2>
</div>
```

### Text

| Class | Effect |
|-------|--------|
| `.text-gradient` | Transparent fill — pair with any gradient background |
| `.text-gradient-animate` | Same, with a looping gradient-shift animation |
| `.text-shadow` | Subtle drop shadow |
| `.text-shadow-lg` | Heavier drop shadow |

```html
<h1 class="text-gradient bg-gradient-to-r from-cyan-500 to-blue-500 text-4xl font-bold">
  Gradient heading
</h1>
```

### Masks

| Class | Effect |
|-------|--------|
| `.mask-fade-bottom` | Fade out towards bottom |
| `.mask-fade-top` | Fade out towards top |
| `.mask-fade-sides` | Fade out on left and right edges |

```html
<img class="mask-fade-bottom w-full" src="hero.jpg" alt="" />
```

### Glow

Dynamic — uses Tailwind's spacing scale:

```html
<button class="glow-4 bg-blue-600 text-white px-6 py-3 rounded-lg">
  Glowing button
</button>
<button class="glow-8 bg-emerald-600 text-white px-6 py-3 rounded-lg">
  Bigger glow
</button>
```

### Extras

| Class | Effect |
|-------|--------|
| `.border-gradient` | Gradient border (pink → indigo → cyan) |
| `.noise` | Subtle noise texture overlay |
| `.backdrop-blur-sm` | 4px backdrop blur |
| `.backdrop-blur-lg` | 16px backdrop blur |
| `.backdrop-blur-xl` | 24px backdrop blur |

## License

MIT

<!-- ach: 2026-09-03 20:31:39 -->

<!-- ach: 2026-09-04 14:00:13 -->

<!-- ach: 2026-09-04 16:30:13 -->

<!-- ach: 2026-09-04 19:00:25 -->

<!-- ach: 2026-09-05 02:30:16 -->

<!-- ach: 2026-09-05 15:00:21 -->

<!-- ach: 2026-09-05 17:30:11 -->

<!-- ach: 2026-09-05 20:00:10 -->

<!-- ach: 2026-09-05 22:30:13 -->

<!-- ach: 2026-09-06 03:30:02 -->

<!-- ach: 2026-09-06 11:00:17 -->

<!-- ach: 2026-09-06 21:00:08 -->

<!-- ach: 2026-09-06 23:30:02 -->

<!-- ach: 2026-09-07 14:30:05 -->

<!-- ach: 2026-09-07 17:00:29 -->

<!-- ach: 2026-09-07 19:30:09 -->

<!-- ach: 2026-09-08 00:30:20 -->

<!-- ach: 2026-09-08 15:30:14 -->

<!-- ach: 2026-09-08 20:30:14 -->

<!-- ach: 2026-09-10 12:34:59 -->

<!-- ach: 2026-09-11 08:30:11 -->

<!-- ach: 2026-09-11 18:30:18 -->

<!-- ach: 2026-09-11 21:00:19 -->

<!-- ach: 2026-09-11 23:30:03 -->

<!-- ach: 2026-09-12 02:00:05 -->

<!-- ach: 2026-09-12 17:00:09 -->

<!-- ach: 2026-09-12 19:30:16 -->

<!-- ach: 2026-09-12 22:00:21 -->

<!-- ach: 2026-09-13 00:30:14 -->

<!-- ach: 2026-09-13 13:00:07 -->

<!-- ach: 2026-09-13 18:00:17 -->

<!-- ach: 2026-09-14 14:00:03 -->

<!-- ach: 2026-09-14 19:00:03 -->

<!-- ach: 2026-09-14 21:30:13 -->

<!-- ach: 2026-09-15 00:00:23 -->

<!-- ach: 2026-09-15 12:30:09 -->

<!-- ach: 2026-09-15 20:00:05 -->

<!-- ach: 2026-09-15 22:30:15 -->

<!-- ach: 2026-09-18 23:00:08 -->

<!-- ach: 2026-09-19 14:00:17 -->

<!-- ach: 2026-09-19 16:30:20 -->

<!-- ach: 2026-09-19 19:00:14 -->

<!-- ach: 2026-09-19 21:30:02 -->

<!-- ach: 2026-09-20 00:00:09 -->

<!-- ach: 2026-09-20 20:00:14 -->

<!-- ach: 2026-09-21 21:00:10 -->

<!-- ach: 2026-09-22 14:43:57 -->

<!-- ach: 2026-09-22 19:30:07 -->

<!-- ach: 2026-09-23 13:00:06 -->

<!-- ach: 2026-09-23 20:30:18 -->

<!-- ach: 2026-09-23 23:00:16 -->

<!-- ach: 2026-09-24 14:00:12 -->

<!-- ach: 2026-09-24 21:30:06 -->

<!-- ach: 2026-09-25 00:00:02 -->

<!-- ach: 2026-09-25 20:00:26 -->

<!-- ach: 2026-09-26 01:00:24 -->

<!-- ach: 2026-09-26 23:30:11 -->

<!-- ach: 2026-09-27 12:00:15 -->

<!-- ach: 2026-09-27 22:00:03 -->

<!-- ach: 2026-09-28 10:30:11 -->

<!-- ach: 2026-09-28 23:00:08 -->

<!-- ach: 2026-09-29 09:00:07 -->

<!-- ach: 2026-09-30 10:02:28 -->

<!-- ach: 2026-09-30 20:00:11 -->

<!-- ach: 2026-09-30 22:30:08 -->

<!-- ach: 2026-10-01 18:30:12 -->

<!-- ach: 2026-10-01 21:00:07 -->

<!-- ach: 2026-10-02 22:00:04 -->

<!-- ach: 2026-10-03 20:30:02 -->

<!-- ach: 2026-10-04 14:00:22 -->

<!-- ach: 2026-10-04 16:30:08 -->

<!-- ach: 2026-10-04 19:00:26 -->

<!-- ach: 2026-10-04 21:30:08 -->

<!-- ach: 2026-10-05 20:00:11 -->

<!-- ach: 2026-10-05 22:30:07 -->

<!-- ach: 2026-10-06 18:30:02 -->

<!-- ach: 2026-10-07 19:30:18 -->

<!-- ach: 2026-10-07 22:00:02 -->

<!-- ach: 2026-10-09 14:00:27 -->

<!-- ach: 2026-10-09 16:30:07 -->

<!-- ach: 2026-10-09 21:30:03 -->

<!-- ach: 2026-10-10 00:00:12 -->

<!-- ach: 2026-10-10 22:30:09 -->

<!-- ach: 2026-10-11 18:30:11 -->

<!-- ach: 2026-10-12 14:30:28 -->

<!-- ach: 2026-10-12 17:00:17 -->

<!-- ach: 2026-10-13 20:30:18 -->

<!-- ach: 2026-10-14 14:00:23 -->

<!-- ach: 2026-10-14 19:00:15 -->

<!-- ach: 2026-10-14 21:30:17 -->

<!-- ach: 2026-10-15 00:00:15 -->

<!-- ach: 2026-10-15 20:00:19 -->

<!-- ach: 2026-10-15 22:30:18 -->

<!-- ach: 2026-10-18 00:33:01 -->

<!-- ach: 2026-10-18 18:00:04 -->

<!-- ach: 2026-10-19 19:00:05 -->

<!-- ach: 2026-10-20 20:00:04 -->

<!-- ach: 2026-10-21 21:00:11 -->

<!-- ach: 2026-10-21 23:30:09 -->

<!-- ach: 2026-10-22 19:30:17 -->

<!-- ach: 2026-10-22 22:00:07 -->

<!-- ach: 2026-10-23 20:30:10 -->

<!-- ach: 2026-10-23 23:00:03 -->

<!-- ach: 2026-10-24 14:00:11 -->

<!-- ach: 2026-10-24 16:30:08 -->

<!-- ach: 2026-10-24 19:00:14 -->

<!-- ach: 2026-10-24 21:30:17 -->

<!-- ach: 2026-10-25 12:30:22 -->

<!-- ach: 2026-10-25 17:30:14 -->

<!-- ach: 2026-10-26 13:30:26 -->

<!-- ach: 2026-10-26 18:30:22 -->

<!-- ach: 2026-10-26 21:00:08 -->

<!-- ach: 2026-10-26 23:30:11 -->

<!-- ach: 2026-10-27 19:30:14 -->

<!-- ach: 2026-10-27 22:00:25 -->

<!-- ach: 2026-10-28 20:30:08 -->

<!-- ach: 2026-10-28 23:00:02 -->

<!-- ach: 2026-10-29 11:30:03 -->

<!-- ach: 2026-10-29 19:00:04 -->

<!-- ach: 2026-10-29 21:30:07 -->

<!-- ach: 2026-10-30 20:00:10 -->

<!-- ach: 2026-10-31 13:30:07 -->

<!-- ach: 2026-10-31 16:00:13 -->

<!-- ach: 2026-11-01 13:30:13 -->

<!-- ach: 2026-11-01 18:30:14 -->

<!-- ach: 2026-11-02 19:30:03 -->

<!-- ach: 2026-11-02 22:00:04 -->

<!-- ach: 2026-11-03 20:30:02 -->

<!-- ach: 2026-11-03 23:00:09 -->

<!-- ach: 2026-11-04 14:01:27 -->

<!-- ach: 2026-11-04 19:00:07 -->

<!-- ach: 2026-11-04 21:30:12 -->

<!-- ach: 2026-11-05 12:30:03 -->

<!-- ach: 2026-11-05 20:00:04 -->

<!-- ach: 2026-11-06 18:30:07 -->

<!-- ach: 2026-11-06 21:00:29 -->

<!-- ach: 2026-11-06 23:30:21 -->

<!-- ach: 2026-11-07 17:00:20 -->

<!-- ach: 2026-11-07 19:30:18 -->

<!-- ach: 2026-11-08 18:00:04 -->

<!-- ach: 2026-11-08 20:30:06 -->

<!-- ach: 2026-11-08 23:00:15 -->

<!-- ach: 2026-11-13 18:00:30 -->

<!-- ach: 2026-11-13 20:30:08 -->

<!-- ach: 2026-11-14 01:30:18 -->

<!-- ach: 2026-11-14 14:00:09 -->

<!-- ach: 2026-11-14 16:30:17 -->

<!-- ach: 2026-11-14 19:00:13 -->

<!-- ach: 2026-11-14 21:30:19 -->

<!-- ach: 2026-11-15 15:00:03 -->

<!-- ach: 2026-11-15 17:30:14 -->

<!-- ach: 2026-11-15 20:00:17 -->

<!-- ach: 2026-11-15 22:30:24 -->

<!-- ach: 2026-11-16 21:00:08 -->

<!-- ach: 2026-11-16 23:30:10 -->

<!-- ach: 2026-11-17 19:30:20 -->

<!-- ach: 2026-11-18 18:00:02 -->

<!-- ach: 2026-11-18 20:30:11 -->

<!-- ach: 2026-11-18 23:00:11 -->

<!-- ach: 2026-11-19 19:00:11 -->

<!-- ach: 2026-11-20 00:00:03 -->

<!-- ach: 2026-11-20 17:30:13 -->

<!-- ach: 2026-11-20 20:00:13 -->

<!-- ach: 2026-11-21 13:30:05 -->

<!-- ach: 2026-11-21 16:00:12 -->

<!-- ach: 2026-11-21 18:30:07 -->

<!-- ach: 2026-11-21 21:00:25 -->

<!-- ach: 2026-11-21 23:30:09 -->

<!-- ach: 2026-11-22 12:00:12 -->

<!-- ach: 2026-11-22 14:30:09 -->

<!-- ach: 2026-11-22 17:00:23 -->

<!-- ach: 2026-11-22 19:30:08 -->

<!-- ach: 2026-11-23 18:00:03 -->

<!-- ach: 2026-11-23 20:30:18 -->

<!-- ach: 2026-11-24 21:30:11 -->

<!-- ach: 2026-11-25 12:30:17 -->

<!-- ach: 2026-11-25 17:30:08 -->

<!-- ach: 2026-11-25 20:00:33 -->

<!-- ach: 2026-11-25 22:30:05 -->

<!-- ach: 2026-11-26 18:30:09 -->

<!-- ach: 2026-11-27 09:30:11 -->

<!-- ach: 2026-11-27 22:00:21 -->

<!-- ach: 2026-11-28 00:30:02 -->

<!-- ach: 2026-11-28 13:00:15 -->

<!-- ach: 2026-11-28 15:30:24 -->

<!-- ach: 2026-11-28 20:30:23 -->

<!-- ach: 2026-11-28 23:00:11 -->

<!-- ach: 2026-11-29 14:00:02 -->

<!-- ach: 2026-11-29 16:30:04 -->

<!-- ach: 2026-11-29 19:00:14 -->

<!-- ach: 2026-11-29 21:30:26 -->

<!-- ach: 2026-11-30 12:30:04 -->

<!-- ach: 2026-11-30 20:00:16 -->
