<!-- markdownlint-disable MD013 MD024 -->
# `slot-exists` - Slot Exists

## Explanation
    
    
    ## Example exemplar.
    def_slotted_exemplar(
            :example_exemplar,
            {
                {:slot_a, _unset}
            })
    
    _method example_exemplar.example_method()
        ## This assignment will raise an issue, because slot_1 does not exist.
        .slot_1 << 12345
    _endmethod
    $
    

In the method `example_exemplar.example_method()`, `slot_1` does not exist. Trying to use this slot will result in an error.


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
