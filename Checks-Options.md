# Options per check

| Check name | Option name | Default value | Description |
|------------|-------------|---------------|-------------|
| [CommentedCode](Check-CommentedCode) | commented-code.min-lines | 3 | Minimum number of commented lines |
| [ExemplarSlotCount](Check-ExemplarSlotCount) | exemplar-slot-count.max-slot-count | 10 | Maximum number of slots for an exemplar |
| [FileMethodCount](Check-FileMethodCount) | file-method-count.max-method-count | 10 | Maximum number of methods in file |
| [ForbiddenCall](Check-ForbiddenCall) | forbidden-call.forbidden-calls | show(),<br>sw:show(),<br>print(),<br>sw:print(),<br>debug_print(),<br>sw:debug_print(),<br>.sys!perform(),<br>.sys!perform_iter(),<br>.sys!slot(),<br>.sys!slot()<<,<br>.sys!slot()^<< | List of forbidden calls, separated by ',' |
| [ForbiddenGlobalUsage](Check-ForbiddenGlobalUsage) | forbidden-global-usage.forbidden-globals | !current_grs!,<br>sw:!current_grs! | List of forbidden globals, separated by ',' |
| [ForbiddenInheritance](Check-ForbiddenInheritance) | forbidden-inheritance.forbidden-parents |  | Forbidden parents to inherit from, separated by ',' |
| [Formatting](Check-Formatting) | formatting.indent-character | tab | The character used for indentation (tab/space) |
| [Formatting](Check-Formatting) | formatting.tab-width | 8 | The width of a tab character |
| [LineLength](Check-LineLength) | line-length.max-line-length | 120 | Maximum number of characters on a single line |
| [LineLength](Check-LineLength) | line-length.tab-width | 8 | The width of a tab character |
| [MethodComplexity](Check-MethodComplexity) | method-complexity.max-complexity | 10 | Maximum complexity of method by the McCabe definition |
| [MethodLineCount](Check-MethodLineCount) | method-line-count.max-length | 35 | Maximum length of method in lines without white lines and comment lines |
| [NestingDepth](Check-NestingDepth) | nesting-depth.max-nesting-depth | 3 | Maximum nesting depth |
| [NestingDepth](Check-NestingDepth) | nesting-depth.count-early-return-as-nesting-depth | true | Count early return as nesting depth |
| [ParameterCount](Check-ParameterCount) | parameter-count.max-parameter-count | 6 | Maximum number of parameters for a method or procedure |
| [ScopeCount](Check-ScopeCount) | scope-count.max-scope-count | 25 | Maximum number of entries in scope |
| [SwMethodDoc](Check-SwMethodDoc) | sw-method-doc.allow-blank-method-doc | false | Allow blank method doc |
| [TodoComment](Check-TodoComment) | todo-comment.forbidden-comment-words | TODO,<br>FIXME,<br>HACK,<br>NOTE,<br>TEMP,<br>XXX | List of forbidden words, separated by ',', case sensitive |
| [UnusedVariable](Check-UnusedVariable) | unused-variable.check-parameters | false | Check for unused parameters |
| [VariableCount](Check-VariableCount) | variable-count.max-variable-count | 8 | Maximum number of variables in method |
| [VariableDeclarationUsageDistance](Check-VariableDeclarationUsageDistance) | variable-declaration-usage-distance.max-distance | 5 | Maximum distance between declaration and usage |
| [VariableDeclarationUsageDistance](Check-VariableDeclarationUsageDistance) | variable-declaration-usage-distance.ignore-constants | true | Ignore declared constants |
| [VariableNaming](Check-VariableNaming) | variable-naming.min-length | 3 | Minimum number of characters for a variable name |
| [VariableNaming](Check-VariableNaming) | variable-naming.max-length | 32 | Maximum number of characters for a variable name |
| [VariableNaming](Check-VariableNaming) | variable-naming.whitelist | x,<br>y,<br>z | Whitelist of variable names to allow/ignore, separated by ',' |
| [WarnedCall](Check-WarnedCall) | warned-call.warned-calls | write(),<br>sw:write(),<br>remex(),<br>sw:remex(),<br>remove_exemplar(),<br>sw:remove_exemplar() | List of Warned calls, separated by ',' |

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
