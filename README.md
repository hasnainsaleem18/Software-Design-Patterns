# Software Design Patterns in Java

Short examples of the Builder, Factory, Singleton and MVC patterns, plus an object-oriented ATM case study.

## Contents
| Folder | Pattern | Example |
|---|---|---|
| `Builder (1)/` | Builder | `Waiter` (director) assembles a pizza using a `HawaiianPizzaBuilder` |
| `factory (1)/` | Factory | `PostFactory` creates a `BlogPost` or `NewsPost` from a type name |
| `Singleton/` | Singleton (lazy initialisation) | `SingletonTest` shows both references are the same object |
| `MVC-A/MVC-A/src/` | Model-View-Controller | Reads a student's name and roll number in Swing dialogs and prints them |
| `ATM/` | Inheritance and composition | Console ATM with balance inquiry, withdrawal and deposit |

## Run
Compile and run inside a folder:
```bash
cd Singleton
javac *.java && java SingletonTest
```
| Folder | Main class |
|---|---|
| `Builder (1)` | `Main` |
| `factory (1)` | `Client` |
| `Singleton` | `SingletonTest` |
| `MVC-A/MVC-A/src` | `Main` |
| `ATM` | `ATMCaseStudy` |

## ATM demo accounts
| Account | PIN | Available | Total |
|---|---|---|---|
| 12345 | 54321 | $1000 | $1200 |
| 98765 | 56789 | $200 | $200 |

The deposit amount is entered in cents. The dispenser starts with 500 $20 notes.

## Notes
- `factory (1)/Client.java` does not compile as committed: it calls an undefined `post.abc()`. Remove that line to run it.
- `Waiter.constructPizza()` has the topping step commented out, so the printed pizza has no topping.
