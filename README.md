# Survey Feedback Analyzer using Python

## Project Overview
The Survey Feedback Analyzer is a beginner-level Python project designed to collect, clean, and analyse customer feedback. It helps identify frequently used words, calculate average customer ratings, find the longest feedback, and extract unique words from customer comments.

This project demonstrates how Python can be used to organise text data and generate meaningful insights from customer feedback.

## Objectives
- Collect and store customer feedback using Python dictionaries and lists.
- Allow users to add new customer feedback and ratings.
- Clean text by removing punctuation, extra spaces, and converting text to lowercase.
- Count how many feedback entries contain specific words.
- Calculate the average customer rating.
- Identify the customer who provided the longest feedback.
- Extract unique words from all customer feedback.

## Tools and Technologies Used
- **Python**
- Google Colab
- Python Data Structures: Lists, Dictionaries and Sets
- Python Concepts: Loops, Conditional Statements, Functions and String Methods

## Project Workflow

### Step 1: Data Collection
Created a preloaded dictionary containing customer serial numbers, names, feedback comments, and ratings.

### Step 2: Adding New Feedback
Collected additional customer details through user input and appended them to the existing dictionary.

### Step 3: Text Cleaning
Cleaned customer feedback by:
- Removing punctuation marks.
- Removing unnecessary spaces.
- Converting all text into lowercase.
- Updating the original feedback data.

### Step 4: Word Count Analysis
Created a user-defined function called `count_word_in_feedbacks(word)` to count how many feedback entries contain specific words, such as:
- Good
- Poor
- Excellent

### Step 5: Final Data Analysis
Performed the following analysis:
- Displayed the final cleaned feedback data.
- Calculated the average customer rating.
- Identified the longest customer feedback based on word count.
- Extracted unique words from all customer comments.

## Key Python Concepts Learned
- Variables and Data Types
- Lists and Dictionaries
- User Input using `input()`
- For Loops
- Conditional Statements (`if`)
- Functions (`def` and `return`)
- String Methods (`lower()`, `replace()`, `split()`)
- Built-in Functions (`sum()`, `len()`, `sorted()`)
- Sets and Unique Values

## Project Results

The project successfully demonstrated how customer feedback can be cleaned and analysed using Python.

The analysis includes:
- Total number of customer records.
- Average customer rating.
- Word frequency for selected keywords.
- Longest customer feedback.
- Total number of unique words.

## Learning Outcome
Through this project, I gained practical knowledge of Python fundamentals and learned how to apply programming concepts to a real-world customer feedback analysis scenario.

I also improved my understanding of data cleaning, text processing, functions, loops, and basic data analysis.

## Conclusion
The Survey Feedback Analyzer demonstrates how Python can transform raw customer comments into organised and useful information. It provides a foundation for understanding text analysis and developing more advanced data analytics projects.

**Project Type:** Python Fundamentals – Mini Project  
**Platform:** Google Colab
