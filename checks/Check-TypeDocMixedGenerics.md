<!-- markdownlint-disable MD013 MD024 -->
# `type-doc-mixed-generics` - Type annotation contains mixed generic definitions and references in a single generic parameter list.

A generic parameter list should contain either all definitions (e.g., `<K=sw:symbol, V=sw:object>`) or all references (e.g., `<E>`), but not a mix of both.

## Non-compliant Code Example
    
    
    _method object.do_something()
      ## @return {sw:property_list<K=sw:symbol,object>} Result.
      _return sw:property_list.new()
    _endmethod
    

## Compliant Code Example
    
    
    _method object.do_something()
      ## @return {sw:property_list<K=sw:symbol, V=sw:object>} Result.
      _return sw:property_list.new()
    _endmethod
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
