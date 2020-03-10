**Tool:** PyDoc

**Advantages of Pydoc:** 

1. Ridiculously fast search on large datasets. 
2. Very fast indexing and small index size.
3. Great relevance, can be tuned even further with field weighting and proximity limits.
4. Support for morphology; soundex & porter stemmers (EN & RU) included.
5.Superfast compare to other tools

**Disadvantages of PyDoc:**
1. No live updates, but you can come close with an index + delta scheme.


**### How to use PyDoc**

pydoc <name> ...

    Show text documentation on something.  <name> may be the name of a
    Python keyword, topic, function, module, or package, or a dotted
    reference to a class or function within a module or module in a
    package.  If <name> contains a '/', it is used as the path to a
    Python source file to document. If name is 'keywords', 'topics',
    or 'modules', a listing of these things is displayed.

pydoc -k <keyword>

    Search for a keyword in the synopsis lines of all available modules.

pydoc -n <hostname>

    Start an HTTP server with the given hostname (default: localhost).

pydoc -p <port>

    Start an HTTP server on the given port on the local machine.  Port

    number 0 can be used to get an arbitrary unused port.

pydoc -b

    Start an HTTP server on an arbitrary unused port and open a Web browser

    to interactively browse documentation.  This option can be used in

    combination with -n and/or -p.


pydoc -w <name> ...

    Write out the HTML documentation for a module to a file in the current

    directory.  If <name> contains a '/', it is treated as a filename; if

    it names a directory, documentation is written for all the contents.