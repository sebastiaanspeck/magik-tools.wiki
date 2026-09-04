<!-- markdownlint-disable MD013 MD024 -->
# `super-method-exists` - Super method exists

## Explanation
    
    
    _method child.do_something()
        _super.nonexistent()
    _endmethod
    

In the above example, `_super.nonexistent()` calls a method that does not exist on the parent type. This will result in a runtime error.


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
