# Math Quiz Application 

A dynamic and interactive **Math Quiz web application** built using **JavaScript (OOP principles)**.  
Each question is generated randomly with different operands, operators, and scores, making every attempt unique.

---

## Features

- Randomly generated operands and operators for each question
- Supports multiple operators:
  - Addition (+)
  - Subtraction (-)
  - Division (/)
  - Modulus (%)
  - Exponentiation (^)
- Each question has a **random score value**
- Real-time score calculation
- Submit answers using the **Enter key**
- Automatically loads a new question after submission

---

## Object-Oriented Design

This project is built using **strong OOP concepts**:

### `Question` Class
- Responsible for:
  - Generating random operands and operators
  - Calculating the correct answer
  - Validating the user's answer
  - Returning score for each question

### `Quiz` Class
- Manages:
  - Current score
  - Question lifecycle
  - UI updates
  - User interaction flow

This clear separation of responsibilities makes the code **clean, scalable, and maintainable**.

---

## Tech Stack

- **HTML**
- **CSS**
- **JavaScript (ES6+)**
- Object-Oriented Programming (Classes, Encapsulation)

## Future Enhancements

- Timer-based questions

- Difficulty levels

- High score tracking using LocalStorage

- UI animations and transitions

---