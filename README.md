# ⬡ Nexus Bot — AI FAQ Chatbot

A desktop FAQ chatbot built with Python and Tkinter, powered by **TF-IDF** similarity matching and **NLTK** text preprocessing. Nexus Bot answers questions about AI, Machine Learning, NLP, and related topics through a clean purple-themed GUI.

---

## Screenshot

```
┌─────────────────────────────────────────────┐
│  ⬡  Nexus Bot              AI  •  Online    │
├─────────────────────────────────────────────┤
│  [What is AI?] [Machine learning] [NLP] ... │
├─────────────────────────────────────────────┤
│                                             │
│  Nexus Bot  12:00                           │
│  Hello! I'm Nexus Bot, your AI FAQ         │
│  assistant...                               │
│                                    You      │
│                        What is AI?          │
│                                             │
│  Nexus Bot  12:01                           │
│  Artificial Intelligence is the simulation │
│  of human intelligence in machines.        │
│                                             │
├─────────────────────────────────────────────┤
│  [ Ask Nexus Bot...          ] [Send] [Clr] │
└─────────────────────────────────────────────┘
```

---

## Features

- **TF-IDF matching** — finds the best FAQ answer for any user query
- **NLTK preprocessing** — tokenization, lemmatization, and stopword removal
- **Quick topic chips** — one-click buttons for common questions
- **Color-coded chat bubbles** — bot messages in purple light, user in deep purple
- **Typing delay** — 450ms natural response delay
- **Enter key support** — send messages without clicking
- **Centered window** — opens in the middle of the screen
- **Safe NLTK downloads** — only downloads missing data, no re-downloads on each run
- **Clear chat** — resets conversation with one click
- **Branded footer** — shows tech stack at the bottom

---

## Requirements

- Python 3.8 or higher
- pip packages listed below

---

## Installation

### 1. Clone or download the project

```bash
git clone https://github.com/yourname/nexus-bot.git
cd nexus-bot
```

Or simply download `nexus_bot.py` directly.

### 2. Install dependencies

```bash
pip install nltk scikit-learn numpy
```

> Tkinter comes pre-installed with Python on Windows and macOS.  
> On Linux, install it with:
> ```bash
> sudo apt-get install python3-tk
> ```

### 3. Run the chatbot

```bash
python nexus_bot.py
```

On the first run, Nexus Bot will automatically download the required NLTK data files (`punkt`, `punkt_tab`, `stopwords`, `wordnet`). This only happens once.

---

## Project Structure

```
nexus-bot/
│
├── nexus_bot.py        # Main application file
└── README.md           # This file
```

---

## How It Works

```
User Input
    │
    ▼
Preprocessing (NLTK)
  • Lowercase
  • Tokenize
  • Remove stopwords
  • Lemmatize
    │
    ▼
TF-IDF Vectorization
  • Transform user query
  • Compare with FAQ vectors
    │
    ▼
Cosine Similarity
  • Score each FAQ question
  • Pick highest match (threshold > 0.1)
    │
    ▼
Bot Response → Display in GUI
```

---

## FAQ Topics Covered

| Question | Answer Summary |
|---|---|
| What is AI? | Simulation of human intelligence in machines |
| What is machine learning? | AI subset that learns from data |
| What is supervised learning? | ML trained on labeled data |
| What is unsupervised learning? | Finds patterns in unlabeled data |
| What is deep learning? | Neural networks with multiple layers |
| What is NLP? | Computers understanding human language |
| What is a chatbot? | Software simulating human conversation |
| What is data preprocessing? | Cleaning and preparing raw data |
| What is overfitting? | Model that fails to generalize |
| What is a neural network? | Algorithm that recognizes patterns |

---

## Customization

### Add new FAQ entries

Open `nexus_bot.py` and find the `faq_data` dictionary, then add your own question-answer pairs:

```python
faq_data = {
    "What is AI?": "Artificial Intelligence is ...",
    "Your new question?": "Your answer here.",   # ← add here
}
```

The bot will automatically include your new entry in the TF-IDF index.

### Change the similarity threshold

A lower threshold returns more (but possibly less accurate) answers. A higher threshold is stricter:

```python
if similarities[0][best_idx] > 0.1:   # adjust this value
```

### Change the theme colors

All colors are defined near the top of the file as constants:

```python
PURPLE_DARK   = "#3C3489"
PURPLE_MID    = "#534AB7"
PURPLE_LIGHT  = "#EEEDFE"
```

---

## Dependencies

| Package | Purpose |
|---|---|
| `tkinter` | Desktop GUI (built into Python) |
| `nltk` | Text tokenization, lemmatization, stopwords |
| `scikit-learn` | TF-IDF vectorization and cosine similarity |
| `numpy` | Array operations for similarity scores |

---

## Troubleshooting

**`ModuleNotFoundError: No module named 'tkinter'`**  
Install Tkinter for your OS:
```bash
# Ubuntu / Debian
sudo apt-get install python3-tk

# Fedora
sudo dnf install python3-tkinter
```

**`LookupError: Resource punkt not found`**  
Run this once in a Python shell:
```python
import nltk
nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('stopwords')
nltk.download('wordnet')
```

**Bot always replies "I couldn't find a match"**  
Lower the similarity threshold in `get_bot_response()` from `0.1` to `0.05`.

---

## License

MIT License — free to use, modify, and distribute.

---

## Author

Built with Python, NLTK, and scikit-learn.  
Themed and designed as **Nexus Bot**.
