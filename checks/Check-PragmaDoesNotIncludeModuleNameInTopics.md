<!-- markdownlint-disable MD013 MD024 -->
# `pragma-does-not-include-module-name-in-topics` - Pragma does not contain the module name in the topics.

Given the next `module.def`:
    
    
    example_module	1
    
    description
    	Example module
    end
    

## Non-compliant Code Example
    
    
    _pragma(classify_level=basic, topic={something_else})
    def_slotted_exemplar(:example, {})
    $
    

## Compliant Code Example
    
    
    _pragma(classify_level=basic, topic={something_else, example_module})
    def_slotted_exemplar(:example, {})
    $
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
