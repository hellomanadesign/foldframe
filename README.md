# Foldframe

Adapt your existing iPhone screens in Figma to **iPhone Duo**, the foldable iPhone with a cover display and a large inner display.

Foldframe keeps your phone layout and uses your own components and tokens. It builds three frames per screen: cover portrait (466×678), inner portrait (669×951) and inner landscape (951×669). It decides which screens should sit side by side on the inner display, such as a list and its detail, puts the bars where iPhone Duo puts them, and ends with a table of every screen whose layout changed and why.

## Install

**Claude app or claude.ai**

1. Download [foldframe-skill.zip](https://github.com/Hellomanadesign/foldframe/releases/latest/download/foldframe-skill.zip).
2. In Claude, go to **Customize → Skills**, choose to upload a skill, and select the ZIP. Don't unzip it first.
3. Turn the skill on, and connect the **Figma** connector under **Customize → Connectors** if you haven't already.

**Claude Code**

```
/plugin marketplace add Hellomanadesign/foldframe
/plugin install foldframe@hellomanadesign
```

This installs the skill and the Figma connector together.

## What you need

- The **Figma connector** in Claude. The plugin includes it; connect it with your own Figma account.
- **Edit access** to a Figma file that contains the "Safe Area Insets and Margins" section of Apple's iOS & iPadOS 27 Figma kit. The Figma connector can't read Community files, so duplicate Apple's kit to your drafts first.
- The screens to adapt, plus your design system library.

## Use it

Ask Claude something like:

> Adapt these screens to iPhone Duo. Source: <Figma link>. Design system: <library>. Duo reference: <your copy of the iOS 27 kit>.

Claude reads the kit, sorts each screen into a layout pattern, builds the frames in a Section per screen, checks them, and reports back. Optional extras: cover landscape, Split View windows, keyboard-open versions, and device bezel mockups.

## Data

Foldframe contains only instructions. It runs no code and sends no data anywhere itself. It works through the Figma connector, which reads and writes the Figma files you point it at, using your own Figma sign-in. Privacy: see [Figma's privacy policy](https://www.figma.com/legal/privacy/) for how Figma handles data sent through its connector.

## Credits

Built on Apple's Human Interface Guidelines ("Designing for iPhone Duo"), Apple's "Preparing your app for iPhone Duo" developer article, the WebKit "Safari 27.1" post, and the iOS & iPadOS 27 Figma kit. Not affiliated with or endorsed by Apple or Figma. iPhone is a trademark of Apple Inc.; Figma is a trademark of Figma, Inc.
