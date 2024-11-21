File must start with a `_package`-statement. This ensures the code is loaded into the correct package.

## Non-compliant Code Example
    
    
    
    
    
    _block
      write(a)
    _endblock
    

## Compliant Code Example
    
    
    
    
    
    _package user
    
    _block
      write(a)
    _endblock
    

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
