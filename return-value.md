1. $ ls
   $ echo $?
2. $ zxvrft
   $ echo $?
3. $ ls /doesnotexist
   $ echo $?
4. $ mkdir /foo
   $ echo $?
5. $ echo hello
   $ echo $?
6. $ ping 127.0.0.1
   $ echo $?
7. $ ping foo.bar.bim
   $ echo $?

when each of these commands are issued there is an output. either the output is a standard output or an standard error.
after each command I issued the command echo $? and also there is a numerical value output. whenever the output is correct it returns the numerical value output of 0. But whenever there is an error, the numerical value runs randomly above the value 0. 