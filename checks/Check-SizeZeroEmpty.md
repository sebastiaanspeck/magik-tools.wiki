<!-- markdownlint-disable MD013 MD024 -->
# `size-zero-empty` - Use the method `empty?`, instead of checking for size equals to 0. The method `empty?` is faster.

## Non-compliant Code Example
    
    
    a.size = 0
    

## Compliant Code Example
    
    
    a.empty?
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
