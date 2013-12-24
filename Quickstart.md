
## Install
    $ go get github.com/ahmetalpbalkan/go-linq

## Import
~~~go
import .  "github.com/ahmetalpbalkan/go-linq"
~~~

## Start using

Entry point function to the package is  `From([]T)`. This means you will always give slice of type `T` (imported above) to `linq`.

#### Example: static initialization
    
~~~go
slice := []T{"foo", "bar", "gopher"}
query := From(slice) ...
~~~

#### Example: static initialization

~~~go
func toT(arr []string) (out []T){
    out = make([]T, len(arr)
    for i,v := range arr {
         out[i] = v
    }
    return
}

slice := []string{"foo", "bar", "gopher"}
query := From(toT(slice)) ...
~~~

# Next: [[Query Functions]]