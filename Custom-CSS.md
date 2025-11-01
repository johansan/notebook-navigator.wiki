# Theme tips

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