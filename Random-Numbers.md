NAS2D originally provided a Random interface with a [Mersenne Twister](https://en.wikipedia.org/wiki/Mersenne_Twister) implementation for easy generation of random numbers. The C++11 standards, however, provide a much better implementation and so this interface was deprecated in favor of using the standard library.

For information on how to use the C++11 random interface, see [&lt;random&gt;](http://www.cplusplus.com/reference/random/).

Example code using a Mersenne Twister PRNG engine:

```cpp
#include <iostream>
#include <random>

int main(int argc, char *argv[])
{
	std::random_device rd;
	std::mt19937 generator(rd());
	std::uniform_int_distribution<int> dist(1, 6);

	for(int i = 0; i < 10; ++i)
		std::cout << dist(generator) << std::endl;

	return 0;
}
```