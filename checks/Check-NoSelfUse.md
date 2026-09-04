<!-- markdownlint-disable MD013 MD024 -->
# `no-self-use` - No self usage.

When `_self` is not used, should this actually be a method? This _might_ incidate a design issue, although this not always have to be the case.

## Non-compliant Code Example
    
    
    _method exemplar.write_info()
      write("This is info about me")
    _endmethod
    

## Compliant Code Example
    
    
    _method exemplar.write_info()
      write("This is: ", _self)
    _endmethod
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
