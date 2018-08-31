# What's the problem? 

In order to know if a vulnerability tool has correctly identified a problem, we need to know where the expected problems are located. 

This poses a challenge since there can be a lot of variation in how vulnerability tools report errors: some may give a filename and line number like this: 

```
In file: benchmarks/Suhabe/benchmarks/integer_overflow_mapping_sym_1.sol:7

map[k] -= v
```

and some may give a file name, line number, and column offset as `solc` does: 

```solc
race_condition/RaceCondition.sol:5:46: Warning: This declaration shadows an existing declaration.
    function totalSupply() constant returns (uint totalSupply);
                                             ^--------------^
```

Above there is also some source-code text which extends the location information: not only is a column offset shown, but the relevant region _after_ that is marked. 

Sometimes a bytecode offset in EVM is given instead of, or additionally as a location. For example in Mythril you can have: 
```
PC address: 145
``` 
or in Manticore:
```
  EVM Program counter: 145
```

Finally, there could be _no_ location reported. That sometimes happen if the nature of the problem is of a global nature. 

# So what factors go into specifying locations? 

Judgement is needed in indicating a location. Clearly if there is no location reported for a tool, you don't give a location. [Or do we want to be explicit about that?]

Using a line number can be vague, but then a little vagueness can be useful if things shift around over time. 

Specifying an EVM bytecode offset is great if the issue is expected to be detected by things that speak bytecode. Some things work at the source-code level only. 

It has also been suggested that giving a fragment of source text or EVM bytecode might be easy, provided the strings are unique.

So in sum, use your judgement as to 

* how specific or vague you should be
* list the kinds of locations are the tools expected to provide

# A laundry list of location types

If the tool accepts a single filename containing sourcecode or bytecode, then providing a filename is optional.

However using tools where there could be several files involved, perhaps in an IDE or truffle project it is helpful to give the file name. When given, we will match the tail part of the filename, so drop off folder names unless there could be confusion over files with the same name in different folders.

Within a source-code-file there can be:

* contract name
* function name

* line number
* line number ranges
* starting line and column 
* starting line and column to ending line and column
* Above expressed as a character offset and length (Solidity's AST and sourcemap do this)
* source or bytecode text

[Do we add a fuzzy option? Or assume fuzziness?]

Finally locations can be marked with 

* specific versions of the programming language used 
* compiler options
* tools used
* versions of tools used.

# Examples of locations

```yaml
- location:
   - line_number: 10  # some vageuness here, presumably intentional
```
and with an explicit filename: 

```yaml
- location:
   - line_number: 10  # some vageuness here, presumably intentional
```

and with an explicit filename: 

```yaml
- location:
   - filename: race_condition.sol
   - line_number: 10  # some vageuness here, presumably intentional
```

Line number is the absolute line number in the file, not a position relative to a contract or function.  
 
The above says that the problem is found in file race_condition.sol on somewhere on line 10 of the source code. For analyzer tools that work with bytecode, this by itself wouldn't be enough to narrow a location. So could add a bytecode offset like this: 

```yaml
- location:
   - filename: race_condition.sol
   - line_number: 10  # some vageuness here, presumably intentional
   - bytecode_offset: 46
```

The runner would then decide which of the values `line_number` or `bytecode_offset` to use based on the kind of tool it is running. 

If instead we were working with a tool that worked with an AST, adding an offset might be better:

```yaml
- location:
   - src: "0:24"
```

[Mention the file index such as 0:24:0?] 

