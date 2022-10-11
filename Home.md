```
Author: tridivb
Branch: fortune_teller
Commit: d4122a77c29fdaa9148f1e33f0dbde9483f4c0c1
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build succeeded | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |
|  |  | Fortune telling checks out for me in autumn | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,7 +1,9 @@

 Welcome to the fortune teller program!
 Please enter your name:
-Please enter the time of the year when you were born:
+Please enter the time of year when you were born:
 (pick from 'spring', 'summer', 'autumn', 'winter')
 Please enter an adjective:
 Please enter another adjective:
+
+Here is your description:
 You, the clever STL guru that eats UB for breakfast

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of the year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
You, the clever STL guru that eats UB for breakfast

```


--------

</details>


<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for me in autumn</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,7 +1,9 @@

 Welcome to the fortune teller program!
 Please enter your name:
-Please enter the time of the year when you were born:
+Please enter the time of year when you were born:
 (pick from 'spring', 'summer', 'autumn', 'winter')
 Please enter an adjective:
 Please enter another adjective:
+
+Here is your description:
 I, the clever coding beast that finds errors quicker than the compiler

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of the year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
I, the clever coding beast that finds errors quicker than the compiler

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
