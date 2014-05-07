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
        age int
	owner *Person
}
~~~

and we will need some initial data:

~~~go
clara := Person{"Clara",   14}
tim := Person{"Tim B.",    21}
jeremy := Person{"Jeremy", 12}
julia := Person{"Julia",   18}
emma := Person{"Emma",     20}

buddy := Pet{"Buddy",   5, &tim}
lucky := Pet{"Lucky",   10, &julia}
tucker := Pet{"Tucker", 1, &jeremy}
oscar := Pet{"Oscar",   8, &jeremy}
ruby := Pet{"Ruby",     3, &clara}
roxie := Pet{"Roxie",   4, &clara}

people := []*Person{&clara, &tim, &jeremy, &julia, &emma}
pets := []*Pet{&buddy, &lucky, &tucker, &oscar, &ruby, &roxie}
~~~

## 1. From-Where-Select

**Query:** Find names of people than 18 years old.

Our query will look like `From(people).Where(over18).Select(getName).Results()` here is full implementation:

~~~go
over18 := func(in T) (bool,error){
     return in.(*Person).age >= 18, nil
}
getName := func(in T) (T, error){
     return in.(*Person).name, nil
}
names, err := From(people).Where(over18).Select(getName).Results()
// return: {&tim, &julia, &emma}
~~~

As you see, every LINQ function returns an additional `error` parameter in case a processing error occurs in the passed query function and this error will be carried on as the final error in `err` variable. Here, `names` field has type of `[]T`, you can assert type to string and use it.

## 2. Arithmetic Operations and Ordering

**Query:** Find average age of people

First, our query should extract ages of Persons and then average them.

~~~go
getAge := func(in T) (T, error) { return in.(*Person).age, nil }
avgAge, error := From(people).Select(getAge).Average() // return: 17.0
~~~

Sum of all ages can be obtained by `.Sum()` function as well.

The package internally handles type assertions needed for arithmetics on [numeric types](http://golang.org/ref/spec#Numeric_types)

***

**Query:** Find oldest person.

First we will sort people by age, then we will reverse it to get descending order and we will take the first element. Or better, we just take the last element when it is sorted.

~~~go
lessByAge := func(this, that T) bool {
    return this.(*Person).age < that.(*Person).age
} // this is our comparator function 'less'

oldest, err := From(people).OrderBy(lessByAge).Reverse().FirstOrNil() // return &tim

// or better:
// oldest, err := From(people).OrderBy(lessByAge).LastOrNil()
~~~

***

**Query:** Find age of youngest person

First we will extract ages into a new query and then find the minimum element.

~~~go
ages := func(in T) (T, error) {
    return this.(*Person).age, nil
}
youngest, err := From(people).Select(ages).MinInt() // return: 12

// or better:
// youngest, err := From(people).OrderBy(lessByAge).FirstOrNil()
~~~

## 3. Set Operations

Assume we have two pet shops in town

~~~go
shop1Members := []*Person{&jeremy, &julia, &emma}
shop2Members := []*Person{&clara, &tim, &julia, &emma}
~~~

**Query:** Find members of both shops. Then find only Shop-1 members. Then find all members.

~~~go
both, err := From(shop1Members).Intersect(shop2Members).Results()
shop1Only, err := From(shop1Members).Except(shop2Members).Results()
all, err := From(shop1Members).Union(shop2Members).Results()
~~~

**Query:** Get names of pet owners and return each name only once, in sorted order.

~~~go
names, err := From(pets)
    .Select(func(pet T)(T, error){
        return pet.(*Pet).owner.name, nil
    })
    .Distinct()
    .OrderStrings()
    .Results() // {"Clara", "Tim B.", "Jeremy", "Julia"} ("Emma" does not have a pet)
~~~     


## 4. Joins

**Query:** Find pets owned by each pet owner.

In this query, we will join `pets` and `people` slices. We can make `people` the outer collection and `pets` the inner collection. Query will **join on `owner.name`** and will return a `pair` of **&lt;petAge, ownerAge&gt;** and application logic will use it.

This is a typical **equi-join** operation. 

~~~go
type pair struct {petAge, ownerAge int}

outerKeySelector := func(in T) T { return T.(*Person).name } 
innerKeySelector := func(in T) T { return T.(*Pet).owner.name }
resultSelector   := func(this, that T) T { return pair{that.(*Pet).age, this.(*Person).age} }

pairs, error := From(people).Join(pets, outerKeySelector, innerKeySelector, resultSelector).Results()
// return: 
// {{3, 14},    <-- (ruby,clara)
// {4, 14},     <--(roxie,clara)
// {5, 21},     <-- (buddy,tim)
// {1, 12},     <-- (tucker,jeremy)
// {8, 12},     <-- (oscar,jeremy)
// {10, 18}}    <-- (lucky,julia)
// Note that emma does not have a pet
~~~

**Query:** Find *number of pets* owned by each person.

In this example we will do a **group-join**, again based on owner name, outer collection is `people` and inner collection is `pets`. Our return `pair` will be `&lt;<name, petsOwned>&gt;`

This example will show us who does not have a pet!

~~~go
type pair struct {
    name string
    pets int
}
outerKeySelector := func(in T) T { return T.(*Person).name } 
innerKeySelector := func(in T) T { return T.(*Pet).owner.name }
resultSelector   := func(outer T, inners []T) T {
    return pair{outer.(*Person).name, len(inners)}
}

pairs, error := From(people).GroupJoin(pets, outerKeySelector, innerKeySelector, resultSelector).Results()
// return: 
//     {
//     {"Clara", 2},
//     {"Tim B.", 1},
//     {"Jeremy", 2},
//     {"Julia", 1},
//     {"Emma", 0},
//     }
~~~

Note that in the **GroupJoin**, matching inners are passed as `[]T` (slice of `T`, where T is just an alias to `interface{}`). You can loop through the values and create a new slice in the type you'd like by doing type assertion.

# Next: [[Parallel LINQ (PLINQ)]]