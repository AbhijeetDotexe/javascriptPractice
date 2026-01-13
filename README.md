# JavaScript ES6 Practice Assignment

## Assignment Overview

This assignment tests your understanding of modern JavaScript (ES6+) features. You'll work on 10 practical problems covering array methods, asynchronous programming, and ES6 syntax. All solutions should be submitted via GitHub.

## What You'll Learn

- ES6 syntax and features
- Array methods: map, filter, reduce, find, some, every
- Arrow functions and different ways to write functions
- Variable declarations: var vs let vs const
- Promises and async/await patterns
- Converting callback-based code to modern async patterns
- Error handling in asynchronous code
- Understanding parallel vs sequential execution

## Submission Guidelines

### Setting Up Your Repository

1. Create a new GitHub repository called `js-es6-practice`
2. Clone it to your local machine
3. Create separate files for each question (question1.js, question2.js, etc.)
4. Include a README.md with your name, approach explanations, and any challenges faced
5. Commit regularly with clear messages
6. Push your final code and submit the repository link


---

## Questions

### Question 1: User Data Transformer

**File:** `question1.js`  
**Difficulty:** Easy  
**Focus:** Array methods, arrow functions, template literals

You have an array of user objects. Filter out users under 18 and transform the remaining users into formatted strings.

```javascript
const users = [
    { id: 1, name: "Alice", age: 25, email: "alice@example.com" },
    { id: 2, name: "Bob", age: 17, email: "bob@example.com" },
    { id: 3, name: "Charlie", age: 30, email: "charlie@example.com" },
    { id: 4, name: "David", age: 16, email: "david@example.com" },
    { id: 5, name: "Eve", age: 22, email: "eve@example.com" }
];

// Expected output:
// [
//   "Name: Alice, Age: 25, Status: Adult",
//   "Name: Charlie, Age: 30, Status: Adult",
//   "Name: Eve, Age: 22, Status: Adult"
// ]
```

Requirements:
- Use filter() and map()
- Use template literals
- Use arrow functions
- Chain the methods

---

### Question 2: Shopping Cart Calculator

**File:** `question2.js`  
**Difficulty:** Easy to Medium  
**Focus:** reduce(), object manipulation

Build a function that calculates the total cost of a shopping cart. If the subtotal exceeds $100, apply a 10% discount.

```javascript
const cart = [
    { name: "Laptop", price: 999, quantity: 1 },
    { name: "Mouse", price: 25, quantity: 2 },
    { name: "Keyboard", price: 75, quantity: 1 }
];
```

Requirements:
- Use reduce() to calculate totals
- Consider quantity in calculations
- Return an object with subtotal, discount, and finalTotal
- Include comments explaining your logic

Expected output structure:
```javascript
{
  subtotal: 1124,
  discount: 112.4,
  finalTotal: 1011.6
}
```

---

### Question 3: Student Grade Analyzer

**File:** `question3.js`  
**Difficulty:** Medium  
**Focus:** Multiple array methods, data analysis

Create several functions to analyze student performance data.

```javascript
const students = [
    { name: "John", grades: [85, 90, 92, 88] },
    { name: "Jane", grades: [95, 92, 88, 94] },
    { name: "Bob", grades: [70, 75, 72, 78] },
    { name: "Alice", grades: [100, 95, 98, 99] },
    { name: "Charlie", grades: [60, 65, 62, 68] }
];
```

Implement these functions:

1. `calculateAverage(students)` - Calculate each student's average grade
2. `getTopPerformer(students)` - Find student with the highest average
3. `getPassingStudents(students)` - Return students with average >= 75
4. `hasFailingGrade(students)` - Check if any student has any grade below 60

Requirements:
- Use map(), reduce(), filter(), find(), some() appropriately
- Each function should be separate and reusable
- Include test cases showing each function works correctly

---

### Question 4: Async Data Fetcher with Error Handling

**File:** `question4.js`  
**Difficulty:** Medium  
**Focus:** Async/await, promises, error handling

You're given two functions that simulate API calls. Create a function that fetches both user data and posts, handling any errors that occur.

```javascript
// These functions simulate API calls - don't modify them
function fetchUser(userId) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (userId <= 0) {
                reject(new Error("Invalid user ID"));
            }
            resolve({ id: userId, name: `User${userId}`, email: `user${userId}@example.com` });
        }, 1000);
    });
}

function fetchPosts(userId) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (userId === 2) {
                reject(new Error("Failed to fetch posts"));
            }
            resolve([
                { id: 1, title: "Post 1", userId },
                { id: 2, title: "Post 2", userId }
            ]);
        }, 1000);
    });
}
```

