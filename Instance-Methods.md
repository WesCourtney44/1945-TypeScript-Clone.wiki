This page describes our practice for defining instance methods in this project.

Lets say we have: 
```typescript 
class Counter {  } 
```
and we would like to define 3 methods for the class:
 1. count()
 1. currentCount()
 1. reset()


We would define the class like this:
```typescript
class Counter {
    // a private variable for storing the current count
    private _currentCount: number = 0;
    
    /*
     * A public method that increments the current count by one and
     * should never be defined as "public count = () => {...}".
     */
    public count(): void {
        this._currentCount += 1;
    }

    /* 
     * All "getters" that return the values of private variables
     * should be defined using the "get" keyword. 
     */
    get currentCount(): number {
        return this._currentCount;
    }

    /*
     * A public method that resets the current count to zero and
     * should never be defined as "public reset = () => {...}".
     */
    public reset(): void {
         this._currentCount = 0;
    }
}
```