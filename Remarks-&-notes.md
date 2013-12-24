### Passing Pointers vs Values

In the examples, you might see passing slice of arrays vs slice of pointers to LINQ functions. This is merely a matter of choice. Only thing you should not forget is, while making type assertions if you are using pointers (assume `var in linq.T`), you have to write `in.(*Person).name` and if you are using values `in.(Person).name`.

If your structs are big and expensive to copy, use pointers. Read more on: [Should I define methods on values or pointers?](http://golang.org/doc/faq#methods_on_values_or_pointers).

### Error Handling

Until now, you may have noticed most of the predicate/projection functions return an `error` field along with a `bool` or `linq.T`. Although this slightly makes your code longer and unreadable, this is the convenient way of passing errors around in Go.

At any point in the query chain, an error returned from a query function will be carried on until a function that returns a result value like `Result()`, `Average()`, `FirstOrNil()` etc. Again, as a Go convention you should always handle errors returned from this package.

In a long call chain in which there are multiple code paths query methods can return an error, it may be painful to keep track. Therefore for debugging reasons, consider rewriting error messages you got.

The errors returned from LINQ package itself are defined in [Variables](http://godoc.org/github.com/ahmetalpbalkan/go-linq#pkg-variables) section of GoDoc.

# Next: [[FAQ]]