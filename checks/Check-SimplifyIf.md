<!-- markdownlint-disable MD013 MD024 -->
# `simplify-if` - This if-statement can be simplified.

## Non-compliant Code Example
    
    
    _if a
    _then
      ...
    _else
      _if b
      _then
        ...
      _endif
    _endif
    

## Compliant Code Example
    
    
    _if a
    _then
      ...
    _elif b
    _then
      ...
    _endif
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
