1. `tsc --init` will create a **tsconfig.json** file in the project folder
2. Keys to be changed:
`rootDir` - set source for typescript (.ts) files
`outDir` - set destination for compiled (.js) files
`removeComment` - (optional) - Remove comments when compiling the .js files
`noEmitOnError` - stops compilation if typescript errors are found