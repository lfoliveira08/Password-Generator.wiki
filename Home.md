**Password Generator** is a robust, secure console application built with **C# and .NET**. It is designed to generate high-entropy passwords to secure your digital accounts.

## 🚀 Features
* **C# Powered:** Built on the robust .NET framework.
* **Cryptographically Secure:** Uses `System.Security.Cryptography` instead of standard `Random` for true unpredictability.
* **Customizable:** Define length, complexity, and character sets.
* **Cross-Platform:** Runs on Windows, Linux, and macOS via .NET Core / .NET 5+.

## ❓ Why use this tool?
Standard random number generators (like `System.Random` in C#) are predictable and not safe for passwords. This tool utilizes the `RandomNumberGenerator` class to ensure that every character generated is cryptographically secure.

## Navigation
* [[Installation]] - How to build and run the project.
* [[Usage Guide]] - Command line arguments and examples.
* [[Technical Details]] - Implementation details for developers.