## UI Components

### rect

You can create a basic rectangle using the following syntax
```js
rect(width,height,radius)
```

Style Parameters
```
border_color     (hex)
border_weight    (number)
fill_color       (hex)
filled           (bool)
```

### text

Render a text element.
```js
text(txt,size)
```

## Styling any Ui component

Using the style command, you can set any style parameter for elements
```
style {
  border_color = #fff
  border_weight = 5
  fill = true
}

rect(100,100,10)
```