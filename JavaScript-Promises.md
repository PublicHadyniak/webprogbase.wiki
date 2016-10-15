# Promises

Проміси дозволяють перетворити код:
~~~javascript
const fs = require('fs');
console.log("sync 1");
fs.readFile('main.js', (error, mainJSText) => {
	if (err) {
		console.log("Some error");
	} else {
		console.log("async 1 result: " + String(mainJSText));
	}
});
console.log("sync 2");
/* output
sync 1
sync 2
async 1 result: <file contents>
*/
~~~

На такий:
~~~javascript
const fs = require('fs-promise');
console.log("sync 1");
fs.readFile('main.js')
	.then(mainJSText => console.log("async 1 result: " + String(mainJSText)))
	.catch(error => console.log("Some error"));
console.log("sync 2");

/* output
sync 1
sync 2
async 1 result: <file contents>
*/
~~~

Функція `fs.readFile()` із модуля `fs-promise` не приймає колбек для виконання після завершення асинхронної операції, а повертає спеціальний об'єкт типу `Promise`, у якому, за допомогою функції `then()` можна задати даний колбек на успішне виконання, а також за допомогою функції `catch()` можна задати інший колбек на виконання при виникненні помилки.

Оскільки функція `then()` також повертає проміс, можна зробити цепочку викликів функцій `then()` і даний код:

~~~javascript
const fs = require('fs-promise');
console.log("sync 1");
fs.readFile('main.js')
	.then(x => {
		console.log("async 1 sync 1");
		console.log("async 1 sync 2");
		console.log("async 1 sync 3");
	})
	.catch(error => console.log("Some error"));
console.log("sync 2");


/* output
sync 1
sync 2
async 1 sync 1
async 1 sync 2
async 1 sync 3
*/
~~~

Можна записати як:
~~~javascript
const fs = require('fs-promise');
console.log("sync 1");
fs.readFile('main.js')
	.then(x => console.log("async 1"))
	.then(x => console.log("async 2"))
	.then(x => console.log("async 3"))
	.catch(error => console.log("Some error"));
console.log("sync 2");


/* output
sync 1
sync 2
async 1
async 2
async 3
*/
~~~

Але зверніть увагу на те, що із 3-х синхронних команд у колбеці в першому прикладі було зроблено 3 асинхронні команди у кожному із колбеків другого прикладу.

Отже, у другому прикладі виконується ланцюжок викликів колбеків асинхронних операцій.

Між ними можна передавати дані:
~~~javascript
const fs = require('fs-promise');
console.log("sync 1");
fs.readFile('main.js')
	.then(mainJSText => { 
		console.log("async 1. Prev result = " + String(mainJSText));
		return 5;
	})
	.then(async1Result => { 
		console.log("async 2. Prev result = " + async1Result);
		return "some_result";
	})
	.then(async2Result => { 
		console.log("async 3. Prev result = " + async2Result);
	})
	.catch(error => console.log("Some error"));
console.log("sync 2");


/* output
sync 1
sync 2
async 1. Prev result = <file contents>
async 2. Prev result = 5
async 3. Prev result = some_result
*/
~~~

Якщо повернути із `then()` колбека проміс, то результат виконання операції, яка задана у промісі буде переданий у колбек наступної `then()` із ланцюжка:
~~~javascript
const fs = require('fs-promise');
console.log("sync 1");
fs.readFile('file1.txt')
	.then(file1Text => {
		console.log("file 1 contents: " + String(file1Text));
		return fs.readFile('file2.txt');
	})
	.then(file2Text => console.log("file 2 contents: " + String(file2Text)))
	.catch(err => console.log("Some error"));
console.log("sync 2");

/* output
sync 1
sync 2
file 1 contents: <>
file 2 contents: <>
*/
~~~

Отже, таким чином, можна вирішити `callback-hell`:
~~~javascript
const fs = require('fs-promise');
console.log("sync 1");
fs.readFile('file1.txt')
	.then(file1Text => fs.readFile('file2.txt'))
	.then(file2Text => fs.readFile('file3.txt'))
	.then(file3Text => fs.readFile('file4.txt'))
	.then(file4Text => fs.readFile('file5.txt'))
	.then(file5Text => console.log("All files processed"))
	.catch(err => console.log("Some error"));
console.log("sync 2");

/* output
sync 1
sync 2
All files processed
*/
~~~

## Методи Promise

### Promise.resolve()

Повертає проміс із асинхронною операцією, що повертає у якості результату значення, що було передане у цю функцію.
~~~javascript
console.log("sync 1");
Promise.resolve(42)
	.then(result => console.log("async 1. result: " + result));
console.log("sync 2");

/* output
sync 1
sync 2
async 1. result: 42
*/
~~~

### Promise.reject()

Повертає проміс із асинхронною операцією, що генерує помилку із значенням, що було передане у цю функцію.
~~~javascript
console.log("sync 1");
Promise.reject("Some error")
	.then(result => console.log("async 1. result: " + result))
	.catch(err => console.log("Error: " + err));
console.log("sync 2");

/* output
sync 1
sync 2
Error: Some error
*/
~~~

### Promise.all()

За допомогою функції `Promise.all()` можна об'єднати декілька промісів у масиві для їх одночасного виконання. У такому випадку у `then()` передається масив результатів коли всі проміси завершать свої асинхронні операції:

[[/images/promiseall.png]]

Відповідний код:
~~~javascript
console.log("sync 1");
Promise.all([
	Promise.resolve(1),
	Promise.resolve("X"),
	Promise.resolve({})
])
	.then(([p1, p2, p3]) => console.log("async 1: " + p1 + "|" + p2 + "|" + p3))
	.catch(err => console.log("Error: " + err));
console.log("sync 2");

/* output
sync 1
sync 2
async 1: 1|X|[object Object]
*/
~~~

### Promise.race()

Повертає значення того проміса із масиву промісів, який обчислив результат своєї асинхронної операції першим.

~~~javascript
console.log("sync 1");
Promise.race([
	Promise.resolve(2),
	Promise.resolve(3),
	Promise.resolve(1)
])
	.then(firstResult => console.log("async 1. result: " + firstResult))
	.catch(err => console.log("Error: " + err));
console.log("sync 2");

/* output
sync 1
sync 2
async 1. result: 2
*/
~~~

## Створення власних промісів

Для створення власних промісів використовується конструкція:
~~~javascript
new Promise( function(resolve, reject) { ... } );
~~~

Наприклад, створення функції, що працює аналогічно `Promise.resolve()`:
~~~javascript
function myResolve(value) {
	return new Promise(function(resolve, reject) {
		resolve(value);
	});
}

myResolve(32)
	.then(x => console.log(x));
	
/* output
32
*/
~~~

Створення функції, що працює аналогічно `Promise.reject()`:
~~~javascript

function myReject(err) {
	return new Promise(function(resolve, reject) {
		reject(err);
	});
}

myReject("Some error!")
	.catch(err => console.log(err));
	
/* output
Some error!
*/
~~~