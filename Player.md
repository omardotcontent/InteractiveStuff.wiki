# Player

Represents the local player. Provides access to position, health, held items, movement state, world interaction, and sound playback.

---

## Functions

### World & Blocks

#### `getSteppingBlock()`
Returns the block the player is currently standing on.
- **Returns:** [`Block`](Block)

```rust
make block player.getSteppingBlock()
say block.getName()
```

---

#### `getNearbyBlocks(blockRadius)`
Returns all non-air blocks within a cubic radius around the player.
- **Parameters:**
  - `blockRadius` — `Integer` — Radius in blocks
- **Returns:** `List<Block>`

```rust
make blocks player.getNearbyBlocks(3)
say size(blocks)
```

---

#### `getTargetBlock()`
Returns the block the player is currently looking at, or `null` if not targeting a block.
- **Returns:** [`Block`](Block)

```rust
make target player.getTargetBlock()
check target != null do
    say target.getName()
end
```

---

#### `getWorld()`
Returns the current world the player is in.
- **Returns:** [`World`](World)

```rust
make world player.getWorld()
say world.getDimension()
```

---

### Position & Movement

#### `getPosition()`
Returns the player's current block position.
- **Returns:** [`Position`](Position)

```rust
make pos player.getPosition()
say pos.toString()
```

---

#### `getVelocityX()`
Returns the player's velocity along their local forward/backward axis (relative to yaw).
- **Returns:** `Double`

#### `getVelocityY()`
Returns the player's vertical velocity. Returns `0.0` during standard gravity fall.
- **Returns:** `Double`

#### `getVelocityZ()`
Returns the player's velocity along their local left/right axis (relative to yaw).
- **Returns:** `Double`

```rust
debugText("vX: " + player.getVelocityX())
debugText("vY: " + player.getVelocityY())
debugText("vZ: " + player.getVelocityZ())
```

---

#### `getCameraPitchVelocity()`
Returns the rate of change of the camera's pitch (vertical look speed).
- **Returns:** `Float`

#### `getCameraYawVelocity()`
Returns the rate of change of the camera's yaw (horizontal look speed).
- **Returns:** `Float`

```rust
make item player.getMainHandItem()
item.rotateX(player.getCameraPitchVelocity() * 2)
item.rotateY(player.getCameraYawVelocity() * 2)
```

---

#### `getEyePosX()`
Returns the X coordinate of the player's eye position.
- **Returns:** `Double`

#### `getEyePosY()`
Returns the Y coordinate of the player's eye position.
- **Returns:** `Double`

#### `getEyePosZ()`
Returns the Z coordinate of the player's eye position.
- **Returns:** `Double`

```rust
debugText("Eye: " + player.getEyePosX() + ", " + player.getEyePosY() + ", " + player.getEyePosZ())
```

---

#### `getHeadYaw()`
Returns the player's current head yaw (horizontal rotation in degrees).
- **Returns:** `Double`

```rust
debugText("Head yaw: " + player.getHeadYaw())
```

---

#### `getDamageTiltYaw()`
Returns the yaw direction of the most recent damage tilt effect.
- **Returns:** `Double`

---

#### `getStepHeight()`
Returns the player's step height (how tall a block they can step up without jumping).
- **Returns:** `Double`

---

### Stats

#### `getHealth()`
Returns the player's current health.
- **Returns:** `Double`

#### `getFoodLevel()`
Returns the player's current food/hunger level (0–20).
- **Returns:** `Double`

#### `getSaturationLevel()`
Returns the player's current saturation level.
- **Returns:** `Double`

#### `getNauseaIntensity()`
Returns the current nausea effect intensity.
- **Returns:** `Float`

#### `getExperienceLevel()`
Returns the player's current experience level.
- **Returns:** `Integer`

#### `getExperienceProgress()`
Returns the player's progress toward the next experience level (0.0–1.0).
- **Returns:** `Double`

