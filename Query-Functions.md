go-linq provides following query and manipulation operations on slices. Here is a summary table:

|       Function       | Available Sequential | Available Parallel |
|----------------------|----------------------|--------------------|
| Where       |           ✓          |          ✓        | 
| Select     |           ✓          |          ✓        | 
| Count      |           ✓          |          ✓        | 
| CountBy      |           ✓          |          ✓        | 
| Reverse      |           ✓          |                  | 
| Sum      |           ✓          |                  | 
| Average      |           ✓          |                  | 
| Take      |           ✓          |                  | 
| TakeWhile      |           ✓          |                  | 
| Skip      |           ✓          |                  | 
| SkipWhile      |           ✓          |                  | 
| Join      |           ✓          |                  | 
| GroupJoin      |           ✓          |                  | 
| OrderBy      |           ✓          |                  | 
| OrderInts, OrderFloat64s, OrderStrings      |           ✓          |                  | 
| Union      |           ✓          |                  | 
| Distinct      |           ✓          |                  | 
| DistinctBy      |           ✓          |                  | 
| Intersect      |           ✓          |                  |
| Except      |           ✓          |                  | 
| All           |           ✓          |          ✓        | 
| Any          |           ✓          |          ✓        | 
| AnyWith          |           ✓          |          ✓        | 
| Single     |           ✓          |          ✓        | 
| SingleOrNil     |           ✓          |                  | 
| First     |           ✓          |                  | 
| FirstOrNil     |           ✓          |                  | 
| Last     |           ✓          |                  | 
| LastOrNil     |           ✓          |                  | 
| ElementAt     |           ✓          |                  | 
| ElementAtOrNil     |           ✓          |                  | 
| MinInt, MinUint, MinFloat64      |           ✓          |                  | 
| MaxInt, MaxUint, MaxFloat64      |           ✓          |                  | 

# Next: [[Remarks & Notes]]