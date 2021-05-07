We currently type check using an approach similar to [A Second Look at Overloading](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.27.2072&rep=rep1&type=pdf) with coercions. This works very well also for exporting but there are
a few cases were we can do better:

Assume f was introduced as a function that maps sets to sets. Then saying `x \in f(y)` is totally natural, but our current approach can't handle it. Instead of making the type system more complex, I propose that we add something similar to type classes: We gather facts about our objects as we check the statements and then solve type-based questions using a type class algorithm. That would also be more similar to the behaviour of the old Naproche-SAD.

 - See [Tabled Typeclass Resolution](https://arxiv.org/abs/2001.04301)
 - How do we turn typeclass-based typings (`isSet`) back into types for exporting?

# Error slices 

A paper I found by chance, that seems very promising [Type error slicing in implicitly typed higher-order languages](https://www.sciencedirect.com/science/article/pii/S016764230400005X). This could be really nice in a natural language context.