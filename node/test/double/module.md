# Module

## sinon

Sinon offers:
-   [spies](https://sinonjs.org/releases/latest/spies/): function that records arguments for all its calls (also: return value, this and exception thrown)
    -   can wrap methods that already exists
    -   can also be anonymous
-   [stubs](https://sinonjs.org/releases/latest/stubs/): functions (spies) with pre-programmed behavior
-   [mocks](https://sinonjs.org/releases/latest/mocks/): functions (spies) with pre-programmed 
    -   behavior (like stubs)
    -   expectations

Definition:

-   spies: offer information about function calls, without affecting
    their behavior
-   stubs: completely replace the function:
    -   return a specific value
    -   throw an exception
-   mocks: combining both spies and stubs
-   fakes: ?

[API](https://sinonjs.org/releases/latest/)

### Assertions

2 ways:
-   use [native](https://sinonjs.org/releases/latest/assertions/) API
-   use sinon-chai plugin

### Spies

### Stubs


[API:](https://sinonjs.org/releases/latest/stubs/) Test stubs are functions (spies) with pre-programmed behavior.

### Mocks


[API](https://sinonjs.org/releases/latest/mocks/) 

Mocks are fake methods (like spies) with pre-programmed behavior (like stubs) as well as pre-programmed expectations. A mock will fail your test if it is not used as expected.

The rule of thumb is: if you wouldn't add an assertion for some specific call, don't mock it. Use a stub instead.

### Fakes

[API](https://sinonjs.org/releases/latest/fakes/)

### Handling promises

[Sinon stub promise](https://github.com/substantial/sinon-stub-promise)

[Sinon as promise](https://www.npmjs.com/package/sinon-as-promised)
