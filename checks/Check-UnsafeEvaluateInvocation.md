Do not use the method `unsafe_evaluate()`.

The method `unsafe_evaluate()` is unsafe to use. The evaluated string might have unintented side effects.

## Noncompliant Code Examples
    
    
    # Smallworld 5.2.10 and up.
    "write('hello')".unsafe_evaluate()
    
    
    
    # Pre Smallworld 5.2.10.
    "write('hello')".evaluate()
    

The above example simpy writes "hello" to the terminal. However, one can have more malicious intent and make unexpected changes to the database or environment Smallworld runs in, for example.

If you need to serialize/deserialize data, you should use the XML (See `sw:serial_xml_thing`/`sw:serial_structure_mixin`) or use the pickle mechanism (See `sw:object.pickle()` and `ro_charindex_mixin.unpickle()`).

In case there is no other option than to evaluate input, the method `sandboxed_evaluate()` should be used instead.

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
