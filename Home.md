# Keyboard Object
The keyboard object is the main one.  
It contains:

## Functions
All functions have in common:
- Requires as argument either a string or function used as filter;
- Returns an object containing **"down"** and **"up"** methods;

**----------------------------------------------------------------**

**function on() {**  
- Has a chained structure
- Sets up any amount of listeners for a certain key;  

**}**

**function remove() {** 
- Has a chained structure
- Deletes any amount of listeners for a certain key;

**}**

**function once() {** 
- Has a chained structure
- Sets up any amount of listeners for a certain key;

**}**

**function toggle() {** 
- DON'T have a chained structure.
- Set up any amount of listeners for a certain key;

**}**

## Modifiers
Modifiers are keys such as _ctrl_ and _shift_.  
Here, they are special filters that handle input with those keys.

All modifiers have in common:
- Requires as argument either a string or function used as filter;
- Returns a filter.

**----------------------------------------------------------------**

- Alt
- Alt

**function alt() {** **}**

**function meta() {** **}**

**function ctrl() {** **}**

**function shift() {** **}**

## Filters
Filters are just functions that return a boolean value

# Filters
