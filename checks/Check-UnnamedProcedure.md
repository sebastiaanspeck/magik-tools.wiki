<!-- markdownlint-disable MD013 MD024 -->
# `unnamed-procedure` - Procedures should have a name.

A name makes a procedure better identifiable in tracebacks and other output. Add a name using the `@name` syntax: `_proc @name() _endproc`.

## Non-compliant Code Example
    
    
    _proc(string)
      >> string.uppercase
    _endproc
    

## Compliant Code Example
    
    
    _proc @uppercase(name)
      >> name.uppercase
    _endproc
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
