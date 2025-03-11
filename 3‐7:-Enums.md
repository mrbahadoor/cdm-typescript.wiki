An **Enum** is a list of related constants. It uses **Pascal** naming (starts with uppercase)
```
const enum Size = { Small, Medium, Large }
```

Enums are infered for number but not for string values, which must be explicitly defined
```
const enum Size = {Small = 's', Medium = 'm', Large = 'l' }
``` 