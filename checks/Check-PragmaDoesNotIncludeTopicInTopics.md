<!-- markdownlint-disable MD013 MD024 -->
# `pragma-does-not-include-topic-in-topics` - Pragma topic does not contain all the required configured topics.

Given the next configuration:

`pragma-does-not-include-topic-in-topics.topics=magik`

## Non-compliant Code Example
    
    
    _pragma(classify_level=basic, topic={something_else})
    def_slotted_exemplar(:example, {})
    $
    

## Compliant Code Example
    
    
    _pragma(classify_level=basic, topic={something_else, magik})
    def_slotted_exemplar(:example, {})
    $
    


## Options

| Option | Default value | Description |
| --- | --- | --- |
| pragma-does-not-include-topic-in-topics.topics | | List of topics, separated by ',' |



> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
