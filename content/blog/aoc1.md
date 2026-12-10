---
title: Advent Of code (2015 d1)
description: This is a post on My Blog about leveraging agile frameworks.
date: 2026-09-12
tags: ["Advent of Code", "C"]
---

Link to the original problem [here](https://adventofcode.com/2015/day/1).


I consider this part of the puzzled to be very self-explanatory.
```quote
... (, means he should go up one floor, and a closing parenthesis, ), means he should go down one floor.
```
Here is the code I used to solve this problem. I will be providing some explanation of what I consider to be important.
```c

# include <stdio.h>
# include <string.h>

int main()
{

  FILE *f = fopen("input.txt", "r");

  char ch;
  int floor = 0;

  if (f == NULL)
    {
      printf("A error has occured trying to read the file\n");
      return 0;
    }


  while ( (ch = fgetc(f)) != EOF)
    {
      if ( ch == '(')
        {
          floor += 1;
        }
      else if (ch == ')')
        {
          floor -= 1;
        }
    }

  fclose(f);

  printf("The flor is %d\n", floor);

  return 0;
}

```

`FILE *f = fopen("input.txt", "r");` create a file pointer with the property of `read only`.

`while ( (ch = fgetc(f)) != EOF)
  {
  ...
  } ` 
  `fgetc(f)` Gets the next character of a file, `EOF` is return when 
  you tried a read a file with no content left . This line means, read 
  the next character of the file pointer until the next character is `EOF`.

References:
- [fgetc](https://en.cppreference.com/c/io/fgetc)
- [EOF](https://www.man7.org/linux/man-pages/man3/EOF.3const.html)

