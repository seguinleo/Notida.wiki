# How to write rich text with Markdown:

[Marked demo](https://marked.js.org/demo/)

## Titles:
``# title1``

``## title2``

``### title3``

## Bold text:
``**text**``

## Italic text:
``*text*``

## Strikethrough text:
``~~text~~``

## Lists:
```
- list
- list
- list
    - sublist
```

## Blockquotes:
``> text``

## Tables:
```
| a     | b     | c     |
|:------|:-----:|------:|
| 100   | 120   | 140   |
```

## Checkboxes:
```
- [ ] unchecked
- [x] checked
```

## Links:
``[text](https://URL)``

## Images:
``![alt](https://URL/img.png)``

to resize, use ``<img width="" height="">``

> [!NOTE]
> Not all images can be displayed, it depends on the security policy of the hosting site.

## Horizontal lines:
``___``

## Code:
### block: ```

### inline: ``

## Math expressions (katex)
``katex: $c = \pm\sqrt{a^2 + b^2}$``

```
$$
e^{i \theta} = \cos(\theta) + i \sin(\theta)
$$
```

# HTML5 is also supported!

``<small>``, ``<progress>``, ``<details>``, ``<mark>``, ``<kbd>``, etc.

> [!NOTE]
> Some ``video`` or ``audio`` require ``crossorigin`` attribute.

## CSS classes
``.bold``, ``.italic``, ``.underline``, ``.strikethrough``, ``.align-left``, ``.align-center``, ``.align-right``, ``.align-justify``, ``.float-left``, ``.float-right``, ``.d-block``, ``.d-grid``, ``.d-table``, ``.d-flex``, ``.d-inline-flex``, ``.d-inline``, ``.d-inline-block``, ``.d-none``, ``.justify-content-center``, ``.align-items-center``, ``.txt-red``, ``.txt-green``, ``.txt-blue``, ``.txt-pink``, ``.txt-yellow``, ``.txt-small``

## You can also use FontAwesome solid icons
``<i class="fa-solid fa-house"></i>``