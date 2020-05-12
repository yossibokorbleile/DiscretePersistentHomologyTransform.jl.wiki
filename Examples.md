### Discrete Persistent Homology Transform
We will go through an example using a random [shape](https://github.com/yossibokor/DiscretePersistentHomologyTransform.jl/blob/master/Example/Example1.png) and 20 directions. You can download the CSV file from [here](https://github.com/yossibokor/DiscretePersistentHomologyTransform.jl/blob/master/Example/Example1.csv)

To begin, load the CSV file into an array in Julia 

```julia
Boundary = CSV.read("<path/to/file>")
Persistence_Diagrams = PHT(Boundary, 20)
```

You can then access the persistence diagram corresponding to the $i^{th}$ direction as

```julia
Persistence_Diagrams[i]
```