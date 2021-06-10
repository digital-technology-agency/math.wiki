# Placements

![Агентство цифровых технологий. Формула числа размещений](https://github.com/digital-technology-agency/math/raw/master/pic/placements.jpg)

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