printf seems convenient for diagnostic purposes but we have had multiple instances of times when printf statements written by one person do not get removed, which the everyday user does not want to see.  

To address this problem there is now a new capability in Python

There is a new Debug routine that can be just like Log or printf

so if you include in your code 
Debug("Whatever", variables)

and you also use the following switch on the command line

py -v 5

i.e. verbosity > 4, then this will print to Stdout and to the log file 

Debug: Whatever ...

but if you do not include the -v 5 switch, nothing will be printed out anywhere.

As a matter of policy, I think one should conclude that after some reasonable period of time, we should clean out and Debug features from the code, if that part of the code is not being worked on, just as we would today if we found printf statements in the code

I suggest everyone tries this and then If everyone agrees, I will edit this page to reflect this approach as our standard.  If not, then perhaps you can suggest an alternative.

