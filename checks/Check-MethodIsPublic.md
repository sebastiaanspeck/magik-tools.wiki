<!-- markdownlint-disable MD013 MD024 -->
# `method-is-public` - Method Is Public

## Explanation
    
    
    _private _method example_exemplar.private_example_method()
        ## Private method which cannot be called from other methods or blocks.
    _endmethod
    $
    
    _block
        example_exemplar.private_example_method()
    _endblock
    $
    

The call to `example_exemplar.private_example_method()` will result in an error, because the method is private and cannot be called from outside its own definition.


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
