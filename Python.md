The Python target of UniCC so far has been tested with the file [expr.py.par](https://github.com/phorward/unicc/blob/develop/examples/expr.py.par).

In UniCC v1.2 it is important that the correct indention level is satisfied, so that code must be supplied `[*this_way()*]` istead if C-styled `[* this_way() *]`. Also coding with multiple lines of code is not fully supported so far, so that 

```python
[*this()

    if should == be:
         print("the right way")*]
```

will fail, because indentation is not met. In a future version of UniCC, this may be handled by using special indentation guide tags on target codes.

Help and support on the Python target is highly appreciated.