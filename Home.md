```
Author: tridivb
Branch: guessing_game
Commit: f4f42f725bffe08bc97ca38a4179addf61e14921
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build succeeded | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build succeeded | ✅ |
|  |  | Guess 1 out of 1 numbers | ❌ |
|  |  | Guess after some searching | ❌ |

# Encountered errors

<details><summary><b>Homework 3 | Guessing game | Guess 1 out of 1 numbers</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,8 +1,6 @@

 Welcome to the GUESSING GAME!
 I will generate a number and you will guess it!
-Please provide the smallest number:
-Please provide the largest number:
+Please provide the smallest number: 
+Please provide the largest number: 
 I've generated a number. Try to guess it!
-Please provide the next guess:
-You've done it! You guessed the number 1 in 1 guesses!
-1
+Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number:
Please provide the largest number:
I've generated a number. Try to guess it!
Please provide the next guess:
You've done it! You guessed the number 1 in 1 guesses!
1

```


--------

</details>


<details><summary><b>Homework 3 | Guessing game | Guess after some searching</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,12 +1,8 @@

 Welcome to the GUESSING GAME!
 I will generate a number and you will guess it!
-Please provide the smallest number:
-Please provide the largest number:
+Please provide the smallest number: 
+Please provide the largest number: 
 I've generated a number. Try to guess it!
-Please provide the next guess:
-Your number is too small. Try again!
-Please provide the next guess:
-Your number is too big. Try again!
-Please provide the next guess:
-You've done it! You guessed the number 1 in 3 guesses!
-1
+Please provide the next guess: Your number is too small. Try again!
+Please provide the next guess: Your number is too big. Try again!
+Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number:
Please provide the largest number:
I've generated a number. Try to guess it!
Please provide the next guess:
Your number is too small. Try again!
Please provide the next guess:
Your number is too big. Try again!
Please provide the next guess:
You've done it! You guessed the number 1 in 3 guesses!
1

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
