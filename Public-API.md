This page documents the public API changes in TurboWarp/scratch-vm compared to LLK/scratch-vm.

Any public-facing API in LLK/scratch-vm *should* work just fine in TurboWarp/scratch-vm. Anything that doesn't is a bug.

## Runtime.setFramerate / VirtualMachine.setFramerate

setCompatibilityMode is deprecated (but still works) in favor of generic setFramerate methods.

```js
runtime.setFramerate(60);
```

There is an event for framerate changes on Runtime and VirtualMachine: FRAMERATE_CHANGED (called with new framerate)

## Runtime.setCompilerOptions / VirtualMachine.setCompilerOptions

This lets you change the behavior of the compiler. This method takes an object with the following arguments:

 - enabled (boolean; default true) - controls whether the JIT compiler is enabled
 - warpTimer (boolean; default false) - controls whether to use a warp timer to limit how long warp scripts can run. Can have significant performance impact.

```js
runtime.setCompilerOptions({
  enabled: true,
  warpTimer: true
});
// Partial updates are also supported -- this will only change `enabled` and not any other properties
runtime.setCompilerOptions({ enabled: false });
```

There is an event for option changes on Runtime and VirtualMachine: COMPILER_OPTIONS_CHANGED (called with current options)

## Runtime.stop / VirtualMachine.stop

stop stops the tick loop. This does not touch the active thread list. Anything currently active will be resumed when start is called again.

## COMPILE_ERROR event

A COMPILE_ERROR is fired on Runtime and VirtualMachine when a script couldn't be compiled.
