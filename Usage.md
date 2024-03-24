It is very easy to create a a contextmenu:

```svelte
<script>
  import { contextMenu } from 'svelte-context-action';
</script>

<div
    use:contextMenu={{
        items: [
            {
                type: 'button',
                content: 'Hello world',
                callback: () => window.alert('hi')
            },
            {
                type: 'button',
                content: 'Hi 1',
                callback: () => window.alert('hi')
            },
            {
                type: 'divider'
            },
            {
                type: 'button',
                content: 'Hi 2',
                callback: () => window.alert('hi')
            }
        ],
    }}
>
    Right click me!
</div>
```
## Parts

in the items parameter you need to specify the items of the context menu. There are these types of items available:

### Button

To use a button specify the type as `button` just as in the example above, a button needs content which is a string and a callback which will be executed when the button is pressed. Optionally you can pass `precontent` as a normal DOM-Element, a example use case for such precontent might be to pass an icon before the content.

### Divider

A divider only needs a type of `divider` as it can be seen in the example above.

### Future plans

In the future there will be also a link and custom type.