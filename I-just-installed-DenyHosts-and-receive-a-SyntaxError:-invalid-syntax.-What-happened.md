If you see an error similar to this:
```
File "/etc/init.d/denyhosts", line 72  
   if args: cmd+= ' '.join(args)
                ^
 SyntaxError: invalid syntax
```

Then you are using an earlier version of Python. DenyHosts requires Python v2.6 or later.