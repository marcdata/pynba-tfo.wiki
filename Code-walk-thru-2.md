So in the first part, we just went over some basics about loading/reading data. This time we'll talk about some of the helper functions we used. 

Let's start with this one: 



`def parseMake(s):`
    `""" Parses out shot description information from the descriptive text in dataset.`
    `Identifies Made Shots and Missed Shots."""`
    `isMake = s.find("makes")`
    `isMiss = s.find("misses")`
    `result = -1`
    `if isMake > 0: result = 1`
    `if isMiss > 0: result = 0`
    `return result`