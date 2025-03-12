Object example:
```
let employee: {
    readonly id: number,
    name: string,
    fax?: number,
    retire: (date: Date) => void
} = {
    id: 1,
    name: 'Mosh',
    retire: (date: Date) => {
        console.log(date);
    },
};
```

Objects properties can be optional, `fax` in the above example

`retire` is an object method