# Password Generator (Java)

A command-line password generator in Java. You choose how many letters, digits and symbols the password should contain, and it builds a random password with that mix.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)

## Features

- Asks for the number of letters, numbers and symbols.
- Picks random characters from each set and shuffles them, so the character types are not grouped together.
- Object-oriented design: the generation logic is in a reusable `PassGenerator` class with getters and setters, separate from the console interaction in `Main`.
- Documented with Javadoc comments.

## Run it

Requires JDK 17 or later (it uses `Random.nextInt(origin, bound)`).

```bash
git clone https://github.com/Amin-nekouei/Password_Generator.git
cd Password_Generator
javac -d out src/com/nekouei/amin/*.java
java -cp out com.nekouei.amin.Main
```

## Example

```
Welcome to the MyPassword Generator!
How many letters would you like in your password?
8
How many symbols would you like?
2
How many numbers would you like?
2
Your generated password is: (a random 12-character password)
```

## Author

**Amin Nekouei** · [LinkedIn](https://www.linkedin.com/in/amin-nekouei) · [GitHub](https://github.com/Amin-nekouei)
