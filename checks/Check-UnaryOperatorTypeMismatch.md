<!-- markdownlint-disable MD013 MD024 -->
# `unary-operator-type-mismatch` - Unary operator type mismatch

## Explanation
    
    
    _method a.b
        _local x << :symbol
        _local y << +x
    _endmethod
    

In the above example, `+x` maps to the unary method `unary_plus`. When that method is not available for `sw:symbol`, the result type is undefined and can cause runtime failures.


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
