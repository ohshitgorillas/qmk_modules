# ohshitgorillas' QMK Community Modules

Welcome to my collection of custom QMK modules!

## Installation

These modules are designed to be easily added to any QMK userspace as a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules).

From the root of your QMK userspace repository, run the following commands:
```bash
git submodule add https://github.com/ohshitgorillas/qmk_modules.git modules/ohshitgorillas
git submodule update --init --recursive
```

This will add the modules to the `modules/ohshitgorillas` directory within your userspace. Then, you can enable individual modules in your `keymap.json`.

## Available Modules

### xcase

A module for replacing spaces with arbitrary delimiters as you type, making it incredibly easy to write in different code casing styles without interrupting your flow.

**Examples:**
- `enter_long_variable_names_in_snake_case`
- `orEvenCamelCase`
- `and-kebab-case-too`
- `or/even/use/arbitrary/delimiters/like/slashes`
- `youacanaevenareplaceaspacesawithaletters`
- `or—em—dashes—for—extra—long—kebab—case`
- `capsLOCKcanEVENbeYOURdelimiter`

For more details, see the [xcase repository](https://github.com/ohshitgorillas/qmk-xcase).

### spOngEmoCk

a mODuLe wHiCh rAnDoMlY caPiTaLiZeS leTtErS aS yOu tYpE lIkE iN thE spONgeBob mOckiNG mEmE.

Perfect for when you need to make a point, sarcastically.

More information is in the [SpongeMock repository](https://github.com/ohshitgorillas/spongemock).

### BadKeys

Break bad habits and train your muscle memory. `BadKeys` helps you avoid using certain keys or key combinations by emitting an audible alert whenever you press them. It's a great tool for weaning yourself off inefficient keys (like the arrow keys) and reinforcing better habits.

More information is in the [BadKeys README](badkeys/README.md).

### Callum Mods

One-shot modifiers with no timers, after Callum Oakley's design. Tap one and it applies to the next key; hold one and it is a plain modifier; tap one again to cancel it. Cmd and Ctrl follow a Ctrl/GUI swap, and the keys include a one-shot Hyper.

More information is in the [Callum Mods repository](https://github.com/ohshitgorillas/qmk-callummods).

### Gorilla Layers

Lock a layer on, as QMK's Layer Lock does, and its key flips back to the base layer while you hold it. Hold a layer and tap `GL_LOCK`, and the layer stays on; hold that layer's key and the base layer is back until you let go; tap `GL_LOCK` again to unlock. No timing involved.

More information is in the [Gorilla Layers repository](https://github.com/ohshitgorillas/qmk-gorilla-layers).

### Caps Message

Caps Lock that lasts until you press Enter. Tap `CAPSMSG`, type a whole message in capitals, and Enter sends it and turns Caps Lock off; Shift+Enter carries on.

More information is in the [Caps Message repository](https://github.com/ohshitgorillas/qmk-caps-message).
