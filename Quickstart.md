Here is a crash course `go-linq`! 
Here is what we are going to cover:

1. [From-Where-Select](#1-from-where-select)
2. [Arithmetic Operations](#Arithmetic Operations)
3. Set Operations
4. Joins

Let's create the object model:
~~~go
type Person struct {
	name string
	age  int
}
type Pet struct {
	name  string
	owner *Person
}
~~~

and we will need some initial data:

~~~go
clara := Person{"Clara", 14}
tim := Person{"Tim B.", 21}
jeremy := Person{"Jeremy", 12}
julia := Person{"Julia", 18}
emma := Person{"Emma", 20}

buddy := Pet{"Buddy", &tim}
lucky := Pet{"Lucky", &julia}
tucker := Pet{"Tucker", &jeremy}
oscar := Pet{"Oscar", &jeremy}
ruby := Pet{"Ruby", &clara}
roxie := Pet{"Roxie", &clara}

owners := []T{&clara, &tim, &jeremy, &julia, &emma}
pets := []T{&buddy, &lucky, &tucker, &oscar, &ruby, &roxie}
~~~

## 1. From-Where-Select

**Query:** Names of the pet owners older than 18 years old.

Our query will look like `From(owners).Where(over18).Select(getName).Results()` here is full implementation:

~~~go
over18 := func(in T) (bool,error){
     return in.(*Person).age >= 18, nil
}
getName := func(in T) (T, error){
     return in.(*Person).name, nil
}
names, err := From(owners).Where(over18).Select(getName).Results()
~~~

As you see, every LINQ function returns an additional `error` parameter in case a processing error occurs in the passed query function and this error will be carried on as the final error in `err` variable. Here, `names` field has type of `[]T`, you can assert type to string and use it.



# &rarr; Next: [[Parallel LINQ]]