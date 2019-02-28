## For Java LambdaMOO Version 1.0

This is very strongly based on the LambdaMOOO's Programmer's Manual, version 1.8.0p5 by Pavel Curtis
aka Haakon aka Lambda.

* [Introduction](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_1.html#SEC1)§
* [The LambdaMOO Database](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_2.html#SEC2)§
  * [MOO Value Types](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_3.html#SEC3)§
  * [Objects in the MOO Database](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_4.html#SEC4)§
    * [Fundamental Object Attributes](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_5.html#SEC5)§
    * [Properties on Objects](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_6.html#SEC5)§
    * [Verbs on Objects](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_7.html#SEC5)§
* [The Built-in Command Parser](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_8.html#SEC8)§
* [The MOO Programming Language](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_9.html#SEC8)§
  * [MOO Language Expressions](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_10.html#SEC10)§
    * [Errors While Evaluating Expressions](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_11.html#SEC10)§
    * [Writing Values Directly in Verbs](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_12.html#SEC10)§
    * [Naming Values Within a Verb](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_13.html#SEC10)§
    * [Arithmetic Operators](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_14.html#SEC10)§
    * [Comparing Values](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_15.html#SEC10)§
    * [Values as True and False](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_16.html#SEC10)§
    * [Indexing into Lists and Strings](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_17.html#SEC10)§
      * [Extracting an Element from a List or String](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_18.html#SEC10)§
      * [Replacing an Element of a List or String](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_19.html#SEC10)§
      * [Extracting a Subsequence of a List or String](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_20.html#SEC20)§
      * [Replacing a Subsequence of a List or String](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_21.html#SEC20)§
    * [Other Operations on Lists](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_22.html#SEC20)§
    * [Spreading List Elements Among Variables](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_23.html#SEC20)§
    * [Getting and Setting the Values of Properties](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_24.html#SEC20)§
    * [Calling Built-in Functions and Other Verbs](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_25.html#SEC20)§
    * [Catching Errors in Expressions](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_26.html#SEC20)§
    * [Parentheses and Operator Precedence](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_27.html#SEC20)§
  * [MOO Language Statements](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_28.html#SEC20)§
    * [Errors While Executing Statements](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_29.html#SEC20)§
    * [Simple Statements](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_30.html#SEC20)§
    * [Statements for Testing Conditions](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_31.html#SEC20)§
    * [Statements for Looping](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_32.html#SEC20)§
    * [Terminating One or All Iterations of a Loop](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_33.html#SEC20)§
    * [Returning a Value from a Verb](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_34.html#SEC20)§
    * [Handling Errors in Statements](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_35.html#SEC20)§
    * [Cleaning Up After Errors](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_36.html#SEC20)§
    * [Executing Statements at a Later Time](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_37.html#SEC20)§
  * [MOO Tasks](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_38.html#SEC20)§
  * [Built-in Functions](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_39.html#SEC20)§
    * [Object-Oriented Programming](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_40.html#SEC20)§
    * [Manipulating MOO Values](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_41.html#SEC20)§
      * [General Operations Applicable to all Values](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_42.html#SEC20)§
      * [Operations on Numbers](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_43.html#SEC20)§
      * [Operations on Strings](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_44.html#SEC20)§
      * [Operations on Lists](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_45.html#SEC20)§
    * [Manipulating Objects](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_46.html#SEC20)§
      * [Fundamental Operations on Objects](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_47.html#SEC20)§
      * [Object Movement](Object-Movement)
      * [Operations on Properties](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_49.html#SEC20)§
      * [Operations on Verbs](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_50.html#SEC20)§
      * [Operations on Player Objects](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_51.html#SEC20)§
    * [Operations on Network Connections](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_52.html#SEC20)§
    * [Operations Involving Times and Dates](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_53.html#SEC20)§
    * [Operations for Fuzzy Matching](Fuzzy Matching)
    * [MOO-Code Evaluation and Task Manipulation](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_54.html#SEC20)§
  * [Administrative Operations](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_55.html#SEC20)§
* [Server Commands and Database Assumptions](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_56.html#SEC20)§
  * [Built-in Commands](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_57.html#SEC20)§
    * [Command-Output Delimiters](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_58.html#SEC20)§
    * [Programming](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_59.html#SEC20)§
    * [Flushing Unprocessed Input](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_60.html#SEC20)§
    * [Initial Punctuation in Commands](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_61.html#SEC20)§
  * [Server Assumptions About the Database](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_62.html#SEC20)§
    * [Server Options Set in the Database](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_63.html#SEC20)§
    * [Server Messages Set in the Database](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_64.html#SEC20)§
    * [Checkpointing the Database](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_65.html#SEC20)§
    * [Accepting and Initiating Network Connections](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_66.html#SEC20)§
    * [Associating Network Connections with Players](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_67.html#SEC20)§
    * [Out-of-Band Commands](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_68.html#SEC20)§
    * [The First Tasks Run By the Server](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_69.html#SEC20)§
    * [Controlling the Execution of Tasks](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_70.html#SEC20)§
    * [Controlling the Handling of Aborted Tasks](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_71.html#SEC20)§
    * [Matching in Command Parsing](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_72.html#SEC20)§
    * [Restricting Access to Built-in Properties and Functions](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_73.html#SEC20)§
    * [Creating and Recycling Objects](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_74.html#SEC20)§
    * [Object Movement](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_75.html#SEC20)§
    * [Temporarily Enabling Obsolete Server Features](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_76.html#SEC20)§
* [Function Index](https://tecfa.unige.ch/guides/MOO/ProgMan/ProgrammersManual_77.html#SEC20)§

