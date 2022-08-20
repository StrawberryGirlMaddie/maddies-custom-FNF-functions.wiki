# general use
this script makes it so you have more than 1 hp bar.
you know when you "kill" a boss, but it has another hp bar?
i tried to recreate that in lua.

## functions
### setMaxBars(value, show)
`value` - the amount of max bars the player should have.

`show` - if value is 1, and this is true, the bars counter will show anyways.
(after the bar counter disappears, it does not go away normally.)

### setBars(value, forced)
`value` - the amount of bars the player will have.

`forced` - if this is true, it lets you set the bar amount to above the max value.

### checkForBars(operation, value)
the name is a bit misleading, this compares the current bar value to a number.  
`operation` - what comparison will be made  

the operations can be:

'=' - equal

'~=' - not equal

'>' - greater than

'<' - less than

'>=' - greater or equal to

'<=' - less or equal to

(this should be a text value)

`value` - the number that the bars will be compared to

example:

`
if checkForBars('>', 2) then  

    --this code only runs if the current bar amount is bigger than 2  

end  
`