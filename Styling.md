The context menu comes with good defaults for a dark context menu.  
It is still recommended to specify custom styles, there are these 3 stages of styling which are applied in this order:

1. Specific styles to a single context menu.
2. Global styles that apply to all context menus.
3. Default styles which are only used if no other style is specified

Besides the items argument you can also pass a argument called `style`, it is a object to specify the specific styles in a type-safe way.
Global styles are defined using CSS-Variables, these need to be set on the body.

## Menu

| Specific-key | description                      | Default   | CSS Variable name         |
| ------------ | -------------------------------- | --------- | ------------------------- |
| borderRadius | The border radius of the menu    | `0.25rem` | `--ctx-menu-borderRadius` |
| bgColor      | The background color of the menu | `#333`    | `--ctx-menu-bgColor`      |
| padding      | The padding of the menu          | `0.25rem` | `--ctx-menu-padding`      |
| gap          | The gap between the items        | `0.25rem` | `--ctx-menu-gap`          |
| minWidth     | The minimum width of the menu    | `5rem`    | `--ctx-menu-minWidth`     |
| maxHeight    | The maximum height of the menu   | `50%`     | `--ctx-menu-maxHeight`    |

### Button

| Specific-key | description                                        | Default   | CSS Variable name           |
| ------------ | -------------------------------------------------- | --------- | --------------------------- |
| gap          | The gap between the `precontent` and the `content` | `0.25rem` | `--ctx-button-gap`          |
| padding      | The padding of the button                          | `0.5rem`  | `--ctx-button-padding`      |
| bgColor      | The background color of the button                 | `#333`    | `--ctx-button-bgColor`      |
| bgColorHover | The background color of the button on hover        | `#444`    | `--ctx-button-bgColorHover` |
| color        | The text color of the button                       | `white`   | `--ctx-button-color`        |
| border       | The border of the button                           | `none`    | `--ctx-button-border`       |
| borderRadius | The border radius of the button                    | `0.25rem` | `--ctx-button-borderRadius` |
