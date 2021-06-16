# Utils

## Slice to chunks

```go
import "github.com/digital-technology-agency/math/pkg/utils"

inputData := []int{1, 2, 3, 4, 5, 6, 7}
chunks := utils.SliceToChunk(inputData, 3)

/*chunks: [[1 2 3] [4 5 6] [7]]*/


```