# InputChanger

A small macOS menu bar app that remembers which keyboard input source you use in each app and switches to it automatically.

- Learns as you go: change the input source in an app, and it is used there next time
- Uses a default input source for every other app
- Shows the current app and language in the menu bar
- Needs no Accessibility permission and never sees what you type

## Install

```sh
brew install snizamaddinov/tap/inputchanger
open "$(brew --prefix inputchanger)/InputChanger.app"
```

Requires macOS 13 or later. Homebrew builds the app from source on your Mac.

## Use

Add at least two input sources in System Settings → Keyboard → Input Sources, then switch between them as usual.

From the menu you can pause automatic switching, choose the default input source, set or clear the one for the current app, and turn on **Start at Login**.

## Uninstall

Turn off **Start at Login**, quit the app, then run `brew uninstall inputchanger`.

## License

[MIT](LICENSE)
