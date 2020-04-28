```c++
void extract(unsigned int position, float &score);
```
Erases the score stored in the given position and saves it in the given variable.
```c++
void extractFirst(float &score);
```
Erases the score stored in the first position of the scoreboard, which depends on the current order, and saves it in the given variable.
```c++
void extractLast(float &score);
```
Erases the score stored in the last position of the scoreboard, which depends on the current order, and saves it in the given variable.
```c++
void extractHighest(float &score);
```
Erases the highest score in the scoreboard and saves it in the given variable.
```c++
void extractLowest(float &score);
```
Erases the lowest score in the scoreboard and saves it in the given variable.