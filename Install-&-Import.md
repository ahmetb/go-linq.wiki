    $ go get github.com/ahmetalpbalkan/go-linq

~~~go
import .  "github.com/ahmetalpbalkan/go-linq"
~~~

## Start using

Entry point function to the package is  `From(slice)`. The package has enough magic to take slice of any type!
    
~~~go
slice := []string{"foo", "bar", "gopher"}
query := From(slice) ...
~~~

or even mixed types with the help of `linq.T` type:

~~~go
slice := []T{3.14, uint64(9999), 10, int8(7), float32(1.618)}
query := From(slice) ...
~~~
# Next: [[Quickstart by Example|Quickstart]]