<!-- markdownlint-disable MD013 MD024 -->
# `pragma-does-not-include-product-name-in-topics` - Pragma does not contain the product name in the topics.

Given the next `product.def`:
    
    
    example_product layered_product
    
    description
    	Example product
    end
    

## Non-compliant Code Example
    
    
    _pragma(classify_level=basic, topic={something_else})
    def_slotted_exemplar(:example, {})
    $
    

## Compliant Code Example
    
    
    _pragma(classify_level=basic, topic={something_else, example_product})
    def_slotted_exemplar(:example, {})
    $
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
