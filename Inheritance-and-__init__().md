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

In the other hand we need yo use `super()` to invoke parent's init:

```
class A(object):

    def __init__(self):
        print 'hello!'


class B(A):
    def __init__(self):
        super(B, self).__init__()
        print 'B init!'

    def test(self):
        print 'hi from B!'


x = B()
x.test()

>>> hello!
>>> B init!
>>>hi from B!
```
