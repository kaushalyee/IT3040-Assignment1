# IT3040 - ITPM Assignment 1

### Automated Transliteration Accuracy Testing for Sinhala Chat Systems

---

## 📌 Project Overview

This project implements automated testing using Playwright to evaluate the accuracy of the **Sinhala transliteration feature** available at:
https://www.pixelssuite.com/chat-translator

It focuses on identifying inaccuracies when converting **Singlish (chat-style Sinhala written in English)** into proper Sinhala text through structured negative testing.

---

## 🧰 Tech Stack

| Category      | Technology    |
| ------------- | ------------- |
| Language      | Python 3.12   |
| Automation    | Playwright    |
| Data Handling | OpenPyXL      |
| Browser       | Google Chrome |

---

## 🚀 Key Features

* Automated testing of Sinhala transliteration functionality
* Excel-driven test case execution
* Detection of incorrect transliteration outputs
* Supports multiple Singlish input variations
* Automatic result logging (Actual Output & Status)
* Covers diverse negative testing scenarios

---

## ⚙️ DevOps & Tooling

* **Automation Framework:** Playwright
* **Test Data Management:** Excel (OpenPyXL)
* **Execution:** CLI-based Python script
* **Testing Strategy:** Negative testing (FAIL scenarios)
* **CI/CD (Optional Extension):** Can be integrated with GitHub Actions for automated test runs
* **Deployment:** Local execution environment

---

## 🏁 Getting Started

### Step 1 – Clone the Repository

```bash
git clone <your-repository-link>
cd test_automation
```

### Step 2 – Install Dependencies

```bash
py -m pip install -U pip
py -m pip install playwright openpyxl
py -m playwright install
```

### Step 3 – Run the Automation Script

```bash
python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 8000 --type-delay-ms 100 --slow-mo-ms 300 --save-every 1 --keep-open
```

---

## 📊 API Documentation

| Endpoint           | Method | Description                                         |
| ------------------ | ------ | --------------------------------------------------- |
| `/chat-translator` | GET    | Loads the transliteration interface                 |
| `/translate`       | POST   | Processes Singlish input and returns Sinhala output |
| `/status`          | GET    | Checks system availability                          |

---

## 🧪 Testing Approach

* 50 test cases designed as **negative scenarios (expected failures)**
* Covers all **24 Singlish input types**
* Includes:

  * Slang and informal phrases
  * Spelling variations
  * Mixed English-Sinhala inputs
  * Emojis and punctuation
  * Numeric and hybrid formats

---

## 📂 Project Structure

```
test_automation/
│── test_automation.py
│── Assignment 1 - Test cases.xlsx
│── README.md
```

---

## ⚠️ Important Notes

* Do NOT manually edit **Actual Output** or **Status** columns
* Ensure the Excel file is **closed before execution**
* Repository must be **publicly accessible**
* All test cases are uniquely created

---

## 👤 Author

**N.D.K.G.D.K.B Manawasinghe**
IT23850064
