
```go
package index

import (
	"github.com/gin-gonic/gin"
	"github.com/tangx/rum-gonic/httpx"
)

type Index struct {
	httpx.MethodGet `path:"/index"`
	Name            string `query:"name"`
}

func (index *Index) Output(c *gin.Context) (interface{}, error) {
	return logic(index), nil
}

func logic(index *Index) map[string]string {
	return map[string]string{
		"code":    "200",
		"message": "index.html",
		"name":    index.Name,
	}
}
```