Your task:
Write an async function `getUserWithPosts(userId)` that fetches both the user and their posts, combines them into a single object, and handles errors properly.

Test with:
- userId 1 (should work)
- userId 2 (posts will fail)
- userId -1 (user will fail)

Requirements:
- Use async/await
- Use try-catch for error handling
- Log meaningful messages
- Return appropriate values on both success and failure

---

### Question 5: Promise Chains vs Async/Await

**File:** `question5.js`  
**Difficulty:** Medium  
**Focus:** Understanding different async patterns

Implement the same order processing workflow using both promise chains and async/await to understand their differences.

```javascript
// These functions simulate order processing steps
function validateOrder(orderId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            console.log(`Order ${orderId} validated`);
            resolve(`Order ${orderId} validated`);
        }, 1000);
    });
}

function processPayment(orderId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            console.log(`Payment processed for order ${orderId}`);
            resolve(`Payment processed for order ${orderId}`);
        }, 2000);
    });
}

function shipProduct(orderId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            console.log(`Order ${orderId} shipped`);
            resolve(`Order ${orderId} shipped`);
        }, 1000);
    });
}
```

Tasks:
1. Implement `processOrderWithPromises(orderId)` using .then() chains
2. Implement `processOrderWithAsync(orderId)` using async/await
3. Call both and compare their behavior

Requirements:
- Both should produce identical output
- Add comments explaining the differences
- Discuss when you might prefer one approach over the other

---

### Question 6: Refactoring Callback Hell

**File:** `question6.js`  
**Difficulty:** Medium to Hard  
**Focus:** Converting callbacks to async/await

Take the nested callback code below and refactor it to use promises and async/await.

```javascript
// Original callback-based code
function makePizza(callback) {
    console.log("Starting pizza preparation...");
    
    setTimeout(() => {
        console.log("Preparing base...");
        setTimeout(() => {
            console.log("Adding sauce...");
            setTimeout(() => {
                console.log("Adding cheese and toppings...");
                setTimeout(() => {
                    console.log("Baking pizza...");
                    setTimeout(() => {
                        callback("Pizza is ready!");
                    }, 2000);
                }, 3000);
            }, 1000);
        }, 1000);
    }, 1000);
}

makePizza((result) => {
    console.log(result);
});
```

Your tasks:
1. Convert each step to return a promise
2. Create an async function that uses await for each step
3. Keep the same timing and console output
4. Return the final result

Requirements:
- Create separate promise-returning functions for each step
- Use async/await in the main function
- Maintain the original timing (1s, 1s, 1s, 3s, 2s)
- Keep all console.log statements

---

### Question 7: Array Method Chaining

**File:** `question7.js`  
**Difficulty:** Medium  
**Focus:** Chaining array methods, data analysis

Analyze transaction data using chained array methods.

```javascript
const transactions = [
    { id: 1, type: "income", amount: 5000, category: "salary", date: "2024-01-15" },
    { id: 2, type: "expense", amount: 200, category: "groceries", date: "2024-01-16" },
    { id: 3, type: "expense", amount: 1500, category: "rent", date: "2024-01-17" },
    { id: 4, type: "income", amount: 500, category: "freelance", date: "2024-01-18" },
    { id: 5, type: "expense", amount: 50, category: "transportation", date: "2024-01-19" },
    { id: 6, type: "expense", amount: 100, category: "groceries", date: "2024-01-20" },
    { id: 7, type: "income", amount: 1000, category: "bonus", date: "2024-01-21" }
];
```

Create `analyzeTransactions(transactions)` that returns:

```javascript
{
  totalIncome: 6500,
  totalExpenses: 1850,
  netBalance: 4650,
  highestExpense: { id: 3, type: "expense", amount: 1500, category: "rent", date: "2024-01-17" },
  expenseCategories: ["groceries", "rent", "transportation"],
  transactionsAbove500: [/* filtered array */]
}
```

Requirements:
- Use filter(), map(), reduce(), find() where appropriate
- Chain methods for cleaner code
- Use arrow functions throughout

Bonus: Add `getExpensesByCategory()` to group expenses by category

---

### Question 8: Parallel vs Sequential Execution

**File:** `question8.js`  
**Difficulty:** Medium to Hard  
**Focus:** Understanding async performance

Compare sequential and parallel execution of async operations.

