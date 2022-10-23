> _This is the first half of the Rubricizer; it takes the numbers from the raw canvas export & converts it into gradebook format, then places it into the Gradebook tab._

**Haven't finished implementing it yet!**

Functions working:
* Raw cleanup

Functions To-Do:
* everything else


***
# Function Details
### "raw_cleanup"
Parameters:
1. raw canvas export tab

Returns: none

> Cleans the raw canvas export tab by deleting excess rows/columns: those that are empty, or that have the scores calculated by Canvas (those that're "read only").

Logs: begin/end messages.
