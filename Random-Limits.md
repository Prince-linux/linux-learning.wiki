##RANDOM-LIMITS
random, srandom, initstate, setstate - random number generator
   The random() function uses a nonlinear additive feedback random  number
       generator  employing a default table of size 31 long integers to return
       successive pseudo-random numbers in the range from 0 to RAND_MAX.   The
       period  of  this  random  number generator is very large, approximately
       16 * ((2^31) - 1).

- #!/bin/bash
  r=$(( ((RANDOM)|RANDOM) % 1500 + 1 ))
  echo $r

This script generates numbers randomly between 1 and 1500.

     According to the bash man page, $RANDOM is distributed between 0 and 32767; that is, it is an unsigned 15-bit value. Assuming $RANDOM is uniformly distributed, you can create a uniformly-distributed unsigned 30-bit integer as the above does.