#### `getMoodPercentage()`
Returns the player's current mood percentage (used for cave ambience sounds).
- **Returns:** `Float`

#### `getPermissionLevel()`
Returns the player's current operator permission level (0–4).
- **Returns:** `Integer`

#### `getMountJumpStrength()`
Returns the jump strength of the player's current mount.
- **Returns:** `Float`

#### `getGamemode()`
Returns the player's current gamemode as a string.
- **Returns:** `String` — e.g. `"survival"`, `"creative"`

```rust
debugText("HP: " + player.getHealth())
debugText("Food: " + player.getFoodLevel())
debugText("XP Level: " + player.getExperienceLevel())
debugText("Gamemode: " + player.getGamemode())
```

---

#### `getArmor()`
Returns the player's current total armor value.
- **Returns:** `Integer`

```rust
debugText("Armor: " + player.getArmor())
```

---

#### `getItemUseTime()`
Returns how many ticks the player has been using their current item.
- **Returns:** `Integer`

#### `getItemUseTimeLeft()`
Returns how many ticks remain before the player finishes using their current item.
- **Returns:** `Integer`

```rust
debugText("Use time: " + player.getItemUseTime())
debugText("Use time left: " + player.getItemUseTimeLeft())
```

---

#### `getLuck()`
Returns the player's current luck attribute value.
- **Returns:** `Float`

---

#### `getAbsorptionAmount()`
Returns the player's current absorption (bonus health) amount.
- **Returns:** `Float`

#### `getMaxAbsorption()`
Returns the player's maximum absorption amount.
- **Returns:** `Float`

```rust
debugText("Absorption: " + player.getAbsorptionAmount() + " / " + player.getMaxAbsorption())
```

---

#### `getStuckArrowCount()`
Returns the number of arrows currently stuck in the player.
- **Returns:** `Integer`

#### `getStingerCount()`
Returns the number of bee stingers currently stuck in the player.
- **Returns:** `Integer`

```rust
debugText("Arrows: " + player.getStuckArrowCount())
debugText("Stingers: " + player.getStingerCount())
```

---

#### `getScaleFactor()`
Returns the player's scale factor (used for size-affecting effects).
- **Returns:** `Float`

#### `getScale()`
Returns the player's current scale.
- **Returns:** `Float`

```rust
debugText("Scale: " + player.getScale())
```

---

### Held Items

#### `getActiveItem()`
Returns the item currently being used (e.g. while eating or drawing a bow).
- **Returns:** [`ItemModel`](ItemModel)

#### `getMainHandItem()`
Returns the item in the player's main hand.
- **Returns:** [`ItemModel`](ItemModel)

#### `getOffHandItem()`
Returns the item in the player's off hand.
- **Returns:** [`ItemModel`](ItemModel)

#### `getBlockingItem()`
Returns the item currently being used to block (e.g. a shield being held up).
- **Returns:** [`ItemModel`](ItemModel)

```rust
make blocking player.getBlockingItem()
check blocking != null do
    debugText("Blocking with: " + blocking.getName())
end
```

---

#### `getWeaponItem()`
Returns the item considered the player's active weapon.
- **Returns:** [`ItemModel`](ItemModel)

```rust
debugText("Weapon: " + player.getWeaponItem().getName())
```

---

#### `getPickBlockItem()`
Returns the item that would be picked when using pick-block (middle-click).
- **Returns:** [`ItemModel`](ItemModel)

```rust
debugText("Pick block item: " + player.getPickBlockItem().getName())
```

---

#### `isMainHand(item)`
Returns whether the given `ItemModel` is in the main hand.
- **Parameters:**
  - `item` — [`ItemModel`](ItemModel)
- **Returns:** `Boolean`

#### `isOffHand(item)`
Returns whether the given `ItemModel` is in the off hand.
- **Parameters:**
  - `item` — [`ItemModel`](ItemModel)
- **Returns:** `Boolean`

