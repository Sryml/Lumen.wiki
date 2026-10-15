## BODLoader

The directories and subdirectories of asset MODs must not contain spaces.

## B_PyEntity (Object)

**o.Rel2AbsPoint4Anchor(x, y, z, anchor)**

- Converts the anchor's local coordinates to world coordinates, similar to `Rel2AbsPoint`.

**o.Rel2AbsVector4Anchor(x, y, z, anchor)**

- Converts the anchor's local coordinates to world coordinates, similar to `Rel2AbsVector`.

**o.Abs2RelPoint4Anchor(x, y, z, anchor)**

- The inverse function of `Rel2AbsPoint4Anchor`.

**o.Abs2RelVector4Anchor(x, y, z, anchor)**

- The inverse function of `Rel2AbsVector4Anchor`.

**o.Data.Selectable**

- Sets whether the entity can be selected.

**o.Data.BreakFunc()**

- Callback function invoked when the entity breaks.

**o.Data.ThrowReleaseCallback(EntityName, EventName)**

- Callback function invoked when the entity is thrown.

**o.Data.Flying**

- Sets the flying flag, which is used to control fall detection.

## Breakings (Module)

**Breakings.SetBreakable(obj_name, life_time=0, max_life_time=0, hiddenobject="", max_hit_count=1)**

- Adds the `max_hit_count` parameter. The crate will break only after being hit the specified number of times.
- `hiddenobject` supports lists and tuples, allowing the crate to contain multiple hidden items.

## os (Module)

**os.makedirs(name, mode=0777, exist_ok=0)**

- Adds the `exist_ok` parameter.

**os.path.relpath(target_path, base_path=".")**

- Gets the relative path.

**os.path.abspath(path)**

- Gets the absolute path.

## Damage (Module)

**Damage.CheckRightHandToDrop**

- NPCs will no longer drop weapons when using a two-handed weapon or a shield with one hand.

**Damage.BreakMyShield**

- Improved compatibility: the entity can be removed normally even if it cannot be broken.

**Damage.BreakMySword**

- Improved compatibility: the entity can be removed normally even if it cannot be broken.

## Bladex (Module)

**Bladex.GetEntity**

- Improved robustness by allowing a `None` argument.

## AnimAux (Module)

- Supports pausing, interrupting, and looping animations.
- Supports interpolation of arbitrary attributes.
- Supports trigger events during runtime.
- Supports various callbacks.
- Includes a built-in entity tracking function.
- Built-in node handlers include:
  - Displacement
  - AngularDisplacement
  - Rotation
  - Scale
  - Alpha
  - SelfIlum
  - Intensity
  - AfterimageFX
  - FromTargetAttr

**Animation(
me,
Time2Live=0.0,
OnPlay=(None, ()),
OnPause=(None, ()),
OnComplete=(None, ()),
Timer="Timer60",
Destroy=0,
)**

- Creates an animation instance.

**Animation.run()**  
**Animation.Pause()**  
**Animation.Resume()**  
**Animation.Cancel()**  
**Animation.Reset()**

**Animation.AddEvent(time, callback: tuple[Callable, tuple])**

- Triggers an event while the animation is running.

**Animation.AddChannel(Loop=0, Time2Live=0.0, OnComplete=(None, ()))**

- Adds a channel.
- An animation object can have multiple channels.
- Each channel has its own livetime.
- `Loop` specifies the number of repetitions; `-1` means infinite looping.

**Channel.AddEvent(time, callback: tuple[Callable, tuple])**

- Triggers an event while the channel is running.

**Channel.AddNode(
Start=0.0,
End=1.0,
Duration=1.0,
Direction=(1, 0, 0),
LocationBasis=None,
OrientationBasis=None,
Handler=NODE_HANDLER.Displacement,
BeforeFrame=(None, (), {}),
OnComplete=(None, ()),
Easing=EASING.linear,
)**

- Adds a node.
- A channel can have multiple nodes, which are executed sequentially.
- After all nodes have finished executing, the system determines whether to start another loop.

**Node.AddEvent(time, callback: tuple[Callable, tuple])**

- Triggers an event while the node is running.

## mathutils (Module)

- Provides standard operations for vectors, quaternions, and matrices.

## Lumenx (Module)

**Lumenx.AutomatedAssets(path, root_priority=[], multi_ext=0)**

- Gets the automated asset path.

**Lumenx.GetCurrentMod()**

- Gets the directory of the currently running MOD.

**Lumenx.GetCurrentModMenu()**

- Gets the currently entered MOD menu.

**Lumenx.GetGameVersion()**

- Gets the game version.

**Lumenx.GetInventoryStyle()**

- Gets the inventory style.

**Lumenx.GetListenerPosition()**

- Gets the audio listener mode and position.

**Lumenx.GetNSaveName()**

- Gets a unique `[NSAVE]%d` identifier.

**Lumenx.GetServicePort()**

- Gets the service port.

**Lumenx.LinkAbs(parent, child)**

- Links two entities absolutely.

**Lumenx.SetAfterFrameFunc2(name, callback, t_frame)**

- Executes a callback function once after the specified number of frames.

**Lumenx.IsSavedGame()**

- Checks whether the game is a saved game.