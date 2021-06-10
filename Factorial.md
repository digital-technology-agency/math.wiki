# Factorial

![Факториал числа. Агентство цифровых технологий](https://github.com/digital-technology-agency/math/raw/master/pic/factorial.svg)

The factorial operation is encountered in many areas of mathematics, notably in combinatorics, algebra, and mathematical analysis. Its most basic use counts the possible distinct sequences – the permutations – of **n** distinct objects: there are **n!**.


```go

import "github.com/digital-technology-agency/math"

func Example() {
    n := 4
    value := math.FactorialInt(n)
	fmt.Printf("Result: %d", value)
    /*
        Result: 24    
    */ 
}
```