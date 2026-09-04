<!-- markdownlint-disable MD013 MD024 -->
# `type-doc` - Method/procedure/slotted exemplar is missing documentation.

For more information on how to write good TypeDoc, view the [Wiki](https://github.com/stevenlooman/magik-tools/wiki/Magik-typing).

## Non-compliant Code Example
    
    
    _method object.do_something(param1)
      ## This method does something.
      ## Then it returns _true.
      _return _true
    _endmethod
    

## Compliant Code Example
    
    
    _method object.do_something(param1)
      ## This method does something.
      ## @param {sw:char16_vector} param1 This parameter is used to do domething.
      ## @return {sw:false} True if successful, false if not.
      _return _true
    _endmethod
    

## Non-compliant Code Example
    
    
    def_slotted_exemplar(
      :test_exemplar,
      {
        {:slot1, _unset}
      })
    

## Compliant Code Example
    
    
    ## @slot {sw:rope} slot1 Slot 1.
    def_slotted_exemplar(
      :test_exemplar,
      {
        {:slot1, _unset}
      })
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
