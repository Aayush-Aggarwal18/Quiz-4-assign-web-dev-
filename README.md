# Prompt Quizzer: A Quiz Game
 
A simple JavaScript quiz game that runs entirely in the browser console. It uses `prompt()` to ask questions and `alert()` to give instant feedback, with no HTML or DOM manipulation required.
 
## Features
 
- Five quiz questions stored in an array of objects
- Loops through every question with a `for` loop
- Takes input with `prompt()` and gives feedback with `alert()`
- Cleans answers with `toLowerCase()` and `trim()`, so capital letters and extra spaces don't matter
- Tracks the score and shows the final result out of the total
- Score-based message at the end
- Handles the Cancel button and offers a "play again" option
## Technologies Used
 
- JavaScript (ES6)
- Browser console
## How to Run
 
1. Clone the repository:
```bash
git clone https://github.com/<your-username>/prompt-quizzer.git
```
2. Open `quiz.js` and copy all of the code.
3. Open any browser (Chrome, Edge or Firefox) and press `F12` to open Developer Tools.
4. Go to the **Console** tab, paste the code and press **Enter**.
5. Answer each prompt and see the feedback and final score.
## Sample Questions
 
| Question | Answer |
|---|---|
| What is the capital of France? | Paris |
| Which planet is known as the Red Planet? | Mars |
| What is 5 + 7? | 12 |
| Which language is used to style web pages? | CSS |
| Which language is used for web development logic in the browser? | JavaScript |
 
## How It Works
 
1. `quizQuestions` holds each question and its correct answer.
2. `runQuiz()` sets `score` to 0 and loops through the questions.
3. Each answer is lowercased and trimmed, then compared with the correct answer using `if...else`.
4. A correct answer adds 1 to the score, and either way an alert shows the result.
5. At the end, an alert shows the final score with a short message.
## Project Structure
 
```
prompt-quizzer/
├── quiz.js
└── README.md
```
 
## Learning Outcomes
 
- Using arrays, loops, conditionals and functions
- Taking input with `prompt()` and showing output with `alert()`
- Validating input with string methods
- Tracking a score with a variable
## Future Improvements
 
- Add more questions
- Multiple-choice options
- A timer for each question
- Hints for wrong answers
- Saving high scores with local storage
## Author
 
**AAYUSH AGGARWAL**
GitHub:https://github.com/Aayush-Aggarwal18/Quiz-4-assign-web-dev
 
