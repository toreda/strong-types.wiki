# FAQ

## Contents


### Why use `@toreda/strong-types`?
Strong Types provides types with run-time type checking. It combines commonly used Typescript idioms for type & safety check into one package with a simple interface.

### How does Strong Types save time?
#### Eliminate `object is possibly null warnings`
Eliminate `object is possibly null` warnings and the extra validation to prevent them. Strong Types always return the expected value and won't return null unless you specifically want a possibly null result.
```typescript
import {StrongString, makeString} from '@toreda/strong-types';
// Returns empty string when value is not a string.
const myStr = makeString(null, '');
// Will never return null. Returns ''.
const myVal = myStr();


myStr('one');
// Returns 'one' as set above.
const myVal2 = myStr();
```

Eliminate validation required to safely call type-specific methods. Strong Types always return a value of the expected type, thus it's always safer to call type-specific methods like `.trim()` without validating the variable is a string.

```typescript
// Without `@toreda/strong-types`:
class Echo {
   public value: string | null;

   constructor(value: string | null) {
      this.value = value;
   }

   public trimEcho(): void {
      if (typeof this.value !== 'string') {
          return;
      } 

      console.log(this.value.trim());
   }
}

// With `@toreda/strong-types`:
import {StrongString, makeString} from '@toreda/strong-types';

class Echo {
    public readonly value: StrongString;

    constructor(value: string | null) {
       this.value = makeString(value, '');
    }
   
    // Will never throw due to non-string 'value'.
    public trimEcho(): void {
      console.log(this.value().trim());
    }
}
```

Eliminate extra type validation checks when setting values.

```typescript
// Without `@toreda/strong-types`
let myVal: number = 0;
function setInt(val?: number): void {
   if (typeof val !== 'number') {
      return;
   }

   // Bail out if val is not an integer.
   if (floor(val) !== val) {
      return;
   }

   myVal = val;
}

// With `@toreda/strong-types`
const myInt = makeInt(null, 0);
// No additional validation needed. Non-integers are ignored.
myInt(val);

// Strong Types exist for most major types not otherwise available in Typescript or Javascript.
// Unsigned Int
const myUInt = makeUInt(null, 0);
// Nothing happens: -1 is not a valid unsigned int.
myUInt(-1);
// Nothing happens: 1.5 is not an integer.
myUInt(1.5);
// Value is set to 3.
myUInt(3);
```


### How do guaranteed return types work?
Strong Type objects are created using factory methods. When invoked as a function each type will return `value` or the fallback, which must match the specified type. `value` is null by default, which results in the fallback being returned.