## Usage

```js
<HelpDesk defaultTab="home">
    ...
</HelpDesk>
```

## Props

| Name              | Description                                              | Default | Required |
| ----------------- | -------------------------------------------------------- | ------- | -------- |
| `className`       |                                                          |         |          |
| `defaultExpanded` | Whether the help desk should be shown by default         |         |          |
| `defaultTab`      | The name of the tab to show initially                    |         |     ✓    |
| `onClose`         | Listen for when the help desk requests to close          |         |          |
| `onToggle`        | Listen for when the help desk requests to open or close  |         |          |