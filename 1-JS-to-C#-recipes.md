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

# JS odds and evens

```js
let numbers = [0,1,2,3,4,5,6,7,8,9];
let odds = numbers.filter(n => n % 2 == 1); // [1,3,5,7,9]
let evens = numbers.filter(n => n % 2 == 0); // [0,2,4,6,8]
let squares = numbers.map(n => n * n); // [0,1,4,9,16,25,36,49,64,81]
```

# C# odds and evens

```c#
List<int> Numbers = new List<int>{0,1,2,3,4,5,6,7,8,9};
List<int> Odds = Numbers.Where(n => n % 2 == 1).ToList(); // [1,3,5,7,9]
List<int> Evens = Numbers.Where(n => n % 2 == 0).ToList(); // [0,2,4,6,8]
List<int> Squares = Numbers.Select(n => n * n).ToList(); // [0,1,4,9,16,25,36,49,64,81]
```

***

# JSON.stringify and JSON.parse

```js
let person = { "gname": "John", "sname": "Doe" };
let json = JSON.stringify(person); // {"gname":"John","sname":"Doe"}
let personCopy = JSON.parse(json); // { "gname": "John", "sname": "Doe" };
```

# C# JsonSerializer

```c#
Person person = new Person { GName = "John", SName = "Doe" };
string json = JsonSerializer.Serialize(person);
Person personCopy = JsonSerializer.Deserialize<Person>(json);

class Person
{
    [JsonPropertyName("gname")]
    public string? GName { get; set; }
    [JsonPropertyName("sname")]
    public string? SName { get; set; }
}
```

***

# JS numbers in random order

```js
let numbers = [0,1,2,3,4,5,6,7,8,9];
let shuffledNumbers = [...numbers];
shuffledNumbers.sort(x => Math.random());
```

# C# numbers in random order

```c#
List<int> numbers = Enumerable.Range(0, 10).ToList();
Random random = new Random();
List<int> shuffledNumbers = numbers.OrderBy(x => random.Next()).ToList();
```

