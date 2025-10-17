Exemplars and methods are often given some form of in-line documentation (right?!), like a method header where you describe what it does, what it returns and describes the parameters. Although a person can understand this kind of documentation, it is often incomplete, ambigiuous, missing completely, outdated, or simply wrong. Also, a program cannot understand/interpret this.

When a project becomes larger, this kind of documentation is mandatory, or else the project will become unmaintainable. It is impossible for a person to hold every exemplar/slot/method/… in their head. When the documentation is too shallow, or

# Magik Typing

To be able to be more effective and efficient when writing software, one would like to be aided as much as possible. In other (dynamically typed) languages such as Python, it is becoming default code being annotated with type hints. These type hints, in turn, can be interpreted and validated by a program during static analysis. For example, in Python, you can specify what type of values a method-parameter should be. In turn, this allows a tool like MyPy to validate that the supplied argument type actually matches the method parameter type. If the argument/parameter pair does not match, an error can be given during development or continuous integration.

Although you might think that you can remember every detail (i.e., what type a parameter should be, or what kind of value a method returns), as soon as a project becomes too large this will become impossible. Also, when a new person joins a project, s/he will be severly slowed down when one has to read every method to ensure the returned value-type is the one they expect.

To aid with Magik development, magik-tools allows one to annotate the code with type hints and use checks/a linter to validate the code.

## Specifying types

### Slotted exemplars

A slotted exemplar can contain slots. Each of these slots can be annotated with a type hint, like the following:

```magik
_pragma(classify_level=basic,topic=demo)
##
## An example exemplar, showing slot annotations.
##
## @slot {sw:char16_vector} string_slot An example slot holding a string.
## @slot {sw:integer|sw:float} number_slot An example slot holding a number (integer or float).
##
def_slotted_exemplar(
  :test_ex,
  {
    {:string_slot, ""},
    {:number_slot, 0}
  })
$
```

As one can see, the slot `string_slot` is of type `sw:char16_vector`. The slot `number_slot` can be either of type `sw:integer` or `sw:float`. Both a value of `1` (a `sw:integer`) or a value of `1.9` (a `sw:float`) is valid.

Note that a slot can always contain a different value when executing the code! A type annotation like this cannot prevent this can you can Always do something like this:

```magik
_pragma(classify_level=basic,topic=demo)
_method test_ex.test_method
  ## Test method.
  .string_slot << 10
_endmethod
```

However, when validating the code, an error will be raised that type `sw:integer` is assigned to a slot which should hold a `sw:char16_vector`.

### Methods

A method can be annotated as follows:

```magik
_pragma(classify_level=basic,topic=demo)
_method test_ex.test_method(param1, _optional param2, _gather rest_params)
  ## Test method.
  ## @param {sw:integer|sw:float} param1 The first parameter, expected to be a number.
  ## @param {sw:char16_vector} param2 An optional parameter, expected to be a string. This can be unset as well!
  ## @param {sw:simple_vector<sw:symbol>} rest_params All other parameters, which are gathered as a `sw:simple_vector`.
  ## @return {sw:integer} Number of rest_params.
  ## @return {sw:integer} The length of the param2.
  _self.call_me(param1)
  _return rest_params.size, param2.default("").size
_endmethod
```

The first parameter, `param1`, is of type `sw:integer` or `sw:float`.

The second parameter, `param2`, is either of type `sw:char16_vector` (as defined by the method docs), or of type `sw:unset`. The `sw:unset` is implicit here, as the parameter is optional. Note that you do not need to specify the `sw:unset` explicitly here.

Finally, the last parameter, `rest_params`, are expected to be of type `sw:symbol`. These are gathered into a `sw:simple_vector`. The type of `rest_params` will become `sw:simple_vector<E=sw:symbol>`. More on generics later on.

The methods returns two values, both of `sw:integer` in this case.

### \_param()

Given the dynamic nature of Magik, one can write a method which simply returns the given parameter. For example, the method `sw:unset.default(default)` returns the value of the `default` parameter. An example implementation would be:

```magik
_method unset.default(default)
  ## Return the given default value.
  ## @param {sw:object} default Default value.
  ## @return {_param(default)}
  _return default
_endmethod
```

This specifies that the parameter `default` is of type `sw:object`. Every object in Magik inherits `sw:object`, thus every value is valid.

The returned type is copied from the referenced parameter (`default`). A construct like this allows magik-tools to properly reason as one expects in Magik.

## \_self

The use of `_self` should be preferred over the use of the type (exemplar) itself.

Using the following snippet as an example:

```magik
_method test_ex.new()
  ## @return {_self}
  >> _clone.init()
_endmethod
$

_private _method test_ex.init()
  ## @return {_self}
  >> _self
_endmethod
$
```

