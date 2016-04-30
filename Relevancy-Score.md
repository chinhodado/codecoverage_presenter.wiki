# How is it calculated?

For the majority of cases, we found the following equation to be the most suitable: 
___ 
`f(x, y) = 2(1/1+(x/y)) - 1`  
___
where x is the minimum number of siblings, and y is the total possible number of siblings.

  
The reason we chose this equation is by the following:
___
We need a way to produce a relevancy score between 0% and 100% given that we have a fraction `z = (x/y)` where we must assign a score of 100% to the file if `z = 0` and a score of 0% if `z = 1`. Keep in mind that `0 <= z <= 1`.
___

It is calculated [here](https://github.com/klahnakoski/ActiveData/blob/dev/active_data/jobs/codecoverage.py#L114).

# Why is it useful?

# Features in progress or that need to be done.
