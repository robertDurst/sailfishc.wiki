A document for keeping track of certain design decisions that might be lost or forgotten:
* UDT's do not need to be fully initialized, uninitialized properties are zeroed out
* Can have multiple returns
* If void is a input or output, can only have one
* No byte literals
* Expressions are left associated with no user controlled ordering
* No negations in groupings (even though this make sense)
* Cannot have a return statement in a block expected to return void aka no empty returns
* Can only assign to identifiers and attribute accessors
* Even if nested returns in if statement or nested bodies, still need one at the end