It usually is better to use the `_self` type when possible. In case `child_ex` is another exemplar which inherits from `test_ex`, but provides no `new()`/`init()` method itself, typing will still be correct. The `_self` type is substituted with the type the method is invoked on.

I.e., using the following snippet, continuing from the previous snippet:

```magik
def_slotted_exemplar(:child_ex, {}, :test_ex)
$

_block
  _local var << child_ex.new()
  show(var)
_endblock
$
```

In this case the reasoner sees `child_ex` as the type a method is invoked on, and the method invocation `new()`, which returns `_self`. Because it is called on `child_ex`, `_self` is substituted with `child_ex`, and assigns that type to variable `var`.

If one would have specified that the method `new()` returns type `test_ex`, then the reasoner would reason the variable `var` is of type `test_ex`, as that is what the method `new()` is specified to return. In this case the actual type of variable `var` should of course be `child_ex`.

Given the elaborate use of inheritance in Smallworld, specifying a returned type of `_self` is often needed. Take for example `set.new()`, the `new()` method is defined on the exemplar `sw:hash_helper`. This same method is used for `equality_set`, and `hash_table` (and surely other exemplars which inherit `sw:hash_helper` as well.) If one would return the type `sw:hash_helper`, the reasoner would miss the methods defined on `set` (or `equality_set`, or `hash_table`) in any subsequent use of the variable.

### Procedures

Procedures are comparable to methods. An example procedure:

```magik
_global test_proc << _proc(param1, _optional param2, _gather rest_params)
  ## Test procedure.
  ## @param {sw:integer|sw:float} param1 The first parameter, expected to be a number.
  ## @param {sw:char16_vector} param2 An optional parameter, expected to be a string. This can be unset as well!
  ## @param {sw:symbol} rest_params All other parameters, which are gathered as a `sw:simple_vector`.
  ## @return {sw:integer} Number of rest_params.
  ## @return {sw:integer} The length of the param2.
  _self.call_me(param1)
  _return rest_params.size, param2.default("").size
_endproc
```

### Globals

Globals can be defined using inline comments as well. Example:

```magik
## @return {sw:float}
_global user:!test_gobal! << 10.0
```

Note that in case of simple values, the language server is able to determine the type of the global itself and no inline documentation is needed.

### Type database

Usually one does not have access to the Smallworld sources and/or are not able to change existing files. Thus, the inline documentation cannot be edited and the language server will now know about the parameters types and returned types. In this case, you can create a type database. This is a `.jsonl` file containing a json document on each line. The database can contain information about:

*   products
*   modules
*   packages
*   types (exemplars)
*   globals
*   methods
*   procedures
*   conditions
*   binary operators

A few example entries:

```json
// products
{"name":"sw_core","version":"5.3.4.0","version_comment":null,"parent":null,"usages":[],"instruction":"product"}
// modules
{"name":"base_image","product":"sw_core","base_version":1,"current_version":1,"usages":[{"name":"base"}],"instruction":"module"}
// packages
{"name":"sw","uses":[],"instruction":"package"}
// types
{"type_name":"sw:mixin","sort":"intrinsic","doc":"","parents":["sw:slotted_format_mixin"],"slots":[],"topics":[],"module_name":null,"instruction":"type"}
// globals
{"type_name":"sw:!auto_orient!","aliased_type_name":"sw:false","instruction":"global"}
// methods
{"type_name":"sw:ds_environment","method_name":"init()","modifiers":[],"parameters":[{"name":"params","modifier":"gather","type_name":"_undefined"}],"assignment_parameter":null,"return_types":"__UNDEFINED_RESULT__","loop_types":[],"source_file":"$SMALLWORLD_GIS/sw_core/modules/sw_kernel/ds_src/ds/ds_environment.magik","doc":"...","hash":2507447766,"module_name":"ds_src","topics":["basic","external","database"],"instruction":"method"}
// procedures
{"type_name":"sw:!abort!","procedure_name":"!abort!","modifiers":[],"parameters":[],"return_types":"__UNDEFINED_RESULT__","loop_types":[],"source_file":null,"doc":"","module_name":null,"instruction":"procedure"}
// conditions
{"name":"abort_called","data_names":[],"parent":"information","doc":null,"instruction":"condition"}
```

Your own application will most likely start from either a `base` or a `swaf` image/session. Using the `sw_type_dumper`, you can export all information from such image/session.

Unfortunately, the images/session do not contain/hardly contain any typing information. As such, you might have to edit this file by hand. Experience shows that you'll most likely just "a few" methods the most. Also, when upgrading, the `sw_type_dumper` contains a script to merge two type databases. Using this script, you don't have to start over each time you dump a new type database, but rather, types from the existing type database for unmodified methods are copied over.

