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