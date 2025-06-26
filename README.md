# 📞 Java Swing Dial Pad

A simple Java-based Dial Pad GUI application using **Swing**, which simulates a phone dialer interface and plays a ringtone when a valid 10-digit number is entered.

## 💡 Features

- Number pad with digits 0-9 and backspace.
- Dropdown for selecting international country codes.
- Displays the selected number.
- Plays a ringtone when the "Call" button is pressed (only if 10 digits are entered).
- Identifies the selected country based on the code.

## 🛠️ Technologies Used

- Java Swing for GUI
- Java Sound API for audio
- OOP concepts in Java


## 🚀 How to Run

1. Clone the repository or download the source files.
2. Make sure Java is installed on your system (`java -version`).
3. Place a `standardringtone.wav` file at : Downloads folder
   Or update the path in the code:
   
   ```java
   File audioFile = new File("YOUR_PATH\\standardringtone.wav");

4. Run
   ```java
   javac Dialpad.java
   java Dialpad


