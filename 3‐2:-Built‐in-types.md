<table>
<thead>
<tr><th>Javascript</th><th>Typescript</th></tr>
</thead>
<tbody>
<tr><td>
number<br>
string<br>
boolean<br>
null<br>
undefined<br>
object<br>
</td>
<td valign="top">
All of javascript + <br>
any<br>
unknown<br>
never<br>
enum<br>
tuple
</td>
</tr>
</tbody>
</table>

**Explicit type declaration:**
```
let sales: number = 123_456_789;
let course: string = 'Typescript';
let is_published: boolean = true;
```

**Variable inference**<br/>
Typescript guess or identify the variable type without explictly declaring it
```
let sales = 123_456_789; //number
let course = 'Typescript'; //string
let is_published = true; //boolean
let is_ok; //any type
```

