# Lox Interpreter (Java)

This is a simple implementation of the Lox programming language interpreter in Java, based on the book "Crafting Interpreters" by Robert Nystrom.

## Project Structure

- `src/lox/`
  - [`Lox.java`](src/lox/Lox.java): Entry point and main runner for the interpreter.
  - [`Scanner.java`](src/lox/Scanner.java): Tokenizes the source code.
  - [`Token.java`](src/lox/Token.java): Represents individual tokens.
  - [`TokenType.java`](src/lox/TokenType.java): Enum for all token types.

## How to Run

1. Compile the source files:

   ```sh
   javac -d bin src/lox/*.java
