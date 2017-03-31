This command ([source](http://stackoverflow.com/questions/14223233/list-all-directories-recursively-in-a-tree-format)) does a good work.
```
find ./ -print | sed -e 's;[^/]*/; /;g;s;/ ;    ;g;s;^ /$;.;;s; /;|-- ;g'
```