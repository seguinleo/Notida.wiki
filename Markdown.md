# How to write rich text with Markdown/HTML:

## Title:
``# title1`` or ``<h1>``

``## title2`` or ``<h2>``

``### title3`` or ``<h3>``

## Italic:
``*text*``

## Strikethrough:
``~~text~~``

## Highlight:
``<mark>text</mark>``

## Small text:
``<small>text</small>``

## Maths:
``<var>a<sup>2</sup></var> + <var>b<sup>2</sup></var> = <var>c<sup>2</sup></var>``

## Progress bar:
``<progress max="100" value="10">10%</progress>``

## Details:
```
<details>
  <summary>Details</summary>
  text
</details>
```

## Lists:
```
- list
- list
- list
    - sublist
```

## Table:
```
| a     | b     | c     |
|:------|:-----:|------:|
| 100   | 120   | 140   |
```

## Checkbox:
```
- [ ] unchecked
- [x] checked
```

## Link:
``[text](https://URL)``

## Image:
``![alt](https://URL =100x80)``

> [!NOTE]
> Not all images can be displayed, it depends on the security policy of the hosting site (CORS).

## Horizontal line:
``___`` or ``<hr>``

## Code:
### block: ```

### inline: ``

> [!NOTE]
> The following HTML tags are disabled: ``?xml, !doctype, audio, base, body, button, canvas, comment, div, embed, footer, form, head, header, html, iframe, link, listing, main, map, marquee, math, meta, nav, noscript, object, output, plaintext, script, search, section, select, style, textarea, title, video, xmp``

# CSS Classes
``.italic, .underline, .strikethrough, .align-left, .align-center, .align-right, .align-justify``