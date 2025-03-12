If no return type is set, the return type will be `void`

```
function calculateTax(income: number) {
    return 0;
}
```

**Best practice:** always annotate or add return type to functions

The following keys must be set to **true** in `tsconfig.json`:
* noUnusedParameters
* noImplicitReturns
* noUnusedLocals

Default values can be set and the parameter type will be infered:
```
function calculateTax(income: number, taxYear = 2022): number {
    if (taxYear < 2024)
        return income * 1.2;
    else
        return income * 1.3;
}
``