This page details the Url Regex used to filter Urls input during Content Creation.

------------------------------------------------
Whole REGEX
> /^((http[s]?|ftp):\/\/)(((\w+\.)?\w+\.\w{2,})|(\d{1,3}.\d{1,3}.\d{1,3}.\d{1,3}))(\/\w+(\.\w+)?)*(\?|\?\w+=\w*(&\w+=\w*)*)?(#\w*)?$/
   
   
Example URL
>    http://www.test.com/dir/filename.jpg?var1=foo&var2=&var3=this2#foo


-------------------------------------------------

Parts that Make Up the REGEX

1.)
http://   OR   ftp://
>    ((http[s]?|ftp):\/\/)




2.)
[www.]a-z.a-z   OR   #.#.#.#
>    (((\w+\.)?\w+\.\w{2,})   OR   (\d{1,3}.\d{1,3}.\d{1,3}.\d{1,3}))
-------
>    (((\w+\.)?\w+\.\w{2,})|(\d{1,3}.\d{1,3}.\d{1,3}.\d{1,3}))




3.)
/subdir(.jpg)   FOR   0 - many times
>    \/\w+(\.\w+)?   FOR   * times
------------
>   (\/\w+(\.\w+)?)*
   
   
   
   
4.)
?   OR   {
   ?something=somethingelse
>    \?\w+=\w*
      AND
   &something=somethingelse   FOR   0 - many times
>    (&\w+=\w*)*
}   FOR   0 - 1 time
>    (\?   OR   (\?\w+=\w*   AND   (&\w+=\w*)*))?
---------
>    (\?|\?\w+=\w*(&\w+=\w*)*)?




5.)
#part   FOR   0 - 1 time
-----------
>    (#\w*)?