# Bubble Sorting

``Jordon Cotton``

``s188044``

``Code Design and Data Structure``

``prog 101``

## I. Requirements

1. Description of Problem

- **Name**: Bubble Sorting

- **Problem Statement**: Bubble sort iterates through an array, from the first element to the last.  It compares each element and swaps them as needed.  The process is repeated until the data is sorted.
  
- **Problem Specifications**: For each element ``i`` in the array. Compare to each element ``j``. If j is lest than ``i``, swap the values. Repeat until ordered.

2. **Input Information**

- ``N/A``

3. **Output Information**

- The Output should be if u have numbers or letters out of order then you can implement code that will allow you to Iterate through all letters and numbers in a loop them order them in how its suppose to be actually implemented.

1. **User Interface Information**

- ``N/A``

## II. Design

1. _System Architecture_

   - ``N/A``

2. _User Interface GIF_

```c++

1. _Object Information_

- Name: sort

- Description: This a vairable for the struct function

- Base Class: N/A

- Attributes: N/A

```

- **Name**: Hero

- **Description**: Holds the health and returns the health less the constructor of health.
  
- **Type**:
  
- **Range of Acceptable Values**:

```c++
  
1. **Operations**:
  
- Prototype: Hero lowest(Hero arr[], int size)
  
- Description: put heros into a array and draw the size using a loop to go until it a ending point.
  
- Pre-Condition:
  
- Post-Condition:

- Visibility: Public

```

## III Implementation Documentation

**Sorting.cpp**

```c++

#include <iostream>

struct Hero
{
	int mHealth = 0;

	bool operator <(Hero something)
	{
		return mHealth < something.mHealth;
	}
};

Hero lowest(Hero arr[], int size)
{
	for (int i = 0; i < size; i++)
	{
		for (int j = 0; j < size; i++)
		{
			if (arr[i] < arr[j])
			{
				
				arr[i] = arr[j];

			}
		}
	}
}

int main()
{
	Hero something(100);
	Hero something(100);  
}

```
