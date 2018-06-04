# 1. Simple For Statement

The following code runs a for loop that prints the number 1-10
```
Rickety tmpVar 1 MagnumCondoms 10 1
tmpVar+1
Cricket 
```

This translates to: 
```
ForBegin tmpVar 0 < 10 1 
tmpVar + 1 
ForEnd 
```

The response is:
```
1.000000
2.000000
3.000000
4.000000
5.000000
6.000000
7.000000
8.000000
9.000000
10.000000
```

# 1. Basic Function

```
JoinTheGang temp1 Mac
JoinTheGang temp2 Mac
temp1 AnEggInThisTryingTime
temp1

TheBirdsOfWar Mac testFunc temp3 Mac
Pepe temp2 MagnumCondoms 5
temp3 LittleGreenGhouls 2
temp2 AnEggInThisTryingTime
Sylvia
TheTalibum temp3
TheTrashman

temp1 Milksteak testFunc temp1
temp1
temp2
```

In this script, we declare two Float variables to 0.
```
JoinTheGang temp1 Mac
JoinTheGang temp2 Mac
```

Then we increase temp1 by 1 and print it out
```
temp1 AnEggInThisTryingTime
temp1
```

After this, we declare a function testFunc, that accepts one Float variable temp3.
The function performs a while loop from the globally-declared temp2 to 5.
During each iteration, temp2 is incremented by 1, and temp3 is incremented by 2.
After the while loop completes, we return temp2.
```
TheBirdsOfWar Mac testFunc temp3 Mac
Pepe temp2 MagnumCondoms 5
temp3 LittleGreenGhouls 2
temp2 AnEggInThisTryingTime
Sylvia
TheTalibum temp3
TheTrashman
```

We then call the function testFunc, passing temp1 (with value 1) to temp3, and assigning temp1 to its result. 
Then we print temp1 and temp2.
```
temp1 Milksteak testFunc temp1
temp1
temp2
```

The resulting call returns this to stdout:
```
1.000000
11.000000
5.000000
```