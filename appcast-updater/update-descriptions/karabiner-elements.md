- ✨ New Features
    - Added Russian (ru) translations. (Thanks to @Snowman833)
- ⚡️ Improvements
    - Unified the event remapping pipeline to improve edge cases involving chained remaps, modifier handling, and device disconnections.
- 📝 Notes
    - Caps Lock in `to.modifiers` now affects only matching in later rules.
      It does not send a Caps Lock key event to macOS.
      Specifying `"key_code": "caps_lock"` directly in a `to` event still sends a Caps Lock key event as before.
