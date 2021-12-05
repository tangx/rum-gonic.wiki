
## 定义一个控制器

```go
type RedisAgent struct {
	Addr string
	Port int
}

func (r *RedisAgent) ServerAddr() string {
	return fmt.Sprintf("%s:%d", r.Addr, r.Port)
}
```

## 初始化

```go

type RedisKey string

const (
	redisOnlineKey RedisKey = "online"
)

var RedisOnlineAgent = &RedisAgent{
	Addr: "Online-agent",
	Port: 6379,
}

func FromRedisAgentOnline(ctx context.Context) *RedisAgent {
	val := rum.FromContextValue(ctx, redisOnlineKey)

	return val.(*RedisAgent)
}

func WithRedisInject() rum.ContextInjectorFunc {
	return rum.WithContextValue(redisOnlineKey, RedisOnlineAgent)
}
```


## 注入

```go
package main

import (
	"github.com/tangx/rum-gonic/internal/example/apis/index"
	"github.com/tangx/rum-gonic/pkg/middlewares"

	"github.com/tangx/rum-gonic/rum"
)

func main() {

	r := rum.Default()
	r.WithContextCompose(
		redis.WithRedisInject(),
	)

	r.Register(&index.Index{})

	if err := r.Run(); err != nil {
		panic(err)
	}
}

```

## 使用


```go
package index

import (
	"context"

	"github.com/gin-gonic/gin"
	"github.com/tangx/rum-gonic/internal/example/injector/redis"
	"github.com/tangx/rum-gonic/pkg/httpx"
)

type Index struct {
	httpx.MethodGet `path:"/index"`
	Name            string `query:"name"`
}

func (index *Index) Output(c *gin.Context) (interface{}, error) {

	return logic(c, index), nil
}

func logic(ctx context.Context, index *Index) map[string]string {

	ra := redis.FromRedisAgentOnline(ctx)

	return map[string]string{
		"redis-agent": ra.ServerAddr(),
		"code":        "200",
		"message":     "index.html",
		"name":        index.Name,
	}
}

```