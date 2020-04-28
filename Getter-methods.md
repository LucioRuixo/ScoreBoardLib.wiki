```c++
int getSize();
```
Returns the amount of scores currently stored in the scoreboard.
```c++
float get(unsigned int position);
```
Returns the value stored in the given position.
```c++
float getFirst();
```
Returns the value stored in the first position of the scoreboard, which depends on its order.
```c++
float getLast();
```
Returns the value stored in the last position of the scoreboard, which depends on its order.
```c++
float getHighest();
```
Returns the highest value stored in the last position of the scoreboard, which depends on its order.
```c++
float getLowest();
```