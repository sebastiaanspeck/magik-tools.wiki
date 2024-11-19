Distance between a variable declaration and its first usage.

## Noncompliant Code Example, max distance is 5
    
    
    _local a << 10
    do_something_unrelated()  # distance to a is 1
    do_something_unrelated()  # distance to a is 2
    do_something_unrelated()  # distance to a is 3
    do_something_unrelated()  # distance to a is 4
    do_something_unrelated()  # distance to a is 5
    show(a)                   # distance to a is 6
    

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
