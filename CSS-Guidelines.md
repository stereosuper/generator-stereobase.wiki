# Formatting

- Use tabs (4 spaces) for indentation
- Prefer dashes over camelCasing, underscore or PasalCasing in class names
- Try not to use ID selectors: they should be used only for JS purpose
- In properties, put a space after, but not before, the : character.
- Put closing braces } of rule declarations on a new line
- Put blank lines between rule declarations

**Bad**

`.avatar{`
    `border-radius:50%;`
    `border:2px solid white; }`
`#lol-no {`
  `// ...`
`}`

**Good**

`.avatar{`
  `border-radius: 50%;`
  `border: 2px solid white;`
`}`

# Comments

- Prefer line comments (// in Sass-land) to block comments.
- Prefer comments on their own line. Avoid end-of-line comments.
- Write detailed comments for code that isn't self-documenting:
    - Uses of z-index
    - Compatibility or browser-specific hacks