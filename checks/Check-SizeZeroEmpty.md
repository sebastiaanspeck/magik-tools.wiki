Use the method empty, instead of checking for size equals to 0. The method empty is faster.

## Noncompliant Code Example
    
    
    a.size = 0
    

## Compliant Solution
    
    
    a.empty?
    

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
