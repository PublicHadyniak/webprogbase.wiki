# Асинхронність

## Асинхронний код Javascript
Умовні позначення на діаграмах:

[[/images/history.png]]

Синхронна програма:

[[/images/syncprogram.png]]

Складається із послідовності синхронних викликів функцій, у будь-який момент часу виконується тільки одна з синхронних функцій. При переході до наступної функції із послідовності, результат виконання попередньої завжди відомий. 

Код:
~~~~javascript                  
console.log("sync 1");
console.log("sync 2");
console.log("sync 3");
console.log("sync 4");

/* output
sync 1
sync 2
sync 3
sync 4
*/
~~~~

Асинхронна програма:

[[/images/async1.png]]

Деякі із функцій у послідовності викликів є __асинхронними__. Такі функції додатково розпочинають виконання асинхронної операції, результат якої не доступний одразу, а буде обчислюватися паралельно. Виклик асинхронних функцій не очікує на завершення асинхронної операції, а повертає синхронний результат (завершення виклику) і продовжує виконання основного синхронного потоку програми.

Результат виконання асинхронної операції обробляється у наданій для цього колбек-функції, наприклад, виконання асинхронноъ функції `readFile` із модуля `fs`:
~~~~javascript                  
const fs = require('fs');
console.log("sync 1");
console.log("sync 2");
fs.readFile('main.js', (err, data) => {
	console.log("async result: " + data);
});
console.log("sync 3");

/* output
sync 1
sync 2
sync 3
async result: <main.js contents here>
*/
~~~~

Перевага асинхронної функції `fs.readFile()` над її синхронним аналогом `fs.readFileSync()` у тому, що операція зчитування файлу із файлової системи не блокує виконання всієї програми, а виконується паралельно із іншими синхронними функціями, що слідують виклику `fs.readFile()`. Результат такої асинхронної операції - вміст файлу, або помилка зчитування передаються у колбек функцію як другий параметр. 

При цьому колбек-функція викличеться не раніше аніж завершиться послідовність синхронних викликів із основного потоку виконання програми.

Якщо у основному синхронному потоці виконання було викликано декілька асинхронних функцій, то їх відповідні колбек-функції будуть виконуватись також після завершення основного потоку. Послідовність виконання колбеків залежить від того, яка із асинхронних операцій першою обчислила результат:

[[/images/async2.png]]

~~~javascript
const fs = require('fs');
console.log("sync 1");
fs.readFile('file.txt', (err, data) => {
	console.log("async 1 result: " + data);
});
fs.readFile('other.txt', (err, data) => {
	console.log("async 2 result: " + data);
});
console.log("sync 2");

/* output
sync 1
sync 2
async 1 result: <file.txt contents>
async 2 result: <file.txt contents>
-- or --
sync 1
sync 4
async 2 result: <file.txt contents>
async 1 result: <file.txt contents>
*/
~~~

Асинхронні функції можна викликати із колбеків інших асинхронних функцій:

[[/images/async3.png]]

~~~javascript
const fs = require('fs');
console.log("sync 1");
fs.readFile('file.txt', (err1, filedata) => {
	console.log("async 1 result: " + filedata);
	fs.readFile('other.txt', (err2, otherdata) => {
		console.log("async 2 result: " + otherdata);
	});
});
console.log("sync 2");

/* output
sync 1
sync 4
async 1 result: <file1.txt contents>
async 2 result: <other.txt contents>
*/
~~~

Якщо послідовність вкладених асинхронних функцій зростає, це призводить до надмірної вкладеності колбеків, або __callback-hell__:

[[/images/async4.png]]

~~~javascript
const fs = require('fs');
console.log("sync 1");
fs.readFile('file1.txt', (err1, data1) => {
	console.log("async 1 result: " + data1);
	fs.readFile('file2.txt', (err2, data2) => {
		console.log("async 2 result: " + data2);
		fs.readFile('file3.txt', (err3, data3) => {
			console.log("async 3 result: " + data3);
			fs.readFile('file4.txt', (err4, data4) => {
				console.log("async 4 result: " + data4);
			});
		});
	});
});
console.log("sync 2");

/* output
sync 1
sync 2
async 1 result: <file1.txt contents>
async 2 result: <file2.txt contents>
async 3 result: <file3.txt contents>
async 4 result: <file4.txt contents>
*/
~~~

## Promises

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