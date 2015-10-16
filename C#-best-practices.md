Please carefully read [MSDN C# Coding Conventions](https://msdn.microsoft.com/en-us/library/ff926074.aspx) first.

You might also consider:

**Please take into account everything below is pending of consensus**

Indentation
===========

Using 4 spaces over TAB is prefered, both for code clearness and visualization on Github page and console like environments.

On VS (Visual Studio) this might be configured (if no defaulted) in: 

> `Tools` -> `Options` -> `Text Editor` (Left dropdown) -> `C#` -> `Tabs` -> Select `Insert Spaces` and set `4` in `Tab size` and `Indent size`.

On MonoDevelop:
> `Project`-> `Solution Options` -> `Source code` (left pane) -> `Code Formatting` -> `C# source code` -> Uncheck `Use default settings from 'Text file'`, change `Tab width` and `Indent width` to `4`, and check `Convert tabs to spaces`

Documentation
=============

All methods, classes... should be documented in C# style (example below). Also, take into account:

* Setters and Getters need no documentation unless its name is not clear to everyone (ie. getCanonicalName, what does canonical name mean?)
* Parameters, as getters and setters, need no explanation unless it's not clear what they do
* Return values should be always documented, specially if they might return `null` or unexpected values
* Written in English if possible

Example:
```
    /// <summary>
    /// Gathers information for a race and type.
    /// </summary>
    /// <param name="race">Race to look for</param>
    /// <param name="type">Type to look for</param>
    /// <exception cref="System.NotImplementedException">Thrown when a race/type combination is not found</exception>
    /// <returns>The UnitInfo object of that race/type combination</returns>
    public UnitInfo getInfoOf(Races race, Types type)
    ...
```

*Note: Visual Studio autocompletes documentation when writting ///*

Naming convention
=================

Without ignoring what MSDN says, all function, variables... names should be:

* In English if possible
* Descriptive

Indent Style (non empty blocks)
==============================

Allman will be used over K&R (Egyptian) brackets:

Correct: 
```
if (condition)
{
    ...
}
```

Incorrect: 
```
if (condition) {
    ...
}
```

Indent Style (empty blocks)
==============================
When wrapping an empty block, brackets should be inlined and a space should be both written before the first bracket and between them.

For example:
```
ClassConstructor() { }
```