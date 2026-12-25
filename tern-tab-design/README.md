# Tab Design

Give each tab an icon and background that stay with it across splits, layout changes, and restarts.

![The horizontal tab bar with a mountain sunset on Roadmap and warning stripes on Deploy](docs/horizontal.png)

The [plugin and its editor](https://github.com/cmd8/tern-tab-design) live in a separate repository. This folder holds the guide and screenshots.

## Install

The native editor requires macOS and Apple's Command Line Tools.

```sh
tern plugin install github.com/cmd8/tern-tab-design
```

## Design a tab

Select the tab, press **⌘K**, and choose **Tab appearance: edit**. Drop an image into the editor, click to pick a file, or choose an emoji and a background pattern. Click **Apply** to save.

You can also press ⌘ twice to ask Carly to design several tabs at once.

> Give Roadmap a compass and a mountain sunset. Give Deploy a warning sign and yellow stripes on black.

<img src="docs/vertical.png" width="429" alt="The same designs on sidebar tabs alongside Metrics and Notes">

**Tab appearance: reset** in the command palette restores both defaults immediately. To clear only the icon or background, use the editor instead.