#### `isHoldingItem(itemId)`
Returns whether the player is holding an item with the given ID in either hand.
- **Parameters:**
  - `itemId` — `String`
- **Returns:** `Boolean`

```rust
check player.isHoldingItem("minecraft:diamond_sword") do
    make item player.getMainHandItem()
    item.setColor(100, 180, 255)
end
```

---

### Movement State

#### `isSwimming()`
Returns whether the player is swimming.
- **Returns:** `Boolean`

#### `isSprinting()`
Returns whether the player is sprinting.
- **Returns:** `Boolean`

#### `isSneaking()`
Returns whether the player is sneaking.
- **Returns:** `Boolean`

#### `isInSneakingPose()`
Returns whether the player is in a sneaking pose (visual).
- **Returns:** `Boolean`

#### `isCrawling()`
Returns whether the player is crawling.
- **Returns:** `Boolean`

#### `isClimbing()`
Returns whether the player is climbing (e.g. ladder or vine).
- **Returns:** `Boolean`

#### `isDescending()`
Returns whether the player is descending (e.g. on a ladder).
- **Returns:** `Boolean`

#### `isHoldingOntoLadder()`
Returns whether the player is holding onto a ladder.
- **Returns:** `Boolean`

#### `isOnGround()`
Returns whether the player is on the ground.
- **Returns:** `Boolean`

#### `isOnRail()`
Returns whether the player is on a rail.
- **Returns:** `Boolean`

#### `isJumping()`
Returns whether the player is currently jumping.
- **Returns:** `Boolean`

#### `isRiding()`
Returns whether the player is riding an entity.
- **Returns:** `Boolean`

#### `isRidingJumpable()`
Returns whether the player is riding a mount that can jump.
- **Returns:** `Boolean`

#### `isFlyingVehicle()`
Returns whether the player is in a flying vehicle.
- **Returns:** `Boolean`

#### `shouldSlowDown()`
Returns whether the player's movement should be slowed (e.g. in a cobweb or powder snow).
- **Returns:** `Boolean`

#### `isHorizontalCollision()`
Returns whether the player is colliding with a block horizontally.
- **Returns:** `Boolean`

#### `isAutoJumpEnabled()`
Returns whether auto-jump is enabled.
- **Returns:** `Boolean`

```rust
make item player.getMainHandItem()
check player.isSprinting() do
    item.translate(0, 0, -0.05)
end
check player.isSneaking() do
    item.translateY(-0.1)
end
check player.isJumping() do
    item.translateY(0.1)
end
```

---

### Player Status

#### `isFirstPerson()`
Returns whether the player is currently in first-person perspective.
- **Returns:** `Boolean`

```rust
check player.isFirstPerson() do
    make item player.getMainHandItem()
    item.translateY(-0.05)
end
```

---

#### `isInLava()`
Returns whether the player is in lava.
- **Returns:** `Boolean`

#### `isInFluid()`
Returns whether the player is in any fluid.
- **Returns:** `Boolean`

#### `isTouchingWater()`
Returns whether the player is touching water.
- **Returns:** `Boolean`

#### `isSubmergedInWater()`
Returns whether the player is fully submerged in water.
- **Returns:** `Boolean`

#### `isOnFire()`
Returns whether the player is on fire.
- **Returns:** `Boolean`

#### `isFireImmune()`
Returns whether the player is immune to fire damage.
- **Returns:** `Boolean`

#### `isFrozen()`
Returns whether the player is frozen (in powder snow).
- **Returns:** `Boolean`

#### `isInsideWall()`
Returns whether the player is clipping inside a block.
- **Returns:** `Boolean`

#### `isAtCloudHeight()`
Returns whether the player is at cloud height.
- **Returns:** `Boolean`

#### `isBlocking()`
Returns whether the player is blocking with a shield.
- **Returns:** `Boolean`

#### `isUsingItem()`
Returns whether the player is currently using an item.
- **Returns:** `Boolean`

