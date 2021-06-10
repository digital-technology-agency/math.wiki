# Permutation


### _**Pn** = **n!**_

```go

import "github.com/digital-technology-agency/math"

func Example() {
    n := 4
    value := math.PermutationsInt(n)
	fmt.Printf("Result: %d", value)
    /*
        Result: 24    
    */ 
}
```