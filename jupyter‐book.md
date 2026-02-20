# Links in Markdown

```
(mylink)=
# My Link Section
```

Then use via `[foo](mylink)`.

# Callout Boxes (Info, Warning, etc.)

Example:

    ```{admonition} Title
    :class: note
    Content here.
    ```

Example without title:

```
:::{tip}
Quick tip content.
:::
```

Classes:

| Class | Purpose |
|-------|----------|
| `note` | General note or info |
| `tip` | Helpful advice |
| `important` | Key point |
| `warning` | Caution or issue |
| `caution` | Proceed carefully |
| `attention` | Strong emphasis |
| `hint` | Small clue or guidance |
| `seealso` | Related material |
| `error` | Mistake or failure |
| `danger` | Critical warning |
