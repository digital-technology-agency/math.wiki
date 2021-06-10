# Placements

![Агентство цифровых технологий. Формула числа размещений](https://github.com/digital-technology-agency/math/raw/master/pic/placements.jpg)

If you are already familiar with combinations, then you will easily notice that in order to find placements, you need to take all possible combinations, and then change the order in each one in all possible ways (that is, in fact, make more **permutations**). Therefore, the number of placements is also expressed in terms of the number of permutations and combinations


# Intro
[![Go](https://github.com/digital-technology-agency/math/actions/workflows/go.yml/badge.svg)](https://github.com/digital-technology-agency/math/actions/workflows/go.yml)
[![License](http://img.shields.io/badge/Licence-MIT-brightgreen.svg)](LICENSE)
[![Website dta.agency](https://img.shields.io/website-up-down-green-red/http/shields.io.svg)](https://dta.agency)
[![GitHub release](https://img.shields.io/github/v/release/digital-technology-agency/math)](https://github.com/digital-technology-agency/math/releases/latest)

```go

import "github.com/digital-technology-agency/math/pkg/combinatorics"

func Example() {
    n := 10
    k := 10
    value := combinatorics.PlacementInt(n,k)
	fmt.Printf("Result: %d", value)
    /*
        Result: 3628800    
    */ 
}
```