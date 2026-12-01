# 🤖 Systems and Process Automation with Python

This project automates an end-to-end daily sales reporting workflow using Python. It uses GUI automation to download a sales database from Google Drive, processes the Excel file to calculate key business indicators, and automatically sends a summary report via Gmail.

## ✨ Features

1. **🌐 Automated Navigation & Download:** Opens Google Chrome, navigates to a specified Google Drive folder, and downloads the sales spreadsheet (`Vendas - Dez.xlsx`).

2. **📊 Data Analysis:** Reads the downloaded Excel file using `pandas` and calculates:
   * 💰 **Total Revenue** (`Valor Final`)
   * 📦 **Total Quantity of Products Sold** (`Quantidade`)

3. **📧 Automated Email Reporting:** Opens Gmail in a new tab, composes a new email with the calculated metrics, and sends it to the designated recipient.

4. **🎯 Coordinate Finder:** Includes a utility cell to help you find the exact `(x, y)` mouse coordinates for your screen resolution.

## 🛠️ Technologies & Libraries Used

* 🐍 **Python 3.x**
* 📓 **Jupyter Notebook**
* 🖱️ [**PyAutoGUI**](https://pyautogui.readthedocs.io/en/latest/quickstart.html)**:** For controlling the mouse and keyboard.
* 📋 **Pyperclip:** For copying and pasting text (useful for handling special characters and multi-line strings).
* 🐼 **Pandas:** For reading and analyzing the Excel dataset.
* 📑 **OpenPyXL:** Engine required by `pandas` to read `.xlsx` files.

## 📋 Prerequisites

* 💻 **Operating System:** Windows (the script uses the `Win` key and `Ctrl` hotkeys).
* 🌐 **Browser:** Google Chrome installed and logged into your Google account (for Gmail and Google Drive access).

## 🚀 Installation

1. Clone or download this repository to your local machine.
2. Install the required Python libraries using `pip`:

```bash
pip install pyautogui pyperclip pandas openpyxl
```

## ⚙️ Configuration & Customization

Because `pyautogui` relies on fixed screen coordinates and local file paths, you will need to adjust a few values before running the notebook:

1. **📍 Screen Coordinates:**
   Mouse click positions (`x`, `y`) vary depending on your monitor resolution and browser layout. Use the **"Find my position"** cell at the bottom of the notebook to get the correct coordinates for your screen:

   ```python
   import time
   import pyautogui
   
   time.sleep(5)
   print(pyautogui.position())
   ```

   Run the cell, hover your mouse over the target button within 5 seconds, and update the coordinates in the script.

2. **📂 File Path:**
   Update the `caminho` variable in the data analysis cell to match your local Downloads folder:

   ```python
   caminho = r"C:\Users\YourUsername\Downloads\Vendas - Dez.xlsx"
   ```

3. **✉️ Recipient Email:**
   Update the `email_destinatario` variable in the email cell with the target email address.

## ▶️ How to Run

1. Open the Jupyter Notebook (`.ipynb` file).
2. Ensure your mouse and keyboard are free, as `pyautogui` will take control of them during execution.
3. Run the cells sequentially.
   * 💡 *Tip:* If you need to abort the script while it is running, quickly move your mouse cursor to any of the four corners of your screen to trigger PyAutoGUI's built-in failsafe.