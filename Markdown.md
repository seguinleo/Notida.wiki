# How to write rich text with Markdown:

## New line:
Press Enter twice at the end of the line.

## Titles:
``# title1``
``## title2``
``### title3``

## Bold:
``**text**``

## Italic:
``*text*``

## Lists:
```
- list
- list
- list
    - sublist
```

## Checkbox:
```
- [ ] unchecked
- [x] checked
```

## Link:
``[text](https://URL)``

## Image:
``![alt](https://URL)``

Not all images can be displayed, it depends on the security policy of the hosting site (CORS).

## Horizontal line:
``___``

## Code:
### block:
```
`` ` ` ` ``
const handle = async (e) => {
  console.log(e);
};
`` ` ` ` ``
```
### inline:
```
` `
console.log("Hello!");
` `
```