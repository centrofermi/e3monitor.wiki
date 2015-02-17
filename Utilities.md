Change a variable name in all the repository.

     export LC_CTYPE=C LANG=C
     find . -name '*.py' -print0 | xargs -0 sed -i -e 's/this/that/g'