<!-- markdownlint-disable MD013 MD024 -->
# `load-list-syntax-error` - load_list.txt or patch_list.txt contains a syntax error.

## Description

Load list files should contain one file path per line, with optional comments starting with #.

## Non-compliant Code Example
    
    
    # Load list example
    file1.magik
    file2.magik
    invalid syntax here that doesn't parse
    

## Compliant Code Example
    
    
    # Load list example
    file1.magik
    file2.magik
    # This is a valid comment
    subdir/file3.magik
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
