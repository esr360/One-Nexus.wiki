One-Nexus modules follow the naming convention `module_component-modifier`, and are created using [Synergy](https://github.com/esr360/Synergy).

> A module can have any number of modifiers applied

### HTML

```html
<div class="myModule-myModifier">...</div>
```

#### Applied to a component

```html
<div class="myModule">
    <div class="myModule_myComponent-myModifier'>...</div>
</div>
```

### React

> [More info](https://github.com/esr360/Synergy/wiki/Render-Components)

```jsx
<Module name='myModule' myModifier>...</Module>
```

#### Applied to a component

```jsx
<Module name='myModule'>
    <Component name='myComponent' myModifier>...</Component>
</Module>
```

### Sass

> [More info](https://github.com/esr360/Synergy/wiki/Sass-Mixin-–-Modifier)

```scss
@include module('myModule') {
    @include modifier('myModifier') {
        ...
    }
}
```

##### Output

```css
[class*="myModule-"][class*="-myModifier"] {
    ...
}
```

#### Applied to a component

```scss
@include module('myModule') {
    @include component('myComponent') {
        @include modifier('myModifier') {
            ...
        }
    }
}
```

##### Alternatively

```scss
@include module('myModule', (
    component('myComponent'): (
        modifier('myModifier'): (
            ...
        )
    )
));
```

##### Output

```css
[class*="myModule_myComponent-"][class*="-myModifier"] {
    ...
}
```

### JavaScript

> [More info](https://github.com/esr360/Synergy/wiki/JavaScript#method---modifiermodifier-operator)

```js
Synergy('myModule', myModule => {
    myModule.modifier('myModifier', () => {
        ...
    });
});
```

### Configuration

> Modifier styles can be applied by passing them via configuration ([learn more about module configuration](#TODO))

```js
{
    "myModule": {
        "modifier('myModifier')": {
            ...
        }
    }
}
```

##### Alternatively

```js
{
    "myModule": {
        "-myModifier": {
            ...
        }
    }
}
```