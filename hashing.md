# Hashing Documentation

``Jordon Cotton``

``s188044``

``Code Design and Data Structure``

``Prog101``

## I. Requirements Documentation

**1. Description of problem**

**Name**: Hashing

**Problem statement**: Hashing is a technique that maps an arbitrary amount
of data to a value with a fixed length.

- **Problem Specifications**:

1. **Input Information**

- The same input always produces the same output. But only is the hash function is changed.  Different input produces different output

2. **Output Information**

- Creates a single output value.  These output values are also known as hash codes and checksums.  The system adds a certain namount of numbers together thats been chosen then uses the amount that is together out of all the numbers then divides those number by the numbers you've used to get the outcome of a smaller number.

1. **User Interface Information**

- N/A

## II. Design

1. _System Architecture_

![alt text](https://i.imgur.com/vszM4W1.png)

2. _User Interface GIF_

- ``N/A``

1. _Object Information_
- Class

- **Name**: namespace Hashfunction

- Description: A implementation of our own hash using the namespace.

- Base Class: N/A

- **Attributes**: N/A
  
## III Implementation Documentation

**hashing.cpp**

```c++

HashFunction.h

#pragma once
#include <functional>

namespace Hashfunction
{
	typedef std::function< unsigned int(const char*, unsigned int)> Hashfunc;

	//implementation of a basic addition hash
	unsigned int badHash(const char* data, unsigned int length);
	
	//ADD YOUR FUNCTIONS HERE

	//a helper to access a default hash function
	static Hashfunc default = badHash;
}

```

```c++

HashFunction.cpp

#include <iostream>
#include "HashFunction.h"

namespace Hashfunction {
	
	//implemenatation of a basic addition hash 
	unsigned int badHash(const char* data, unsigned int length)
	{
		unsigned int hash = 0;

		for (unsigned int i = 0; i < length; ++i)
			hash += data[i];

			return hash;
	}
}
unsigned int Hashfunction::badHash(const char * data, unsigned int length)
{
	return 0;
}

```
