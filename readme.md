# JavaScript Array Methods with Function Expressions

This project demonstrates how to use **function expressions** in combination with JavaScript array methods like `map()`, `filter()`, and `reduce()`.

## 📚 Key Concepts
- **Function Expressions**: Functions defined inside expressions, often passed directly as callbacks.
- **Array Methods**:
  - `map()` → transforms each element into a new array.
  - `filter()` → selects elements based on a condition.
  - `reduce()` → reduces an array to a single value.

## 🛠 Examples in this project

### 1. Squares and Cubes
```javascript
const numbers = [1, 2, 3, 4, 5, 6];

const squares = numbers.map(function (element) {
    return Math.pow(element, 2);
});

const cubes = numbers.map(function (element) {
    return Math.pow(element, 3);
});

console.log(squares); // [1, 4, 9, 16, 25, 36]
console.log(cubes);  // [1, 8, 27, 64, 125, 216]

const evenNums = numbers.filter(function (element) {
    return element % 2 === 0;
});

const oddNums = numbers.filter(function (element) {
    return element % 2 !== 0;
});

console.log(evenNums); // [2, 4, 6]
console.log(oddNums);  // [1, 3, 5]

const total = numbers.reduce(function (accumulator, element) {
    return accumulator + element;
});

console.log(total);``` // 21


---

This README highlights **function expressions** as the main theme, while keeping it portfolio-ready.  

👉 Do you want me to also prepare a **side-by-side comparison README** (Function Expressions vs Arrow Functions) so you can show progression in your GitHub repos?