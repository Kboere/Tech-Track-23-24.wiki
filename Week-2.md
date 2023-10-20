# Opdracht week 1: Dinsdag

### Exercise 1
The following array contains multiple data types. Normalize them by converting them all to numbers using a function and log the result in the console

<table>
<tr>
<th align="center">
<img width="40px" height="1px">
<p> 
<small>
Given Example
</small>
</p>
</th>
<th align="center">
<img width="441" height="1">
<p> 
<small>
My Solution
</small>
</p>
</th>
</tr>
<tr>
<td>

```js
const data = [
	1,
	2,
	"3",
	"4",
	5
]

function convertArrayStringsToNumbers() {
	/* Your code here should convert the data array to 
        an array containing only numbers and no strings 
        and log the code to the console. */
}

convertArrayStringsToNumbers();
```
  
</td>
<td>
  
```js
const data = [
	1,
	2,
	"3",
	"4",
	5
]

function convertArrayStringsToNumbers() {
	/* convert the array into only numbers */
        let newArray = data.map(Number);
        
        /* log the array */
        console.log(newArray);
}

convertArrayStringsToNumbers();
```
  
</td>
</tr>
</table>

***