The SmaugCS project arose out of a desire to have a feature-rich MUD written in C# without having to write one from the ground up.  After an extensive search for C# MUDs turned up a very (very!) short list, I leaned back on my familiarity and fondness for the Smaug MUD code and SmaugFUSS (because it was windows compatible).

Initially the goal was to simply convert the code from c++ to C#, but as I went along I realized that I would have to refactor it in order to truly convert much of the code.  Data structures like structs and pointer manipulation just aren't the same or even able to be properly handled in C#.  

So, I dove into a full refactor.  My approach has been a methodical one, moving functions into their own files, grouping them into projects, turning structs into classes, lookup and constants into enumerations, turning Area files and other data files into LUA scripts, and then adding some database support for "Live" data (data which is changed and needs to have its state saved between sessions).

Does it run?  No, not even close.  Maybe one day, but for now it doesn't.  Though I have made sure it compiles and I try to make sure that at least some of it is unit-tested.  That too is an on-going and arduous process, given the complexities of some of the code and how tangled and inter-woven it is.
