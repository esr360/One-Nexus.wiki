It's important to distinguish between *styling* a module, and *structuring* a module with CSS. Styling a module in this context is to change its look and feel without altering position or layout.

To style a module, you can pass CSS values as configuration ([learn more about module configuration](#TODO)):

```js
{
    "myModule": {
        "height": "10px",
        "background-color": "#424242",
        "some-other-property": true
    }
}
```

##### CSS Output

```css
.myModule, [class*="myModule-"] {
    height: 10px,
    background-color: #424242
}
```

### Styling a component

> See the [`Components` section](Components#configuration)

### Styling a modifier

> See the [`Modifiers` section](Modifiers#configuration)