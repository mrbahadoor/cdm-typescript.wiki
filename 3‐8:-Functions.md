If no return type is set, the return type will be `void`

```
function calculateTax(income: number) {
    return 0;
}
```

**Best practice:** always annotate or add return type to functions

The following keys must be set to **true** in `tsconfig.json`:
* **noUnusedParameters** - Raise an error when a function parameter isn't read. 
* **noImplicitReturns** - Enable error reporting for codepaths that do not explicitly return in a function.
* **noUnusedLocals** - Enable error reporting when local variables aren't read.

### noUnusedParameters
`taxYear` is unused in example below
```
function calculateTax(income: number, taxYear: number): number {
    if (income  < 50_000)
        return income * 1.2;
}
```

### noImplicitReturns
if condition is false, the return type is undefined
```
function calculateTax(income: number): number {
    if (income  < 50_000)
        return income * 1.2;
}
```
### noUnusedLocals
`x` is an unused local
```
function calculateTax(income: number, taxYear: number): number {
    
if (income  < 50_000)
        return income * 1.2;
}
```
### Optional parameters
```
function calculateTax(income: number, taxYear?: number): number {
    if (taxYear < 2024)
        return income * 1.2;
    else
        return income * 1.3;
}
```

### Default values
Default values can be set and the parameter type will be infered (`taxYear` as `number`) :
```
function calculateTax(income: number, taxYear: number): number {
    let x = 10;
    
    if (taxYear < 2024)
        return income * 1.2;
    else
        return income * 1.3;
}
```