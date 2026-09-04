<!-- markdownlint-disable MD013 MD024 -->
# `load-list-entry-exists` - load_list.txt or patch_list.txt contains an entry that does not exist on the filesystem.

## Description

All entries in a load list should reference existing files or directories.

  * File entries should point to existing .magik files
  * Directory entries (ending with /) should point to existing directories that contain a load_list.txt file.



## Non-compliant Code Example
    
    
    # Load list with non-existent entries
    file1.magik
    missing_file.magik
    nonexistent_subdir/
    subdir_without_loadlist/
    

## Compliant Code Example
    
    
    # Load list with valid entries
    file1.magik
    file2.magik
    subdir/
    


> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
