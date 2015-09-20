As we gain experience with Simple VIVO and the underlying Pump software, we'll collect ideas for future features here.  There are no promises here, and some ideas that seemed worthwhile at the time, may fade in importance as experience grows.

Some of the issues are for the "end user," which for Simple VIVO is typically the VIVO data manager.  Some are for programmers using the Pump.  And some are for the developers of the software to allow the software to grow and improve in a reasonable way.

Features are numbered simply to make referring to them easier.  The numbering does not imply an ordering.

*Note:  Some people may ask "why have future features in the wiki rather than in the issues?  After all, you can mark issues as "future" and exclude them from various lists.  And the answer is that I found that mixing the issues together was inconvenient and misleading.  GitHub does not have the ability to save queries of the issues, so each time I wanted to see the current issues, I had to explicitly exclude the issues marked "later".  Eventually I decided to gather the "later" features here and close them out of the issues list, reserving the issues list for features under active development.*

# Possible Future Features

1. Refactor two_step and three_step as recursive.  Pump should support any path length through recursive application of path. Need to be clever about "one back" and one forward" and then it should be feasible. Will take a good lucid morning.
1. Simple VIVO should read and write from stdin and stout respectively.  Support stdin and stdout as sources and sinks for source data.  As in:
```
filter | filter | python sv.py | cat > file
```
1. Simple VIVO should put data directly into VIVO with the need to write a file of RDF to be loaded manually. 

