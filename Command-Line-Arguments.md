- #! /bin/bash
   echo I am $0 -- I am args.sh

- #! /bin/bash
  echo I am $0
  echo I got $# command-line arguments --I am args.sh
                                       I got 0 command-line arguments

Output variations from these examples
- $ bash args.sh -- I am args.sh
                    I got 0 command-line arguments
- $ bash args.sh foo -- I am args.sh
                        I got 1 command-line arguments
- $ bash args.sh foo bar bim baz -- I am args.sh
                                    I got 4 command-line arguments
- $ bash args.sh 1 2 3 "hello world" -- I am args.sh
                                        I got 4 command-line arguments
