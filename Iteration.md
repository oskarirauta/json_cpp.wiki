Iteration is done through a wrapper that encapsulates JSON element, this is because of multiple available types in different containers; for this reason, same iterator could not return JSON element, without a wrapper - actually I've heard that Boost libraries do have this possibility through something called any_iterator - but I am not using Boost.

There are 2 of these wrappers, one is for const and on is for non-const iteration.
Not much of container member functions are made available; just the basics, such as

 - begin()
 - end()
 - empty()
 - contains()

Both kind of wrappers have same functions, but using mutating functions on a const wrapper will result in thrown exception warning that function is not available for const.

## <sub><sup>Wrapper</sup></sub>
Wrappers have a set of functions that are available for normal JSON variable as well; not all, but for most people, enough. Wrapper is utilised for example, when dumping JSON data to string. So it's a very much working wrapper.