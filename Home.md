# ScoreBoardLibrary

**ScoreBoardLibrary** is a C++ library focused on the management of videogame highscore systems.

Scoreboards in this library are based on the C++ standard library's _list_ class and use various of its methods.
The scoreboards the user creates are objects of a _ScoreBoard_ class, which contains the following properties and methods:

**Properties:**
- bool isSortedMax2Min
- list<float> *scores
- list<float>::iterator iterator

**Methods:**
- ScoreBoard()
- ~ScoreBoard()
- void insert(float score)
- void erase(unsigned int position)
- void eraseFirst()
- void eraseLast()
- void eraseHighest()
- void eraseLowest()
- void extract(unsigned int position, float &score)
- void extractFirst(float &score)
- void extractLast(float &score)
- void extractHighest(float &score)
- void extractLowest(float &score)
- void sortMax2Min()
- void sortMin2Max()
- void fillArray(float array[], int arraySize)
- void fillArray(float array[], int arraySize, bool sortMax2Min)
- void clear()
- int getSize()
- float get(unsigned int position)
- float getFirst()
- float getLast()
- float getHighest()
- float getLowest()
- bool sortedMax2Min()
- bool empty()
- list<float> getStdList()
- list<float>::iterator getIterator()

The methods are considered to be divided into 9 groups, which are explained in their respective pages in this wiki.