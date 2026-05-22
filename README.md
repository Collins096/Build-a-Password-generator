# Password Generator App

A simple JavaScript application that generates secure random passwords using letters, numbers, and special characters.

---

## 📌 Project Overview

This project creates a function called `generatePassword()` that generates a random password based on a given length. The password includes a mix of:

* Uppercase letters
* Lowercase letters
* Numbers
* Special characters

Each time the function runs, it produces a new random password.

---

## 🎯 Objective

The goal of this project is to practice:

* JavaScript functions
* Loops
* Strings and indexing
* Random number generation
* Math methods (`Math.random`, `Math.floor`)

---

## 🔐 Character Set Used

The password is generated from the following characters:

```javascript id="char-set"
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*().
```

---

## 🧠 How It Works

1. A function receives a desired password length.
2. A loop runs until the password reaches that length.
3. A random index is generated using `Math.random()`.
4. A character is selected from the character set.
5. The character is added to the password string.
6. The final password is returned.

---

## 📜 Code

```javascript id="password-code"
function generatePassword(length) {
  const characters =
    "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*().";

  let password = "";

  for (let i = 0; i < length; i++) {
    const randomIndex = Math.floor(
      Math.random() * characters.length
    );

    password += characters[randomIndex];
  }

  return password;
}

const password = generatePassword(12);

console.log(`Generated password: ${password}`);
```

---

## 🚀 Example Output

```text id="example-output"
Generated password: A9#kP2!xQm8@Z
```

Each run produces a different result.
 
---

## 🔁 Key Concepts Practiced

* Functions with parameters
* String manipulation
* Random number generation
* Loops (`for`)
* Index-based access
* Template literals

---

## ⚠️ Notes

* Passwords are randomly generated every time
* Results will always differ on each run
* Includes a mix of characters for better security

---

## 👨‍💻 Author

Created as a JavaScript practice project for learning randomization and function logic.
