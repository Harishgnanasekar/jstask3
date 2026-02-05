#  PART 1 – Logical & Ternary Operator **
### **Q1. Check whether a number is between 10 and 50 using logical AND**

```js
let num = 25;
if (num >= 10 && num <= 50) {
  console.log("Number is between 10 and 50");
} else {
  console.log("Number is not in range");
}
```

---

### **Q2. Check if user can login**

**Condition:**

* username = `"admin"`
* password = `"1234"`

```js
let username = "admin";
let password = "1234";

if (username === "admin" && password === "1234") {
  console.log("Login Successful");
} else {
  console.log("Login Failed");
}
```

---

### **Q3. Using ternary operator – even or odd**

```js
let n = 7;
let result = (n % 2 === 0) ? "Even" : "Odd";
console.log(result);
```

---

### **Q4. What will be the output?**

```js
console.log(10 > 5 ? "Yes" : "No");
console.log(5 > 10 ? "Yes" : "No");
console.log(3 < 10 ? "True" : "False");
```

#### **Output**

```
Yes
No
True
```

#### **Explanation**

* `10 > 5` → true → `"Yes"`
* `5 > 10` → false → `"No"`
* `3 < 10` → true → `"True"`

---

# **PART 2 – Type Conversion**

### **Q5. Predict the output**

```js
console.log("5" + 2);
console.log("5" - 2);
console.log("5" * 2);
console.log("5" / 2);
```

#### **Output**

```
52
3
10
2.5
```

#### **Explanation**

* `"5" + 2` → string concatenation → `"52"`
* `"5" - 2` → number conversion → `3`
* `"5" * 2` → number conversion → `10`
* `"5" / 2` → number conversion → `2.5`

---

### **Q6. Convert number using explicit conversion**

```js
let num = 100;

console.log(String(num));   // "100"
console.log(Number("100")); // 100
console.log(Boolean(num));  // true
```

---

### **Q7. What will be the output?**

```js
console.log(Boolean(0));
console.log(Boolean(1));
console.log(Boolean(""));
console.log(Boolean("Hello"));
```

#### **Output**

```
false
true
false
true
```

#### **Explanation**

* `0` → false
* `1` → true
* `""` → false
* `"Hello"` → true

---

#  **PART 3 – Conditional Statements**

### **Q8. Print grade**

```js
let marks = 75;

if (marks >= 90) {
  console.log("Grade A");
} else if (marks >= 75) {
  console.log("Grade B");
} else if (marks >= 50) {
  console.log("Grade C");
} else {
  console.log("Fail");
}
```

---

### **Q9. Traffic Signal Program (switch)**

```js
let signal = "Red";

switch (signal) {
  case "Red":
    console.log("Stop");
    break;
  case "Yellow":
    console.log("Ready");
    break;
  case "Green":
    console.log("Go");
    break;
  default:
    console.log("Invalid Signal");
}
```

---

### **Q10. Voting Eligibility**

```js
let age = 20;

if (age >= 18) {
  console.log("Eligible to Vote");
} else {
  console.log("Not Eligible");
}
```

---

#  **PART 4 – Loops**

### **Q11. Print numbers 1 to 20**

```js
for (let i = 1; i <= 20; i++) {
  console.log(i);
}
```

---

### **Q12. Print only even numbers (1–20)**

```js
for (let i = 1; i <= 20; i++) {
  if (i % 2 === 0) {
    console.log(i);
  }
}
```

---

### **Q13. Print table of 5**

```js
for (let i = 1; i <= 10; i++) {
  console.log(`5 x ${i} = ${5 * i}`);
}
```

---

### **Q14. Using while loop – numbers 1 to 15**

```js
let i = 1;
while (i <= 15) {
  console.log(i);
  i++;
}
```

---

### **Q15. for-of loop**

```js
let word = "STACKLY";
for (let ch of word) {
  console.log(ch);
}
```

---

### **Q16. for-in loop**

```js
let student = {
  name: "Arun",
  age: 21,
  course: "MERN"
};

for (let key in student) {
  console.log(key + " : " + student[key]);
}
```

---

#  **PART 5 – Mini Programs**

### **PT-1 Login System**

```js
let username = "admin";
let password = "1234";

if (username === "admin" && password === "1234") {
  console.log("Login Successful");
} else {
  console.log("Invalid Credentials");
}
```

---

### **PT-2 Salary Bonus System**

```js
let experience = 4;

if (experience >= 3) {
  console.log("Eligible for Bonus");
} else {
  console.log("Not Eligible");
}
```

---

### **PT-3 Shopping Discount**

```js
let amount = 3000;

if (amount >= 5000) {
  console.log("20% Discount");
} else if (amount >= 2000) {
  console.log("10% Discount");
} else {
  console.log("No Discount");
}
```

---

### **PT-4 Even/Odd Counter (1–10)**

```js
for (let i = 1; i <= 10; i++) {
  if (i % 2 === 0) {
    console.log(i + " is Even");
  } else {
    console.log(i + " is Odd");
  }
}
```

---

### **PT-5 Dynamic Greeting System**

```js
let hour = 14;

if (hour >= 5 && hour < 12) {
  console.log("Good Morning");
} else if (hour >= 12 && hour < 17) {
  console.log("Good Afternoon");
} else if (hour >= 17 && hour < 21) {
  console.log("Good Evening");
} else {
  console.log("Good Night");
}

