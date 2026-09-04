<!-- markdownlint-disable MD013 MD024 -->
# `no-statement-after-body-exit` - Statements after a body-exit statement (`_return`, `>>`, `_leave`, `_continue`) are never executed.

## Non-compliant Code Example
    
    
    _method a.b
      _return 10
      write(10)  # never executed
    _endmethod
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
