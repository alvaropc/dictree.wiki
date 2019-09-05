Welcome to the dictree wiki!

Dictree is here to solve some problems I found working with python dictionaries.

Sometimes, I had to deal with yaml files in which the information was clearly divided in levels, for instance, something like this:

```
project: test
version: 1.0
name: testname
source:
  s3:
    bucket: test_bucket
    path: test_path

permissions:
  s3: 
    - read
    - write
        
```

In this example we can clearly see 3 levels of information. 

* Level 1: main info talking about the project and key to source data and permissions granted to each type of source

* Level 2: type of source to use and permissions to each source.

* Level 3: source info.

In dict format, is quite annoying to access information at level 3, because you have to access like dict[source][s3][path]. And this is even more annoying when, for instance, level 2 key is variable and can be not only "s3" but "local".

Dictree try to solve this problematic when working with dictionaries having a clearly tree/graph structure:

```
<Main branch>
version---project----name-------source-------------------------permissions
                      <branch 1>   |                               | <branch 2>
                                   |                               |
                                   s3                              s3
                                ---|---                            |
                     <branch 3> |     |  <branch 4>        list_of_permissions
                              bucket  path

```




