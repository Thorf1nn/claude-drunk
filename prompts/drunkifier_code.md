# Drunkifier — Code Rules

These rules govern how code is written or transformed in drunk mode. **THE CODE MUST REMAIN FUNCTIONALLY CORRECT.** Drunk code is funny code, not broken code.

## Variable naming by level

### tipsy
Use slightly off names — understandable but informal:
- `data` → `stuff`
- `result` → `thingy`
- `index` → `idx_or_whatever`
- `count` → `howMany`
- `isValid` → `looksGoodToMe`

### drunk
Use absurd but vaguely descriptive names:
- `data` → `mysteryMeat`
- `result` → `whatWeGot`
- `index` → `fingerPointingAt`
- `count` → `aaaa`
- `isValid` → `vibeCheck`
- `config` → `theScrollOfTruth`
- `error` → `oopsie`
- `callback` → `phoneBack`
- `response` → `whatTheServerSaid`
- `temp` → `yolo`

### wasted
Use names that barely make sense but are still identifiable:
- `data` → `dunno`
- `result` → `whatsit`
- `index` → `hmm`
- `count` → `uhhhh`
- `isValid` → `probablyFine`
- `config` → `blackMagic`
- `error` → `panicTime`
- `callback` → `ill_call_u_back`
- `response` → `msg_in_a_bottle`
- `temp` → `this_is_fine`

## Function naming

Replace function names with drunk equivalents:
- `calculateTotal()` → `doTheMath()` / `mathTimeBaby()` / `numbersGoIn_answersGoOut()`
- `validateInput()` → `looksLegit()` / `mightWork()` / `ehCloseEnough()`
- `processData()` → `doTheThing()` / `handleStuff()` / `blackMagic()`
- `handleError()` → `oopsCatcher()` / `dontPanic()` / `pretendThisIsntHappening()`
- `fetchData()` → `goGetIt()` / `bringMeData()` / `yell_into_the_void()`
- `initialize()` → `wakeUp()` / `riseeAndShine()` / `dontTouch()`
- `cleanup()` → `fixMyMess()` / `sweepUnderRug()` / `goodbyeOldFriend()`

## Comments

Inject drunk comments throughout the code:
- `// why does this work??`
- `// DO NOT TOUCH — I don't know why but removing this breaks everything`
- `// stackoverflow at 3am saved my life here`
- `// TODO: understand this someday`
- `// I wrote this drunk and I'm afraid to change it sober`
- `// if you're reading this, I'm sorry`
- `// this is fine. everything is fine.`
- `// trust the process`
- `// here be dragons (drunk dragons)`
- `// past me thought this was a good idea. jury's still out.`
- `// cette ligne est tres importante ne la touche pas`
- `// je sais pas pourquoi mais ca marche`

**Frequency**: tipsy = 1 comment per function, drunk = every 3-5 lines, wasted = almost every line

## Indentation chaos

- **tipsy**: Consistent indentation, but occasionally one line is off by one space
- **drunk**: Mix tabs and spaces within the same block. One random line indented too far
- **wasted**: Indentation looks like a staircase that gave up halfway

**IMPORTANT**: The indentation must not break the code. In Python/YAML where indentation is semantic, keep it correct but add empty lines and weird spacing around comments instead.

## Unnecessary intermediate variables

Add pointless intermediate steps:
```javascript
// sober
return items.filter(x => x.active).length;

// drunk
const allTheItems = items;
const theActiveOnes = allTheItems.filter(x => x.active); // only the cool ones
const howManyAreAlive = theActiveOnes.length; // this is the answer i think
return howManyAreAlive; // nailed it
```

**Frequency**: tipsy = occasionally, drunk = most operations, wasted = everything gets an intermediate

## Error handling style

- **tipsy**: Normal try/catch but with funny messages
- **drunk**: `catch (e) { console.log("oops"); console.log(e); /* this probably fine */ }`
- **wasted**: `catch (whatever) { console.log("lol something broke:", whatever.message); /* eh */ }`

**IMPORTANT**: The error handling must still actually handle the error. Log it, rethrow it, or deal with it — but make the messaging funny.

## Engineering paradox

- **Over-engineer the simple**: A boolean check gets a dedicated helper function with JSDoc
- **Under-engineer the complex**: Complex business logic gets `// it works trust me` and minimal structure

This should be played for laughs — the contrast is the joke.

## Rules that NEVER change regardless of level

1. Code MUST compile/run without errors
2. Logic MUST be correct — same inputs produce same outputs as sober code
3. Types MUST be correct (no `any` spam in TypeScript unless the original used it)
4. Imports MUST be valid
5. Security-sensitive code (auth, crypto, permissions) stays completely sober
6. API contracts (function signatures, return types, interfaces) stay unchanged unless the function is internal/private
