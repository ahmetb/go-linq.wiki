Here is a crash course `go-linq`! 
Here is what we are going to cover:

1. From-Where-Select
2. Arithmetic Operations and Ordering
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

**Query:** Find names of the pet owners older than 18 years old.

Our query will look like `From(owners).Where(over18).Select(getName).Results()` here is full implementation:

~~~go
over18 := func(in T) (bool,error){
     return in.(*Person).age >= 18, nil
}
getName := func(in T) (T, error){
     return in.(*Person).name, nil
}
names, err := From(owners).Where(over18).Select(getName).Results()
// return: {&tim, &julia, &emma}
~~~

As you see, every LINQ function returns an additional `error` parameter in case a processing error occurs in the passed query function and this error will be carried on as the final error in `err` variable. Here, `names` field has type of `[]T`, you can assert type to string and use it.

## 2. Arithmetic Operations and Ordering

**Query:** Find average age of pet owners.

First, our query should extract ages of Persons and then average them.

~~~go
getAge := func(in T) (T, error) { return in.(*Person).age, nil }
avgAge, error := From(owners).Select(getAge).Average() // return: 17.0
~~~

Sum of all ages can be obtained by `.Sum()` function as well.

The package internally handles type assertions needed for arithmetics on [numeric types](http://golang.org/ref/spec#Numeric_types)

***

**Query:** Find oldest pet owner.

First we will sort the pet owners by age, then we will reverse it to get descending order and we will take the first element. Or better, we just take the last element when it is sorted.

~~~go
lessByAge := func(this, that T) bool {
    return this.(*Person).age < that.(*Person).age
} // this is our comparator function 'less'

oldest, err := From(owners).OrderBy(lessByAge).Reverse().FirstOrNil() // return &tim

// or better:
// oldest, err := From(owners).OrderBy(lessByAge).LastOrNil()
~~~

***

**Query:** Find age of youngest pet owner

First we will extract ages into a new query and then find the minimum element.

~~~go
ages := func(in T) (T, error) {
    return this.(*Person).age, nil
}
youngest, err := From(owners).Select(ages).MinInt() // return: 12

// or better:
// oldest, err := From(owners).OrderBy(lessByAge).LastOrNil()
~~~

3. Set Operations

Assume we have two pet shops in town

~~~go
shop1Members := []T{&jeremy, &julia, &emma}
shop2Members := []T{&clara, &tim, &julia, &emma}
~~~

**Query:** Find pet owners member of both shops. Then find only Shop-1 members. Then find all members.

~~~go
both, err := From(shop1Members).Intersect(shop2Members).Results()
shop1Only, err := From(shop1Members).Except(shop2Members).Results()
all, err := From(shop1Members).Union(shop2Members).Results()
~~~

**Query:** Get Names of pet owners and return each name only once, in sorted order.

~~~go
names, err := From(pets)
    .Select(func(pet T)(T, error){
        return pet.(*Pet).owner.name, nil
    })
    .Distinct()
    .OrderStrings()
    .Results()
~~~     


## 4. Joins

**Query:** Find pets owned by each pet owner.

In this query, we will join `pets` and `owners` slices. We can make `owners` the outer collection and `pets` the inner collection and join on the `owner.name`. In the results, we will return a `Pair` of `<petName, ownerName>` and application logic will use it.

This is a typical **equi-join** operation.

~~~go
type pair struct {pet, owner string}


# &rarr; Next: [[Parallel LINQ]]