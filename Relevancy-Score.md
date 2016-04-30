# How is it calculated?
**Definition:**   
**Relevancy** is defined by how relevant a certain file is with respect to all the tests it is used in.
It is arbitrarily defined based on a number of criteria that must be respected.  

For the majority of cases, we found the following equation to be the most suitable:  
`f(x, y) = (2 * (1 / (1 + (x/y)))) - 1`  
where x is the minimum number of siblings, and y is the total possible number of siblings.

We use the fraction `x/y` so that the score not only depends on the number of siblings but also the total number of tests.
  
The reason we chose this equation is by the following:
___
We need a way to produce a relevancy score between 0% and 100% given that we have a fraction `z = (x/y)` where we must assign a score of 100% to the file if `z = 0` and a score of 0% if `z = 1`. Keep in mind that `0 <= z <= 1`.

There are a couple of options for functions that we can use but we chose: 
`f(z) = 1/(1 + z)`  

Now, `f(z)` has the range `[0.5, 1]` for `0 <= z <= 1`.  

We can normalize it with the following:  
`0.5 <= f( 1>= z >= 0 ) <= 1`   
`2(0.5) <= 2(f( 1>= z >= 0 )) <= 2(1)`   
`1 - 1 <= 2(f( 1>= z >= 0 )) - 1 <= 2 - 1`   
`0 <= 2(f( 1>= z >= 0 )) - 1 <= 1`  

This leaves us with a normalized function:  
`f(x, y) = (2 * (1 / (1 + z))) - 1` 

The function can now give a relevancy score of 100% when `z = 0` and 0% when `z = 1`.
___

The function is further simplified to:  
`f(x, y) = (y - x)/(y + x)` 

In the calculation we use:
`f(x, y) = (y - x)/(y + x + 1)`  
as we define y as `total number of tests - 1`. 

It is calculated [here](https://github.com/klahnakoski/ActiveData/blob/dev/active_data/jobs/codecoverage.py#L114).

[Here](https://docs.google.com/spreadsheets/d/1EQV9bC2gBcv-vvUTipQqfnTslKxHI4EOGBhdnjBfsG8/edit#gid=1988763324) is a data sheet which can help in understanding how the function behaves. There are other sheets there with different functions attempting to produce the same score with a differing behaviour.

# Why is it useful?
The relevancy score is based on the uniqueness of the file. If it is a very unique file, then it will have a high relevancy score and vice versa. 

# Features in progress or that need to be done.
Currently, there is no way of determining a true relevancy of
