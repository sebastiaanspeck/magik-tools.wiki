# Options per check

<table style="width:100%; border-collapse: collapse;">
<tr style="background-color: #f6f8fa;">
  <th style="text-align:left; padding:8px;">Check name</th>
  <th style="text-align:left; padding:8px;">Option name</th>
  <th style="text-align:left; padding:8px;">Default value</th>
  <th style="text-align:left; padding:8px;">Description</th>
</tr>
<tr><td style="padding:8px;">[CommentedCode](Check-CommentedCode)</td><td style="padding:8px;">commented-code.min-lines</td><td style="padding:8px;">3</td><td style="padding:8px;">Minimum number of commented lines</td></tr>
<tr><td style="padding:8px;">[ExemplarSlotCount](Check-ExemplarSlotCount)</td><td style="padding:8px;">exemplar-slot-count.max-slot-count</td><td style="padding:8px;">10</td><td style="padding:8px;">Maximum number of slots for an exemplar</td></tr>
<tr><td style="padding:8px;">[FileMethodCount](Check-FileMethodCount)</td><td style="padding:8px;">file-method-count.max-method-count</td><td style="padding:8px;">10</td><td style="padding:8px;">Maximum number of methods in file</td></tr>
<tr><td style="padding:8px;">[ForbiddenCall](Check-ForbiddenCall)</td><td style="padding:8px;">forbidden-call.forbidden-calls</td><td style="padding:8px;">show(),sw:show(),print(),sw:print(),debug_print(),sw:debug_print(),.sys!perform(),.sys!perform_iter(),.sys!slot(),.sys!slot()<<,.sys!slot()^<<</td><td style="padding:8px;">List of forbidden calls, separated by ','</td></tr>
<tr><td style="padding:8px;">[ForbiddenGlobalUsage](Check-ForbiddenGlobalUsage)</td><td style="padding:8px;">forbidden-global-usage.forbidden-globals</td><td style="padding:8px;">!current_grs!,sw:!current_grs!</td><td style="padding:8px;">List of forbidden globals, separated by ','</td></tr>
<tr><td style="padding:8px;">[ForbiddenInheritance](Check-ForbiddenInheritance)</td><td style="padding:8px;">forbidden-inheritance.forbidden-parents</td><td style="padding:8px;"></td><td style="padding:8px;">Forbidden parents to inherit from, separated by ','</td></tr>
<tr><td style="padding:8px;">[Formatting](Check-Formatting)</td><td style="padding:8px;">formatting.indent-character</td><td style="padding:8px;">tab</td><td style="padding:8px;">The character used for indentation (tab/space)</td></tr>
<tr><td style="padding:8px;">[Formatting](Check-Formatting)</td><td style="padding:8px;">formatting.tab-width</td><td style="padding:8px;">8</td><td style="padding:8px;">The width of a tab character</td></tr>
<tr><td style="padding:8px;">[LineLength](Check-LineLength)</td><td style="padding:8px;">line-length.max-line-length</td><td style="padding:8px;">120</td><td style="padding:8px;">Maximum number of characters on a single line</td></tr>
<tr><td style="padding:8px;">[LineLength](Check-LineLength)</td><td style="padding:8px;">line-length.tab-width</td><td style="padding:8px;">8</td><td style="padding:8px;">The width of a tab character</td></tr>
<tr><td style="padding:8px;">[MethodComplexity](Check-MethodComplexity)</td><td style="padding:8px;">method-complexity.max-complexity</td><td style="padding:8px;">10</td><td style="padding:8px;">Maximum complexity of method by the McCabe definition</td></tr>
<tr><td style="padding:8px;">[MethodLineCount](Check-MethodLineCount)</td><td style="padding:8px;">method-line-count.max-length</td><td style="padding:8px;">35</td><td style="padding:8px;">Maximum length of method in lines without white lines and comment lines</td></tr>
<tr><td style="padding:8px;">[NestingDepth](Check-NestingDepth)</td><td style="padding:8px;">nesting-depth.max-nesting-depth</td><td style="padding:8px;">3</td><td style="padding:8px;">Maximum nesting depth</td></tr>
<tr><td style="padding:8px;">[NestingDepth](Check-NestingDepth)</td><td style="padding:8px;">nesting-depth.count-early-return-as-nesting-depth</td><td style="padding:8px;">true</td><td style="padding:8px;">Count early return as nesting depth</td></tr>
<tr><td style="padding:8px;">[ParameterCount](Check-ParameterCount)</td><td style="padding:8px;">parameter-count.max-parameter-count</td><td style="padding:8px;">6</td><td style="padding:8px;">Maximum number of parameters for a method or procedure</td></tr>
<tr><td style="padding:8px;">[ScopeCount](Check-ScopeCount)</td><td style="padding:8px;">scope-count.max-scope-count</td><td style="padding:8px;">25</td><td style="padding:8px;">Maximum number of entries in scope</td></tr>
<tr><td style="padding:8px;">[SwMethodDoc](Check-SwMethodDoc)</td><td style="padding:8px;">sw-method-doc.allow-blank-method-doc</td><td style="padding:8px;">false</td><td style="padding:8px;">Allow blank method doc</td></tr>
<tr><td style="padding:8px;">[TodoComment](Check-TodoComment)</td><td style="padding:8px;">todo-comment.forbidden-comment-words</td><td style="padding:8px;">TODO,FIXME,HACK,NOTE,TEMP,XXX</td><td style="padding:8px;">List of forbidden words, separated by ',', case sensitive</td></tr>
<tr><td style="padding:8px;">[UnusedVariable](Check-UnusedVariable)</td><td style="padding:8px;">unused-variable.check-parameters</td><td style="padding:8px;">false</td><td style="padding:8px;">Check for unused parameters</td></tr>
<tr><td style="padding:8px;">[VariableCount](Check-VariableCount)</td><td style="padding:8px;">variable-count.max-variable-count</td><td style="padding:8px;">8</td><td style="padding:8px;">Maximum number of variables in method</td></tr>
<tr><td style="padding:8px;">[VariableDeclarationUsageDistance](Check-VariableDeclarationUsageDistance)</td><td style="padding:8px;">variable-declaration-usage-distance.max-distance</td><td style="padding:8px;">5</td><td style="padding:8px;">Maximum distance between declaration and usage</td></tr>
<tr><td style="padding:8px;">[VariableDeclarationUsageDistance](Check-VariableDeclarationUsageDistance)</td><td style="padding:8px;">variable-declaration-usage-distance.ignore-constants</td><td style="padding:8px;">true</td><td style="padding:8px;">Ignore declared constants</td></tr>
<tr><td style="padding:8px;">[VariableNaming](Check-VariableNaming)</td><td style="padding:8px;">variable-naming.min-length</td><td style="padding:8px;">3</td><td style="padding:8px;">Minimum number of characters for a variable name</td></tr>
<tr><td style="padding:8px;">[VariableNaming](Check-VariableNaming)</td><td style="padding:8px;">variable-naming.max-length</td><td style="padding:8px;">32</td><td style="padding:8px;">Maximum number of characters for a variable name</td></tr>
<tr><td style="padding:8px;">[VariableNaming](Check-VariableNaming)</td><td style="padding:8px;">variable-naming.whitelist</td><td style="padding:8px;">x,y,z</td><td style="padding:8px;">Whitelist of variable names to allow/ignore, separated by ','</td></tr>
<tr><td style="padding:8px;">[WarnedCall](Check-WarnedCall)</td><td style="padding:8px;">warned-call.warned-calls</td><td style="padding:8px;">write(),sw:write(),remex(),sw:remex(),remove_exemplar(),sw:remove_exemplar()</td><td style="padding:8px;">List of Warned calls, separated by ','</td></tr>

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.