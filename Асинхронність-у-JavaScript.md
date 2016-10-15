# Асинхронність у JavaScript

Умовні позначення на діаграмах:

[[/images/history.png]]

## Відмінність у синхронному і асинхронному виконанні програм

Синхронна програма складається із послідовності синхронних викликів функцій, у будь-який момент часу виконується тільки одна з синхронних функцій. При переході до наступної функції із послідовності, результат виконання попередньої завжди відомий.

[[/images/syncprogram.png]]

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

Деякі із функцій у послідовності викликів можуть бути __асинхронними__.

[[/images/async1.png]]

~~~javascript
console.log(1);  // sync
console.log(2);  // sync
setTimeout(() => console.log("Async 1"), 0);  // async function
console.log(3);  // sync

/* output
1
2
3
Async 1
*/
~~~

Такі функції додатково розпочинають виконання асинхронної операції, результат якої не доступний одразу, а буде обчислюватися паралельно. Виклик асинхронних функцій не очікує на завершення асинхронної операції, а повертає синхронний результат (завершення виклику) і продовжує виконання основного синхронного потоку програми.

Перевірити чи функція є асинхронною можна у відповідній документації, але зазвичай асинхронні функції одним із своїх аргументів приймають одну чи декілька колбек-функцій для обробки результату асинхронної операції.

Приклад: асинхронна функція `readFile` із модуля `fs` ([документація](https://nodejs.org/api/fs.html#fs_fs_readfile_file_options_callback)):
~~~javascript
fs.readFile(file[, options], callback)
~~~

Поширеною практикою у JavaScript є передача колбеку асинхронної функції двох значень: `err` - опису помилки виконання, якщо така сталася та `data` - результату виконання асинхронної операції, якщо її виконання не призвело до помилки.

Наприклад, якщо вказаний файл не був знайдений, то `err` буде містити інформацію про помилку:

~~~javascript
const fs = require('fs');
fs.readFile('main.js', (err, data) => {
    if (err) {
        console.log("an error occured: " + err);
    }
    // data is null if an error occured
});
~~~

Якщо ж помилки не сталося і вміст файлу був успішно зчитаний, то значення `err` - `null`, а `data` містить буфер із байтами вмісту вказаного текстового файлу:

~~~~javascript                  
const fs = require('fs');
fs.readFile('main.js', (err, data) => {
    if (!err) {
        console.log("file contents: " + data.toString());
    }
    // err is null - no error occured
});
~~~

Послідовність виводу із асинхронною функцією:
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

Перевага асинхронної функції `fs.readFile()` над її синхронним аналогом `fs.readFileSync()` у тому, що операція зчитування файлу із файлової системи не блокує виконання всієї програми, а виконується паралельно із іншими синхронними функціями, що слідують виклику `fs.readFile()`.

__Колбек-функція асинхронної операції у JavaScript викличеться не раніше аніж завершиться послідовність синхронних викликів із основного потоку виконання програми (JavaScript однопоточний)__.

## Створення власної асинхронної функції

Нехай є описана синхронна функція `getSyncResult()`, яка просто повертає число:
~~~javascript
function getSyncResult() {
    return 42;
}
console.log(1);
console.log(getSyncResult());
console.log(2);
/* output
1
42
2
*/
~~~

[[/images/syncOwn1.png]]

Для створення асинхронної функції потрібно додати у параметри функції колбек функцію `callback`, яка прийматиме 1 параметр - число, що є результатом роботи її асинхронної операції. Але виклик цієї колбек-функції потрібно обгорнути у стандартну функцію `process.nextTick()`:

~~~javascript
function getAsyncResult(callback) {
    process.nextTick(() => {
        callback(42);  // async result
    });
    return 13;  // sync result
}
console.log(1);
console.log(getAsyncResult(result => console.log("Async: " + result)));
console.log(2);
/* output
1
13
2
Async: 42
*/
~~~

Зверніть увагу на те, що асинхронний результат виводиться тільки після завершення роботи основного скрипта. Тепер функція стала асинхронною і окрім синхронного результату (`13`) також генерує асинхронний результат (`42`), який передає у свою колбек-функцію.

[[/images/asyncOwn1.png]]

Якщо у основному синхронному потоці виконання було викликано декілька асинхронних функцій, то їх відповідні колбек-функції будуть виконуватись також після завершення основного потоку. Послідовність виконання колбеків залежить від того, яка із асинхронних операцій першою обчислила результат:

[[/images/async2.png]]

У даному прикладі послідовно запускається дві асинхронні операції зчитування двох різних файлів, першим виведеться вміст файлу, який був зчитаний швидше:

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

## Ланцюжок асинхронних викликів

Асинхронні функції можна викликати із колбеків інших асинхронних функцій - таким чином будується ланцюжок асинхронних викликів: виконання другої асинхронної функції починається тільки після отримання результату першої асинхронної функції:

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

Вирішити цю проблему допомагають [JavaScript Promises](/PublicHadyniak/webprogbase/wiki/JavaScript-Promises).