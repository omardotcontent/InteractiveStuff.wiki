# Key

Provides utility functions for working with Minecraft translation keys.

---

## Functions

### `getTranslatedKey(key)`
Returns the translated display text for a given translation key in the current game language.
- **Parameters:**
  - `key` — `String` — A Minecraft translation key (e.g. `"item.minecraft.diamond_sword"`)
- **Returns:** `String`

```rust
make keyHelper new Key()
make name keyHelper.getTranslatedKey("item.minecraft.diamond_sword")
say name
~ Output: "Diamond Sword"  (in English)
```