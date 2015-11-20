Welcome to the cuddly-octo-wookie wiki!

There is a bunch of useful information.

**Some articles about importing modules.**

* [S/O ValueError: `Attempted relative import in non-package`](http://stackoverflow.com/questions/11536764/attempted-relative-import-in-non-package-even-with-init-py)

    solution:
    ```
    python -m tests.test_dvach
    ```

* Further reading

    [Chapter 10. Modules and Packages](http://chimera.labs.oreilly.com/books/1230000000393/ch10.html#_solution_171)

* Related

    * [Structuring Your Project](http://docs.python-guide.org/en/latest/writing/structure/)
    * [Python Fundamentals Tutorial: Code Organization](https://newcircle.com/bookshelf/python_fundamentals_tutorial/code_organization)
    * [Structuring, Testing, and Maintaining Python Programs](http://intermediate-and-advanced-software-carpentry.readthedocs.org/en/latest/structuring-python.html)
    * [PEP 0328 -- Imports: Multi-Line and Absolute/Relative](https://www.python.org/dev/peps/pep-0328/)
    * [Docs](https://docs.python.org/2/tutorial/modules.html#intra-package-references)
    * [S/O Detailed answer](http://stackoverflow.com/questions/14132789/python-relative-imports-for-the-billionth-time)

**List Comprehension**

* [Efficiency of list comprehensions](http://blog.cdleary.com/2010/04/efficiency-of-list-comprehensions/)

> The speed of list comprehensions is notably better than for-loops when appending items to the list.

> List comprehensions perform better here because you don’t need to load the append attribute off of the list and call it as a function. Instead, in a comprehension, a specialized LIST_APPEND bytecode is generated for a fast append onto the result list.

> Much more information and a better explanation in the source below.