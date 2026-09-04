<!-- markdownlint-disable MD013 MD024 -->
# `hides-variable` - Variable definition hides another variable with the same name.

## Non-compliant Code Example
    
    
    _local x << 10
    _for i _over 1.upto(10)
    _loop
      _local x << 20
      show(x)
    _endloop
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
