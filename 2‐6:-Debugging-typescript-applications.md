1. In **tsconfig.json**, enable "sourceMap"
2. Run `tsc`<br/>
3. Create breakpoint in IDE (Vscode for example)<br/>
4. In **debug toolbar,** create launch.json and select **node.js** as debugger<br/>
![image](https://github.com/user-attachments/assets/c8392a81-491c-4065-9162-af3492acd048)<br/>
5. In launch.json file, add key:<br/>
`"preLaunchTask": "tsc build -tsconfig.json"`
