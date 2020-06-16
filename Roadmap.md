
## Roadmap

It's early days for `revery` and we still have a lot of work ahead!

Some tentative work we need to do, in no particular order:

- UI Infrastructure
    - [x] Skia Integration
    - [x] Styles
    - [x] Focus Management
    - [x] Input handling
    - [ ] Gestures
    - [x] Transforms
    - [ ] Compositing / Container
    - [ ] zIndex / layers
- UI Components
    - [x] View
    - [x] Image
    - [x] Text
    - [x] Input
    - [x] Button
    - [x] Slider
    - [x] Checkbox
    - [x] ScrollView
    - [ ] Dropdown (we need to bring back)
- Native Integration
    - [ ] [Tray API](https://github.com/revery-ui/revery/issues/322)
    - [ ] [Dialog API](https://github.com/revery-ui/revery/issues/249)
    - [ ] [Menu API](https://github.com/revery-ui/revery/issues/250)
    - [x] Alert API
    - [ ] Native Text Input
- Accessibility
    - [ ] Windows: Integrate with MS Active Accessibility
    - [ ] OSX: Integrate with `NSAccessibility` APIs
    - [ ] Linux: Integrate with ATK 
    - [ ] JS: Accessibility via DOM elements
- Platform support
    - [x] Windows
    - [x] OSX
    - [x] Linux
    - [ ] Web (JS + Wasm) (we need to bring back)
- Mobile support
    - [-] Compilation to iOS (need to be merged): ![Revery examples app on IPhone](https://cdn.discordapp.com/attachments/235198962498273282/710602200761761802/EYAfti9XYAEPqcK.png)
    - [ ] Compilation to Android
- Developer Experience
    - [ ] Hot reloading (WIP)
    - [ ] 'Time travel' debugging across states
    - [ ] Integrated debugger
    - [ ] Integrated performance profiler
- Audio Support
    - [ ] Wav file playback
    - [ ] MP3 file playback
- Example app ideas
    - [x] [Quickstart](https://github.com/revery-ui/revery-quick-start) / Hello World
    - [x] Calculator
    - [x] Todo List
    - [ ] Hacker News Reader
    - [x] Flappy Bird
    - [ ] Minesweeper