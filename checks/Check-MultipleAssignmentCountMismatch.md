<!-- markdownlint-disable MD013 MD024 -->
# `multiple-assignment-count-mismatch` - Multiple assignment count mismatch

## Explanation
    
    
    _method a.b
        (x, y, z) << (1, 2)
    _endmethod
    

In the above example, three variables are assigned from an expression that returns only two values. The third variable `z` will silently receive `_unset`.


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
