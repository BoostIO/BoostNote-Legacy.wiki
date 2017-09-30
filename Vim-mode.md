You can use Vim keymap.

# Setting
`Preferences` -> `UI` -> `Editor Keymap`

![image](https://user-images.githubusercontent.com/11307908/31042494-8656dc28-a5e4-11e7-9eb9-17fbcc5a084a.png)

Don't forget to restart Boostnote.

# Specifications
## :q to escape from Edit mode
`:q`, `:qw`, `:wq` and `:q!` are available to escape from Edit mode.

![f76f1b74be813ee10f631b1cd41486d0](https://user-images.githubusercontent.com/11307908/30750823-703cde58-9ff2-11e7-8da6-236fbe3a7c0d.gif)

ref: https://github.com/BoostIO/Boostnote/pull/885

## Custom keymaps
You can customize your keymaps, but it's not actually supported. If you want to map `jj` as `Esc`, run the script below on the developer console.

```js
CodeMirror.Vim.map('jj', '<Esc>', 'insert')
```

![image](https://user-images.githubusercontent.com/11307908/31042550-b8555adc-a5e5-11e7-9c42-6485eab82b5f.png)

I'll implement an easier way in `Preferences`.

# note
There's no way to share yank and clipboard for now.