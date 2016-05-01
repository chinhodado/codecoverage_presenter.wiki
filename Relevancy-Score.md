# Definition

**Relevancy** is defined by how relevant a certain file is with respect to all the tests it is used in.
It is arbitrarily defined based on a number of criteria that must be respected.  

# How is it calculated?

For the majority of cases, we found the following equation to be the most suitable:  
`f(x, y) = (2 * (1 / (1 + (x/y)))) - 1`  
where x is the minimum number of siblings, and y is the total possible number of siblings.

We define a sibling as a test, so the minimum number of siblings is the minimum number of tests a line is used in and the total number of siblings is the total number of tests that the line could be used in.

We use the fraction `x/y` so that the score not only depends on the number of siblings but also the total number of tests.
  
The reason we chose this equation is by the following:
___
We need a way to produce a relevancy score between 0% and 100% given that we have a fraction `z = (x/y)` where we must assign a score of 100% to the file if `z = 0` and a score of 0% if `z = 1`. Keep in mind that `0 <= z <= 1`.

There are a couple of options for functions that we can use but we chose: 
`f(z) = 1/(1 + z)`  

Now, `f(z)` has the range `[0.5, 1]` for `0 <= z <= 1`.  

We can normalize it with the following:  
`0.5 <= f( 1 >= z >= 0 ) <= 1`   
`2(0.5) <= 2(f( 1 >= z >= 0 )) <= 2(1)`   
`1 - 1 <= 2(f( 1 >= z >= 0 )) - 1 <= 2 - 1`   
`0 <= 2(f( 1 >= z >= 0 )) - 1 <= 1`  

This leaves us with a normalized function:  
`f(x, y) = (2 * (1 / (1 + (x/y)))) - 1` 

The function can now give a relevancy score of 100% when `z = 0` and 0% when `z = 1`.
___

The function is further simplified to:  
`f(x, y) = (y - x)/(y + x)` 

In the calculation we use:
`f(x, y) = (y - x)/(y + x + 1)`  
as we define y as `total number of tests - 1`. 

It is calculated [here](https://github.com/klahnakoski/ActiveData/blob/dev/active_data/jobs/codecoverage.py#L114).

[Here](https://docs.google.com/spreadsheets/d/1EQV9bC2gBcv-vvUTipQqfnTslKxHI4EOGBhdnjBfsG8/edit#gid=1988763324) is a data sheet which can help in understanding how the function behaves. There are other sheets there with different functions attempting to produce the same score with a differing behavior. Sheet **3** and **4** contain the functions that are currently in use and sheet **4** also has the ability to have it's constant modified to produce a different behavior. Sheet **6** contains a confirmation that the formula `f(x, y) = (y - x)/(y + x)` indeed behaves in the same way as `f(x, y) = (2 * (1 / (1 + (x/y)))) - 1`.

## Side-Note

If we want to know the proportion of tests which are above a certain relevancy score we can use the following inequality:  
`(x/y) <= (2/(R+1)) - 1`  
where R is defined as the fractional relevancy score in the range [0, 1].

For example, if we want to know what proportion of tests will be above 70%, we can approximately deduce that ~17% of tests will be included in the top 70%. This is because `(x/y) ~= 0.17` which means that the fraction `(x/y)` cannot surpass 17%. Therefore, we can say that if over 17% of the total number of tests are touched, the relevancy will be under 70% and vice versa.

# Why is it useful?
The relevancy score is based on the uniqueness of the file. If it is a very unique file, then it will have a high relevancy score and vice versa. As we calculate the score at a line-level granularity, we can also say that a score of 100% means that there exists a test (or many tests) which has lines covered in it that are not covered by any other test.
Once the score drops from 100% it means that there are no tests which cover any line uniquely but the closer it is to 100% the closer it is to having lines uniquely covered in a test. At, or approaching 0% will mean that the file in question is a very common file and almost all lines are used equivalently throughout all the tests. It is also likely to be part of a set of irrelevant files that are used in testing but not being tested. 

An example of where this relevancy score comes from would be the file `BrowserUtils.js`. It has a score of 100% because it has one line (193) which is uniquely used in the test `browser_CTP_plugins.js` even though many of it's other covered lines are used in other tests. A few more examples dealing with this file can be found [here](https://github.com/chinhodado/codecoverage_presenter/wiki/Examples), you will notice that the line number 193 in the first example is italicized.

So far, the relevancy score is based on the uniqueness of a given source file with respect to all the tests it is needed in. But for more advanced queries such as `Given a set of patched files, which tests should I run?` there will need to be additional criteria taken into account so that the resulting score is much more meaningful. 

# Features in progress or that need to be done.
The way in which relevancy is calculated for `Given a set of patched files, which tests should I run?` will need to be modified to something which does not take into account the uniqueness of the files.  

One of the solutions proposed so far will be using the minimum cover set of all tests which can completely cover the source file that is modified. After that set is obtained, we look through all the other tests and see if there are any tests which have the similarities in their path name, making tests that are closer to the source file with respect to the source tree have a higher relevancy score. A final pass may be possible which will increase or decrease the test scores based on whether or not the test is currently passing and the time it takes to run the test.

There is also still the possibility that the way in which the score is calculated can be modified for a different behavior. 
