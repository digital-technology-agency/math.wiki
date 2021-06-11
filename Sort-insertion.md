# Sort insertion

# Intro
[![Go](https://github.com/digital-technology-agency/math/actions/workflows/go.yml/badge.svg)](https://github.com/digital-technology-agency/math/actions/workflows/go.yml)
[![License](http://img.shields.io/badge/Licence-MIT-brightgreen.svg)](LICENSE)
[![Website dta.agency](https://img.shields.io/website-up-down-green-red/http/shields.io.svg)](https://dta.agency)
[![GitHub release](https://img.shields.io/github/v/release/digital-technology-agency/math)](https://github.com/digital-technology-agency/math/releases/latest)

Input : `[]int {5, 6, 2, 4, 3, 1}`

```go

import "github.com/digital-technology-agency/math/pkg/sort"

func Example() {
    input := []int {5, 6, 2, 4, 3, 1}
    result := sort.Insertion(input)
	fmt.Printf("Result: %v", value)
    /*
        Result: [] {1, 2, 3, 4, 5, 6}    
    */ 
}
```