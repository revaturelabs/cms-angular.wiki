This page details the Url Regex used to filter Urls input during Content Creation.

------------------------------------------------

Whole REGEX

> `/^((http[s]?|ftp):\/\/)(((\w+\.)?\w+\.\w{2,})|(\d{1,3}.\d{1,3}.\d{1,3}.\d{1,3}))(\/[\w-]+(\.\w+)?)*(\?|\?[\w-]+=[\w-]*(&[\w-]+=[\w-]*)*)?(#[\w-]*)?\/?$/`
   
   
Example Valid URL

>    http://www.test.com/dir/file-name.jpg?var1=foo&var2=&var3=this2#foo/

***

Parts that Make Up the REGEX

1.)

http://   OR   https://   OR   ftp://

>    `(http[s]?|ftp):\/\/`

***

2.)

[www.]a-z.a-z   OR   #.#.#.#

>    `(((\w+\.)?\w+\.\w{2,})`   OR   `(\d{1,3}.\d{1,3}.\d{1,3}.\d{1,3}))`

so

>    `(((\w+\.)?\w+\.\w{2,})|(\d{1,3}.\d{1,3}.\d{1,3}.\d{1,3}))`

***

3.)

/sub-dir(.jpg)   FOR   0 - many times

>    `\/[\w-]+(\.\w+)?`   FOR   * times

so

>   `(\/[\w-]+(\.\w+)?)*`

***

4.)

?   OR   {

   ?some-thing=something-else

>    `\?[\w-]+=[\w-]*`

      AND

   &some-thing=something-else   FOR   0 - many times

>    `(&[\w-]+=[\w-]*)*`

}   FOR   0 - 1 time

>    `(\?`   OR   `(\?[\w-]+=[\w-]*`   AND   `(&[\w-]+=[\w-]*)*))?`

so

>    `(\?|\?[\w-]+=[\w-]*(&[\w-]+=[\w-]*)*)?`

***

5.)

#pa-rt   FOR   0 - 1 time

so

>    `(#[\w-]*)?`

***

6.)

/   FOR   0 - 1 time

so

`\/?`