```javascript
// API simulation functions - don't modify
function getUser(id) {
    return new Promise(resolve => {
        setTimeout(() => {
            console.log(`Fetched user ${id}`);
            resolve({ id, name: `User${id}` });
        }, 1000);
    });
}

function getUserHobbies(id) {
    return new Promise(resolve => {
        setTimeout(() => {
            console.log(`Fetched hobbies for user ${id}`);
            resolve(["Reading", "Coding", "Gaming"]);
        }, 1000);
    });
}

function getUserFriends(id) {
    return new Promise(resolve => {
        setTimeout(() => {
            console.log(`Fetched friends for user ${id}`);
            resolve([{ id: 2, name: "Friend1" }, { id: 3, name: "Friend2" }]);
        }, 1000);
    });
}
```

Tasks:
1. Create `fetchSequentially(userId)` - fetch one after another
2. Create `fetchInParallel(userId)` - fetch all at once
3. Measure and compare execution times

Requirements:
- Use async/await for sequential
- Use Promise.all() for parallel
- Use console.time() and console.timeEnd()
- Return combined data: `{ user, hobbies, friends }`
- Explain when to use each approach

Expected times:
- Sequential: about 3 seconds
- Parallel: about 1 second

---

### Question 9: Implementing Array Methods

**File:** `question9.js`  
**Difficulty:** Hard  
**Focus:** Deep understanding of how array methods work

Create your own implementations of common array methods.

Implement these on Array.prototype:

```javascript
Array.prototype.myMap = function(callback) {
    // Your implementation
};

Array.prototype.myFilter = function(callback) {
    // Your implementation
};

Array.prototype.myReduce = function(callback, initialValue) {
    // Your implementation
};

Array.prototype.myFind = function(callback) {
    // Your implementation
};

Array.prototype.mySome = function(callback) {
    // Your implementation
};
```

Test with:
```javascript
const numbers = [1, 2, 3, 4, 5];

console.log(numbers.myMap(x => x * 2));           // [2, 4, 6, 8, 10]
console.log(numbers.myFilter(x => x > 3));        // [4, 5]
console.log(numbers.myReduce((acc, curr) => acc + curr, 0));  // 15
console.log(numbers.myFind(x => x > 3));          // 4
console.log(numbers.mySome(x => x > 3));          // true
```

Requirements:
- Don't use the native array methods in your implementation
- Use basic loops (for, while, for...of)
- Handle edge cases (empty arrays, missing initial values, etc.)
- Add clear comments
- Match the behavior of native methods

Bonus: Implement myEvery() as well

---

### Question 10: Weather Dashboard with Advanced Error Handling

**File:** `question10.js`  
**Difficulty:** Hard  
**Focus:** Real-world async patterns, retry logic, timeouts

Build a weather data fetcher with retry logic and timeout handling.

```javascript
// Simulated weather API - don't modify
function fetchWeather(city) {
    return new Promise((resolve, reject) => {
        const delay = Math.random() * 4000;
        const shouldFail = Math.random() < 0.3;
        
        setTimeout(() => {
            if (shouldFail) {
                reject(new Error(`Failed to fetch weather for ${city}`));
            } else {
                resolve({
                    city,
                    temperature: Math.floor(Math.random() * 35) + 10,
                    condition: ["Sunny", "Cloudy", "Rainy"][Math.floor(Math.random() * 3)]
                });
            }
        }, delay);
    });
}
```

Your tasks:

1. Implement `fetchWithRetry(city, maxRetries = 3)`
   - Retry failed requests up to maxRetries times
   - Wait 1 second between retries
   - Throw error if all retries fail

2. Implement `fetchWithTimeout(promise, timeoutMs = 5000)`
   - Reject if promise takes longer than timeoutMs
   - Return result if completes in time

3. Implement `getWeatherForCities(cities)`
   - Fetch weather for multiple cities
   - Use Promise.allSettled()
   - Return object with successful and failed results

Test with:
```javascript
const cities = ["Mumbai", "Delhi", "Bangalore", "Chennai", "Kolkata"];
```

Expected output format:
```javascript
{
  successful: [
    { city: "Mumbai", temperature: 32, condition: "Sunny" },
    // ...
  ],
  failed: [
    { city: "Chennai", error: "Timeout exceeded" },
    // ...
  ],
  summary: {
    total: 5,
    successful: 3,
    failed: 2
  }
}
```

Requirements:
- Implement all three functions
- Use async/await throughout
- Handle all errors gracefully
- Log retry attempts
- Use Promise.race() for timeout functionality

Bonus challenges:
- Add exponential backoff (1s, 2s, 4s delays)
- Implement caching to avoid duplicate requests
- Add progress logging

---


## Running Your Code

Each question can be run independently:

```bash
node question1.js
node question2.js
```

Make sure you have Node.js installed (version 14 or higher recommended).

## Resources

- MDN JavaScript Guide: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
- ES6 Features: https://github.com/lukehoban/es6features
- Array Methods: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array
- Async/Await: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function
- Promises: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise



Good luck!
