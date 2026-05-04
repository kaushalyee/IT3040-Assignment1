
# IT3040 - ITPM Assignment 1
## Transliteration Accuracy Testing

This project contains automated test cases for evaluating the accuracy of the Chat Sinhala transliteration function available at [https://www.pixelssuite.com/chat-translator](https://www.pixelssuite.com/chat-translator).

## Objective
The objective of this assignment is to assess how accurately the application converts chat-style Singlish input into Sinhala output.

## Prerequisites
- Python 3.12
- Google Chrome browser

## Installation

### Step 1 - Clone the repository

git clone <your-repo-url>
cd <your-repo-name>

### Step 2 - Install dependencies

- py -m pip install -U pip
- py -m pip install playwright openpyxl
- py -m playwright install

## How to Run

### Step 1 - Fill the Excel file
- Open `Assignment 1 - Test cases.xlsx`
- Fill in TC ID, Input length type, Input, and Expected output columns
- Leave Actual output and Status columns empty

### Step 2 - Run the script

python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 8000 --type-delay-ms 100 --slow-mo-ms 300 --save-every 1 --keep-open


### Step 3 - Check results
- Open `Assignment 1 - Test cases.xlsx`
- Actual output and Status columns will be automatically filled

## Project Structure

test_automation/
|-- test_automation.py
|-- Assignment 1 - Test cases.xlsx
|-- README.md
## Notes
- All 50 test cases are negative test cases (FAIL)
- Test cases cover all 24 Singlish input types
- Do not modify Actual output or Status columns manually
