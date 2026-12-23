# CSS reset 2027

## Box sizing

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

`box-sizing: border-box` makes width include both the padding and border, like Figma. Personally, this makes layout easier to reason about.

## Margin and padding wipe

```css
* {
  margin: 0;
  padding: 0;
}
```

I like to remove all spacing by deafult on headings, paragraphs, lists, form fields. Spacing is always intentional in that regard.

## Light and dark mode

`color-scheme: light dark` is used to tell the browser that the page should work in both appearnce modes. `light-dark` applies color depending on the system theme.

## Text size on mobile

`text-size-adjust: 100%` stops mobile browsers from enlarging text if the device rotates. Instad, text stays the size chosen.

## Font smoothing

`--webkit-font-smoothing: antialiased` makes text a little lighter and cleaner when viewed on a Mac.

## Kerning

`font-kerning: normal` enables normal kerning, tightening or loosening certain letter pairs like A and V. As a result, words look more even.

## Smooth scrolling

`scroll-behavior: smooth` animates jumps to in-page links, if the user has not asked for reduced motion.

## Body as a positioning base

`position: relative` on body gives absolutely placed elements a reliable parent to reference. Elements sit where you expect on the page.

## Full-height page

`min-block-size: 100 dvh` makes short page at least as tall as the current visible screen. This includes phones where the browser bar shows and hides.

Unlike `100vh`, which often leaves bottom buttons tucked behind responsive browser chrome.

## Line height

`line-height: 1.5` gives body text comfortable space between lines, so paragraphs are easier to read.

## Long strings wrap

`overflow-wrap: break-word` breaks long URLs and other unbroken text. They stay inside the page instead of pushing it wider than the screen.

## App stacking

`isolation: isolate` on `.root` keeps page content in its own layer. Popups rendered outside the app can sit on top without fighting z-index inside the page.

## Images and media

Images, video, canvas, and iframes become blocks, shrink to fit their container, and keep their shape. That removes the little gap browsers leave under images and stops media from overflowing.

## Iframe border

`border-style: none` removes the default frame around iframes.

## SVGs

`max-inline-size: 100%` keeps SVGs from growing wider than their container.

## Form fonts and color

Form fields inherit the page font and text color. Buttons and inputs stop looking like a different, smaller UI.

## Button chrome

Buttons lose the browser’s default background and border, show a pointer cursor, and do not highlight their label when clicked. You can style them from a blank control. `text-align: unset` lets them follow the surrounding text alignment.

## Disabled buttons

Disabled buttons, including ones marked with `data-disabled`, show a not-allowed cursor so they do not look clickable.

## Field chrome

Inputs, textareas, and selects lose the browser’s default background and border, same idea as the button reset.

## Growing textarea

The notes field grows as you type. It starts at least `2.5rem` tall and stops at `80dvh`, so a long note cannot fill the whole screen.

## Number spinners

The little up/down arrows on number inputs are hidden. Those fields look like normal text boxes.

## Hidden content

`[hidden]` stays hidden even if later CSS sets `display` on that element. `hidden="until-found"` is left alone so find-in-page can still reveal it.

## Hash link landing

`:target` adds space above the element a jump link lands on. The heading is not stuck against the top of the screen.

## Focus ring

`:focus-visible` keeps the browser’s keyboard focus outline and adds a small gap around the control, so the ring is easier to see.

## Headings

`text-wrap: balance` evens out heading lines. `text-box` trims extra space above and below the letters, so heading spacing looks tighter. `:where()` keeps these rules easy to override.

## Paragraphs

`text-wrap: pretty` avoids leaving one short word alone on the last line.

These rules load in the `reset` layer, so your later styles can override them without a specificity fight.
