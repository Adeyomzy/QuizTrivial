# QuizTrivial 🎯

A simple and interactive trivia quiz application built with Python and Tkinter. Answer true/false questions fetched from the Open Trivia Database API and track your score in real-time.

## Features

- 🎮 **Interactive GUI** - User-friendly interface built with Tkinter
- 📊 **Real-time Scoring** - Track your score as you progress through the quiz
- 🌐 **API Integration** - Fetches random trivia questions from the Open Trivia Database
- ✅ **True/False Questions** - Simple and engaging boolean-type questions
- 🎨 **Clean Design** - Professional theme with color-coded feedback

## Project Structure

```
QuizTrivial/
├── main.py              # Entry point of the application
├── ui.py                # GUI implementation using Tkinter
├── quiz_brain.py        # Quiz logic and answer validation
├── question_model.py    # Question class definition
├── data.py              # API integration to fetch questions
├── test.py              # Test file for development
├── images/              # UI assets (true.png, false.png)
└── README.md            # This file
```

## How It Works

1. **Data Fetching** (`data.py`): Retrieves 10 random true/false trivia questions from the Open Trivia Database API
2. **Question Model** (`question_model.py`): Stores question text and correct answer
3. **Quiz Brain** (`quiz_brain.py`): Manages quiz state, tracks score, and validates answers
4. **User Interface** (`ui.py`): Displays questions and answer buttons in a Tkinter window
5. **Main** (`main.py`): Orchestrates all components and starts the application

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/adeyomzy/QuizTrivial.git
   cd QuizTrivial
   ```

2. **Install dependencies**
   ```bash
   pip install requests
   ```

3. **Ensure you have Python 3.x installed** (Tkinter comes with Python by default)

## Usage

Run the application from the command line:

```bash
python main.py
```

The quiz window will open with:
- A score display at the top
- A question displayed in the center
- True and False buttons for answering

Click the True or False button to answer each question. Your score updates automatically, and the canvas background changes to provide visual feedback:
- **Green** = Correct answer
- **Red** = Incorrect answer

The quiz ends when all questions are answered, and buttons become disabled.

## Requirements

- Python 3.x
- `tkinter` (included with Python)
- `requests` (for API calls)

## API Information

This project uses the [Open Trivia Database](https://opentdb.com/) API to fetch questions.

**API Endpoint**: `https://opentdb.com/api.php`

**Parameters Used**:
- `amount`: 10 (number of questions)
- `type`: boolean (true/false questions only)

## Code Example

Here's a quick overview of the main flow:

```python
# Fetch questions from API
from data import question_data
from question_model import Question
from quiz_brain import QuizBrain
from ui import QuizInterface

# Create question bank
question_bank = [Question(q["question"], q["correct_answer"]) for q in question_data]

# Initialize quiz and UI
quiz = QuizBrain(question_bank)
quiz_ui = QuizInterface(quiz)
```

## Future Enhancements

- [ ] Add difficulty levels (Easy, Medium, Hard)
- [ ] Support multiple question types (multiple choice, etc.)
- [ ] Add a leaderboard or score history
- [ ] Implement different quiz categories
- [ ] Add a timer for each question
- [ ] Create a results summary screen

## Contributing

Feel free to fork this project and submit pull requests for any improvements!

## License

This project is open source and available under the MIT License.

## Author

Created as an interactive learning project for Python GUI development and API integration.

---

**Enjoy the quiz! 🚀**
