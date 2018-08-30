# What's the problem? 

In order to know if a vulnerability tool has correctly identified a problem, we need to know where the problems are located. 

This poses a problem in that there is a potential for a lot of variation in how vulnerability tools report errors: some may give a filename and line number like this: 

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

and you see there is also some text given, possibly extening the information given. Above not only is a column offset shown, but the relevant region after that is marked. 

Sometimes a bytecode offset in EVM is also sometimes given instead of or additionally as a location. For example in Mythril: 
```
PC address: 145
``` 
or 
```
  EVM Program counter: 145
```
in Manticore.

Finally, it should be noted that ther ecould be that there is _no_ location reported. That sometimes happen if the nature of the problem is of a global nature. 

# So what factors go into specifying locations? 

Judgement is needed in indicating a location. Clearly if there is no location reported for a tool, you don't give a location. [Or do we want to be explicit about that?]

Using a line number can be vague, but then a little vagueness can be useful if things shift around over time. 

Specifying an EVM bytecode offset is great if the issue is expected to be detected by things that speak bytecode. Some things work at the source-code level only. 

So in sum, use your judgement as to 

* how specific or vague you should be
* list the kinds of locations are the tools expected to provide

# A laundry list of location types

When there is a file name associated with the code, that should be given. We will match the tail part of the filename, so drop off folder names unless there could be confusion over files with the same name in different folders.

Within a file there can be:

* contract name
* function name

* line number
* line number ranges
* starting line and column 
* starting line and column to ending line and column
* Above expressed as a character offset and length (Solidity's AST and sourcemap do this)

[Do we add a fuzzy option? Or assume fuzziness?]

Finally locations can be marked with 

* specific versions of the programming language used 
* compiler options
* tools used
* versions of tools used.

