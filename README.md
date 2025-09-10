# 🦊 JavaScript Trivia Bot - Fun Coding Facts

## 🌟 Overview
Welcome to **JavaScript Trivia Bot**! This beginner-friendly project demonstrates how to:

- 🖥️ Print messages to the console using `console.log()`  
- 🔄 Work with `let` and `const` variables  
- ✨ Concatenate strings to create dynamic messages  

The bot, named **Kaka Sungura**, shares fun coding facts and personal preferences in a playful way. It’s perfect for practicing **JavaScript fundamentals** while having a bit of fun!  

---

## 🤖 What the Bot Does
1. 👋 Greets the user with a friendly introduction.  
2. 🦊 Introduces the bot’s name and location.  
3. 💻 Shares the bot’s favorite programming language.  
4. 🔄 Demonstrates updating a `let` variable (`codingFact`) with multiple fun facts.  
5. 👋 Ends with a farewell message from the bot.  

It’s all about **variables, string concatenation, and console output** — a fun way to learn JavaScript basics!

---

## 💻 Code Example
```javascript
console.log("Hello! I'm your coding fun fact guide!");

const botName = "Kaka Sungura";
const botLocation = "the top of that magnificient hill";
const favoriteLanguage = "C++";

console.log("My name is " + botName + " and I live on " + botLocation + ".");
console.log("My favorite programming language is " + favoriteLanguage + ".");

let codingFact;
codingFact = "My favorite programming language is " + favoriteLanguage + ".";
console.log(codingFact);

codingFact = "However, when I am coding in " + favoriteLanguage + ", I usually don't like distractions because I like my privacy!";
console.log(codingFact);

codingFact = "Whenever I am faced with a challenge while coding in " + favoriteLanguage + ", I usually try to conceal my feelings";
console.log(codingFact);

console.log("It was fun sharing these facts with you. Goodbye! - " + botName + " from " + botLocation + ".");
```

## 🔑 Key Concepts Practiced
- 🖥️ `console.log()` — display messages in the terminal

- 🔄 `let` — changeable variables

- 🛑 `const` — constants that cannot be reassigned

- ✨ String concatenation — combining text and variables to create messages

## 🚀 How to Run
- Save the file as trivia-bot.js.

- Open your terminal and navigate to the folder containing the file.

- Run the bot using `Node.js`:

```bash
node trivia-bot.js
```
- 4 🎉 Enjoy fun coding facts and watch the bot introduce itself in the terminal!

## 🌈 Fun Tip
Try changing the bot’s name, location, or favorite language to make your own personalized trivia bot! Experimenting like this is a great way to learn JavaScript variables and strings while having fun.

## LICENSE
MIT License