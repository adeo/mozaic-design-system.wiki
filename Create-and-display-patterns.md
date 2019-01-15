# Create and display patterns

we added to markdown the ability to include react components.
one of them is Pattern
Patterns are a way to display living components, and the ability to show and copy the related code.
You can create patterns by creating a pattern folder using the folowing structure :

first create a directory where you want to create a pattern, for instance in `src/atoms/button`
add the `--` prefix to the directory name, so gatsby will know it should not create a menu item with it.

for exemple, create `src/pages/components/button/--buttonStd`

then, inside, create files (html, scss, and js) using the same name, they should all follow the same `[patternName].pattern.[ext]` naming convention

for exemple into `src/pages/components/button/:

```
--buttonStd (directory)
    buttonStd.pattern.html
    buttonStd.pattern.scss
    buttonStd.pattern.js
```

now, you can display it in your makdown file by instanciating a pattern :

```md
---
title: 'buttons'
order: 2
---

### here a standard button

<pattern path="src/pages/components/atoms/--button/button"></pattern>

### here another pattern

<pattern path="src/pages/components/atoms/--anotherPattern/anotherPattern"></pattern>
```

#### when using pattern, take in consideration the following :

- they are displayed in iframes, in order to be completly decoupled from the rest of the site
- scss is builded on the fly
- it's also in early stage of development, many options will follow
- it's intended to take the future Garden framework as source for scss