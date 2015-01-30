# Background

In order to avoid layout bugs we should keep track of `z-index` CSS property of the important components we use.

# Components

| Name | CSS Selector | Style File |  z-index |
|------|--------------|----------|----------|
| CMS Toolbar | `.cms_toolbar` | cms.base.css | 999999 |
| Modal window | `.modal` | include-custom.less  | 10003 |
| Modal backdrop | `.modal-backdrop` | include-custom.less | 10002 |
| Fixed NavBar | `#navbar-wrapper.navbar-fixed` | include-navbar-wrapper.less | 10001 |
| Select2 Dropdowns | `.select2-drop` | select2.css | 9999 |
| Select2 Dropdown Mask | `.select2-drop-mask` | select2.css | 9998 |