#### `isUsingRiptide()`
Returns whether the player is currently using a riptide trident.
- **Returns:** `Boolean`

#### `isUsingSpyglass()`
Returns whether the player is currently using a spyglass.
- **Returns:** `Boolean`

#### `isGlowing()`
Returns whether the player has the glowing effect (server-side).
- **Returns:** `Boolean`

#### `isGlowingLocal()`
Returns whether the player is glowing locally (client-side).
- **Returns:** `Boolean`

#### `isPushable()`
Returns whether the player can be pushed by other entities.
- **Returns:** `Boolean`

#### `isPushedByFluids()`
Returns whether the player is pushed by fluid currents.
- **Returns:** `Boolean`

#### `isInvulnerable()`
Returns whether the player is currently invulnerable.
- **Returns:** `Boolean`

#### `isCamera()`
Returns whether the player is the current camera entity.
- **Returns:** `Boolean`

#### `isMainPlayer()`
Returns whether this is the main/local player.
- **Returns:** `Boolean`

#### `showsDeathScreen()`
Returns whether the player would show the death screen upon dying.
- **Returns:** `Boolean`

#### `isLimitedCraftingEnabled()`
Returns whether limited crafting is enabled for this player.
- **Returns:** `Boolean`

#### `isDead()`
Returns whether the player is dead.
- **Returns:** `Boolean`

#### `isBaby()`
Returns whether the player is in baby form.
- **Returns:** `Boolean`

#### `canBreatheInWater()`
Returns whether the player can breathe underwater (e.g. via a helmet enchantment or effect).
- **Returns:** `Boolean`

#### `hasLandedInFluid()`
Returns whether the player has just landed in a fluid.
- **Returns:** `Boolean`

#### `canTakeDamage()`
Returns whether the player is currently able to take damage.
- **Returns:** `Boolean`

#### `isPartOfGame()`
Returns whether the player entity is considered an active part of the game world.
- **Returns:** `Boolean`

#### `shouldSwimInFluids()`
Returns whether the player should swim when in fluids.
- **Returns:** `Boolean`

#### `hasNoDrag()`
Returns whether the player has no drag applied (no velocity dampening from fluids or air).
- **Returns:** `Boolean`

```rust
make item player.getMainHandItem()
check player.isOnFire() do
    item.setColor(255, 80, 0)
end
check player.isFrozen() do
    item.setColor(150, 220, 255)
end
check player.isSubmergedInWater() do
    item.setOpacity(0.7)
end
```

---

### Sound

#### `playSound(soundId, volume, pitch)`
Plays a sound at the player's position.
- **Parameters:**
  - `soundId` — `String` — Namespaced sound ID (e.g. `"minecraft:entity.experience_orb.pickup"`)
  - `volume` — `Double`
  - `pitch` — `Double`

#### `playSound(sound)`
Plays a [`Sound`](Sound) object at the player's position.
- **Parameters:**
  - `sound` — [`Sound`](Sound)

#### `playSoundWorld(position, soundId, volume, pitch)`
Plays a sound at a specific world position.
- **Parameters:**
  - `position` — [`Position`](Position)
  - `soundId` — `String`
  - `volume` — `Double`
  - `pitch` — `Double`

#### `playSoundWorld(position, sound)`
Plays a [`Sound`](Sound) object at a specific world position.
- **Parameters:**
  - `position` — [`Position`](Position)
  - `sound` — [`Sound`](Sound)

```rust
~ Play a simple sound on the player
player.playSound("minecraft:entity.experience_orb.pickup", 1.0, 1.0)

~ Play using a Sound object
make pos new Position(0, 64, 0)
make snd new Sound("minecraft:block.note_block.harp", 1.0, 1.2, pos)
player.playSound(snd)

~ Play at a world position
player.playSoundWorld(player.getPosition(), "minecraft:ambient.cave", 0.5, 1.0)
```