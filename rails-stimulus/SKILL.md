---
name: rails-stimulus
description: Write Stimulus controllers following 37signals patterns. Use when creating JavaScript controllers, handling user interactions, implementing copy-to-clipboard, auto-submit forms, dialogs, keyboard shortcuts, drag-and-drop, or any client-side behavior.
---

# Rails Stimulus Controllers - 37signals Patterns

Use this skill when writing Stimulus controllers in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### Design Rules
1. **Single responsibility** - One behavior per controller
2. **Configuration via values/classes** - `static values`, `static classes`
3. **Events for communication** - `this.dispatch("show")`
4. **Private methods with `#`** - `this.#handleSubmitEnd()`
5. **Small file size** - Most under 50 lines
6. **No dependencies** - Vanilla JS, no jQuery

### Example: Copy-to-Clipboard Controller
```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static values = { content: String }
  static classes = [ "success" ]

  async copy(event) {
    event.preventDefault()
    try {
      await navigator.clipboard.writeText(this.contentValue)
      this.element.classList.add(this.successClass)
    } catch {}
  }
}
```

### Example: Auto-Resize Textarea
```javascript
export default class extends Controller {
  static values = { minHeight: { type: Number, default: 0 } }

  connect() { this.resize() }

  resize() {
    this.element.style.height = "auto"
    const newHeight = Math.max(this.minHeightValue, this.element.scrollHeight)
    this.element.style.height = `${newHeight}px`
  }
}
```

### Common Reusable Controllers
- `toggle_class_controller.js` - Toggle CSS classes
- `auto_click_controller.js` - Auto-click on connect
- `element_removal_controller.js` - Remove element on action
- `hotkey_controller.js` - Keyboard shortcuts
- `dialog_controller.js` - Native `<dialog>` management
- `local_time_controller.js` - Format UTC in user timezone
