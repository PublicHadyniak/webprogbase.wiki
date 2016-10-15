# Promises

> Для розуміння цього матеріалу потрібно добре розібратись у статті [Асинхронність у JavaScript](/PublicHadyniak/webprogbase/wiki/Асинхронність-у-JavaScript)

__Promises__ - спеціальні об'єкти JavaScript, які дозволяють позбутися вкладених колбеків у ланцюжку асинхронних викликів функцій. 

Проміси підтримують не всі асинхронні функції JavaScript. Наприклад, для використання промісів для асинхронного зчитування вмісту файлів, необхідно встановити модуль `fs-promise`.

Функція `fs.readFile()` із `fs-promise` не приймає колбек для обробки результату асинхронної операції, а повертає екземпляр проміс-об'єкта.

~~~javascript
const fs = require('fs-promise');
var promise = fs.readFile('main.js');
~~~

Кожен проміс має метод для встановлення обробника (колбека) асинхронного результату `then(callback)` та метод для встановлення обробника (колбека) асинхронної помилки `catch(callback)`:

[[/images/promiseThen1.png]]

~~~javascript
const fs = require('fs-promise');
let promise = fs.readFile('main.js');
promise.then(mainJSText => console.log("async 1 result: " + String(mainJSText)));
~~~

[[/images/promiseCatch1.png]]

~~~javascript
const fs = require('fs-promise');
let promise = fs.readFile('main.js');
promise.catch(err => console.log("async error: " + String(err)));
~~~

Асинхронна операція не почне виконуватись, поки для проміса не викличуть один із його методів (`then()` або `catch()`).

При цьому виклик функції `then()` не тільки реєструє колбек, а також повертає проміс:

~~~javascript
const fs = require('fs-promise');
let promise = fs.readFile('main.js');
let promise2 = promise.then(mainJSText => console.log("async 1 result: " + String(mainJSText)));
~~~

Оскільки метод `then()` також повертає проміс, можна зробити ланцюжок викликів методів `then()`.

Стандартна функція `Promise.resolve(x)` повертає проміс, який лише асинхронно повертає значення `х`.
~~~javascript
Promise.resolve(42)
    .then(x => console.log(x));
// 42
~~~

Якщо колбек-функція у `then()` повертає якесь значення:
~~~javascript
let promise = Promise.resolve(42)
    .then(x => {
       console.log(x);  // 42
       return 13;  // as Promise.resolve(13)
    });
// 42
~~~

Тоді `promise` асинхронно поверне це значення і його можна обробити у `then()` цього `promise`:

~~~javascript
let promise = Promise.resolve(42)
    .then(x => {
       console.log(x);  // 42
       return 13;
    });
promise.then(x => console.log(x));  // 13
// 42
// 13
~~~

Або простіше:

~~~javascript
Promise.resolve(42)
    .then(x => {
       console.log(x);  // 42
       return 13;
    })
    .then(x => console.log(x));  // 13
// 42
// 13
~~~

Такий ланцюжок можна продовжити:
~~~javascript
Promise.resolve(42)
    .then(x => {
       console.log(x);  // 42
       return 13;
    })
    .then(x => {
       console.log(x);  // 13
       return -50;
    })
    .then(x => console.log(x));  // -50
// 42
// 13
// -50
~~~

При цьому кожен із результатів обробляється асинхронно і даний ланцюжок є послідовністю асинхронних викликів.

[[/images/promiseChain1.png]]

Якщо у одному із послідовності таких викликів сталася помилка, то виконання ланцюжка припиняється, а помилка передається у `catch()` колбек, який зазвичай розміщують так:
~~~javascript
Promise.resolve(42)
    .then(x => {  // 42
       return 13;
    })
    .then(x => {  // 13
       return -50;
    })  
    .then(x => console.log(x))  // -50
    .catch(err => console.log('error: ' + err));
~~~

Ще приклад передачі даних між асинхронними викликами:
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

Отже, за допомогою промісів, можна вирішити `callback-hell`:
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