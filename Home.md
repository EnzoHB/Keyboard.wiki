# Advanced usage
* All of the following code will consider the folowing statements:  
 `import keyboard from "./index.js";`  
 `const { log } = console;`

## Function: "on"
The "on" function sets up a listener for a key or filter.

```
const { on } = keyboard;

on('E').
down(log).
up(log);
```

## Function: "remove"
The "remove" function removes a listener from a key or filter.

```
const { on, remove } = keyboard;

on('E').
down(log);

remove('E').
down(log)

// Same as nothing
```

## Function: "once"
The "once" function behaves the same as "on", but fires a listener just a single time.

```
const { once } = keyboard;

once('E').
down(log);

```

## Function: "toggle"
The "toggle" function behaves the same as "on", but it is not chained and has the ability to enable and disable listeners.

```
const { toggle, on } = keyboard;

const handler =
toggle('t').
down(log);

on('d').
down(() => handler.disable());

on('e').
down(() => handler.enable());

```

## Modifiers
Modifiers are keys such as Ctrl and Shift. You can easily combine them with keys and other filters.

```
const { on, ctrl, alt } = keyboard;
const save = ctrl('s');
const load = alt('l');
const refresh = ctrl(alt('b'));

on(save).
down(saveContent).
down(saveUserData).
up(notify);

on(load).
down(fetchServer).
down(loadUI);

on(refresh).
down(fetchServer).
down(refreshUI);

// Available Modifiers: [ alt, ctrl, meta, shift ];

``` 

## Built-in Filters
Filters are just functions that return booleans when executed. They are used to test whether the listeners will be executed.  

```
const { on, alphabet } = keyboard;

on(alphabet).
down(log);

on(space).
up(log);


// Available Built-in filters: [ alphabet, numbers, any, space, arrows];

```

## Super Filters
Super filters are just functions that return filters.

```
const { on } = keyboard;

on(sequence('Enzo')).
down(() => log('Detected: Enzo'));

// Available super filters: [ sequence ];

```

## Advices

- Assigning the same listener multiple times for a single key won't have any effect. Only one will be considered.
- The listeners are executed in the order that they were set. 
- You can assign multiple listeners, from different functions, to the same key.

```
const { on, once } = keyboard;

once('t').
down(() => log('Handler "once" T'))

on('t').
down(() => log('Handler "on" T'));
```
- But you can't assign a single listener, from different functions, to the same key,

```

// Bad
on('t').
down(doStuff);

once('t').
down(doStuff)

// This happens because of the way the listeners are stored.

// Good
on('t').
down(() => doStuff());

once('t').
down(() => doStuff())

function doStuff() {
   console.log('Doing stuff');
};
``` 