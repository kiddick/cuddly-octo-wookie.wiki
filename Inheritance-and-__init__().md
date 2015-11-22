In case if there is no `__init__()` in child's class, parent's `__init__()` will be used.

```
class A(object):

    def __init__(self):
        print 'hello!'


class B(A):

    def test(self):
        print 'hi from B!'


x = B()
x.test()

>>> hello!
>>> hi from B!
```