### Generics

Smallworld provides several collections, such as `sw:rope`. These are generic collections which can contain any type or even multiple types. To support constructs like these, generics can be used.

An example using a `sw:rope` which contains `sw:symbol`s.

```magik
_block
  # Specify that generic `E` is type `sw:symbol`.
  # Often `E` is used for element; `K` for `key`, for exampl in case of a `sw:property_list`.
  _local symbols << sw:rope.new()  # type: sw:rope<E=sw:symbol>
  symbols.add_last(:a)
  symbols.add_last(:b)
  symbols.add_last(:c)

  _for symbol _over symbols.fast_elements()
  _loop
    # The type reasoner knows, in case `sw:rope_mixin.fast_elements()` has return type `<E>`,
    # the variable `symbol` has type `sw:symbol`.
    show(symbol)
  _endloop
_endblock
```

## Reasoning

Now that we can specify the types of slots and methods, we can use software to reason about the our software.

In the following example, the reasoner infers the following types, and marks the final line in the block as having a problem:

```magik
_block
  _local number_proc << _proc(a_number)
    ## @param {sw:float|sw:integer} a_number A number.
    _local a_number_integer << a_number.integral_and_fraction()
    write("Integer: ", a_number_integer)
  _endproc

  _local a << 10.5  # This is of type `sw:float`.
  number_proc(a)  # This is valid, as it is a `sw:float`.
  _local b << :ten  # This is of type `sw:symbol`.
  number_proc(b)  # This is invalid, as the procedure expects a `sw:integer` or `sw:float`, not a `sw:symbol`.
_endblock
```

As shown, variables are assigned types, which are then reasoned with.

Next to assignments, the reasoner also is able to reason about method invocations and the returned values. The returned types of the methods are either recorded through the inline method documentation, such as the next listing, or via a type database.

```magik
_pragma(classify_level=basic,topic=demo)
_method test_ex.test_method(param1)
  ## Test method.
  ## @param {sw:integer|sw:float} param1 The first parameter, expected to be a number.
  ## @return {sw:integer} Returned value.
  _return 10
_endmethod
```

Given that a shared constant is actually a method, one can annotate the type hints through the inline documentation, such as:

```magik
_pragma(classify_level=basic, topic=type_dumper, usage=external)
## @return {sw:char16_vector}
test_ex.define_shared_constant(
  :test_constant,
  :a_constant,
  :public)
$
```

Unary operators in Magik are actually converted to method calls. For example, when you negate a number, for example `_local num << 10; _local num_neg << -num`, actually the method `negated` is called. As such, when the reasoner knows this method, it can infer the return type.

Binary operators have to be explictly registered. These can either be read from the inline documentation, such as the next listing, or via the type database.

```magik
define_binary_operator_case(
  :|=|, test_ex, test_ex,
  _proc(text_ex_a, text_ex_b)
    ## Binary operator proc.
    ## @param {user:test_ex} text_ex_a
    ## @param {user:test_ex} text_ex_b
    ## @return {sw:false}
    _return text_ex_a.equals?(text_ex_b)
  _endproc)
```

The reasoner has the intelligence to infer the types in case of an if with `is_kind_of?()`, and optionally a `_return` in that if-block:

```magik
_pragma(classify_level=basic,topic=demo)
_method test_ex.test_method(_optional num)
  ## Test method.
  ## @param {sw:integer} num The first parameter, expected to be a number.
  ## @return {sw:integer} Returned value.

  # The parameter `num` can be either a `sw:integer` or `sw:unset`.

  _if num.is_kind_of?(sw:integer)
  _then
    # The reasoner sees the `is_kind_of?()` call and infers that,
    # in this if-block, the type must be of type `sw:integer`.
    _return num / 10
  _endif

  # Given that the previous if tested with a `is_kind_of()` and the if-block did a `_return`,
  # the reasoner knows that the type of parameter `num` must be `sw:unset` from here on.

  _return 1
_endmethod
```

In this case the type of `num` inside the if-block is `sw:integer`. After this block, the reasoner knows that the type of `num` must be `sw:unset`.

### Overriding types

Sometimes a method is unknown to the reasoner, or perhaps the reasoner might not be able to "understand" something. In this case you can override the (returned) type using an inline comment. For example:

```magik
_block
  _local x << some_object.unknown_method()  # type: sw:integer
  write(x)
_endblock
```

The reasoner now uses the type from the inline comment, `sw:integer`, for the variable `x`.

Loops can use the `# iter-type: ...` inline comment. For example:

```magik
_for element _over {1,2,3}.fast_elements()  # iter-type: sw:integer
_loop
  # The type reasoner uses type `sw:integer` for the `element` variable.
  show(element)
_endloop
```
