# Factorial

![Факториал числа. Агентство цифровых технологий](https://github.com/digital-technology-agency/math/raw/master/pic/factorial.svg)

The factorial operation is encountered in many areas of mathematics, notably in combinatorics, algebra, and mathematical analysis. Its most basic use counts the possible distinct sequences – the permutations – of **n** distinct objects: there are **n!**.

# Intro
[![Go](https://github.com/digital-technology-agency/math/actions/workflows/go.yml/badge.svg)](https://github.com/digital-technology-agency/math/actions/workflows/go.yml)
[![License](http://img.shields.io/badge/Licence-MIT-brightgreen.svg)](LICENSE)
[![Website dta.agency](https://img.shields.io/website-up-down-green-red/http/shields.io.svg)](https://dta.agency)
[![GitHub release](https://img.shields.io/github/v/release/digital-technology-agency/math)](https://github.com/digital-technology-agency/math/releases/latest)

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
## Recalculate factorial with tree

```go

import "github.com/digital-technology-agency/math"

func Example() {
    n := 4
    value := math.FactorialTreeString(n)
	fmt.Printf("Result: %s", value)
    /*
        Result: 24    
    */ 
}
```