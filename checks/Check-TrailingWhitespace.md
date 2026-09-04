<!-- markdownlint-disable MD013 MD024 -->
# `trailing-whitespace` - Trailing whitespace brings no information, they may generate noise when comparing different versions of the same file.

They should be systematically removed.

An automated code formatter allows to completely avoid this family of issues and should be used wherever possible.

## Non-compliant Code Example
    
    
    _if a   
    _then
      _return b
    _endif
    

## Compliant Code Example
    
    
    _if a
    _then
      _return b
    _endif
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
