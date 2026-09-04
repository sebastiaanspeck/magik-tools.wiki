<!-- markdownlint-disable MD013 MD024 -->
# `missing-pragma` - Definition is missing a pragma declaration.

## Non-compliant Code Example
    
    
    _method object.do_something(param1)
    _endmethod
    

## Compliant Code Example
    
    
    _pragma(classify_level=basic, topic={example}, usage=redefinable)
    _method object.do_something(param1)
    _endmethod
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
