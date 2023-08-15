# JS random integer

```js
let number = Math.floor(Math.random() * 100);
```

# C# random integer

```c#
Random r = new Random();
int number = r.Next(100);
```

***

# JS evens

```js
let numbers = [0,1,2,3,4,5,6,7,8,9];
let evens = numbers.filter(n => n % 2 == 0);
```

# C# evens

```c#
List<int> Numbers = new List<int>{0,1,2,3,4,5,6,7,8,9};
List<int> Evens = Numbers.Where(n => n % 2 == 0).ToList();
```