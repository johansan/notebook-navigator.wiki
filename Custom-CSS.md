# Theme tips

## Configure background color separately for desktop and mobile

Thanks to @greetclammy you can use the following CSS snippet to configure background differently for desktop and mobile.
See https://github.com/johansan/notebook-navigator/issues/469

```
body {
  --nn-theme-list-bg: var(--background-secondary);
  --nn-theme-list-header-bg: var(--background-secondary);
}

body.is-mobile.theme-light {
  --nn-theme-mobile-nav-bg: var(--background-primary);
  --nn-theme-list-bg: var(--background-primary);
  --nn-theme-list-header-bg: var(--background-primary);
}

body.is-mobile.theme-dark {
  --nn-theme-mobile-nav-bg: var(--background-secondary);
  --nn-theme-list-bg: var(--background-secondary);
  --nn-theme-list-header-bg: var(--background-secondary);
}
```

## Retroma theme

If you use the Obsidian [Retroma theme](https://github.com/emarpiee/Retroma) you might want to use the following snippet to add padding to Notebook Navigator panes so the padding effect of the skin gets enough space:

```
.nn-split-container.nn-orientation-vertical .nn-list-pane {
  margin-top: 8px !important; 
}
.nn-navigation-pane .nn-pane-header,
.nn-list-pane .nn-pane-header {
  margin-bottom: 8px !important;
}
```

<img width="271" height="88" alt="image" src="https://github.com/user-attachments/assets/9f20da06-4c25-4b65-b31e-9f8f5354396c" />


Thank you to @mattsigal for the CSS snippet. See more at https://github.com/johansan/notebook-navigator/issues/470