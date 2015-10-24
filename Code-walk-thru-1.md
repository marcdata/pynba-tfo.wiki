## This project explained
So here's an example of how to read in data with Python and Pandas, and why it's so useful. 

In this series, I’m going to describe how this NBA Two-for-One analysis project works. 

Also, it should serve as a simple “how to do analysis in Python and Pandas” example, with real data, and real issues. (no simple “import iris” data sets for you).

### 1 - Importing the data. 

Our data came, conveniently, in a series of csv files. (csv files were generated using a different tool to query data from a site (basketball-reference.com). This is a very common way to get data, a simple, vanilla format. 

So, our basic approach here is read in csv’s one by one, do some simple processing, and load them into a big dataframe, aptly called bigdf. 

One of the reasons Pandas is great is because it comes with handy built-in functions like read_csv(), which make it easy to get your data in initially. 

So, we have a filepath defined in filepath, and voila

`    
    # Collect our final here in this bigdf dataframe.
    bigdf = pd.DataFrame()
    
    for tn in teamnames:
        filepath = os.path.normpath(filepre + tn + filepost)
        print "reading... ", filepath
    
        df = read_csv(filepath)
    `

And it’s done. We have a dataframe in df. (here, we're assuming that filepath etc is already defined, tn is the current team_name in the loop, and teamnames is a list of names which help define the path to the cvs file.)

Next, we’ll give some flavor of how to go about fixing your data, some cleaning, and converting fields around. 

`
`        converted_times = [getSec(temp) for temp in df.Time]
        df['Time2'] = converted_times
        
        #df["Time2"].hist(bins=100)
        
        df2 = df[df["Time2"] < 180]
        df2 = df2[df2["Qtr"] != "4th" ]
        df2 = df2[df2["Qtr"] != "OT" ]
        df2 = df2[df2["Qtr"] != "2OT"] 
`
So far, we've done two things, convert time from a string format like "02:25" (which is how it comes thru in the csv) and convert it into a regular int to make future analysis easier. 

As well, we're going to start cutting out data-- cutting on the Time2 field (because we're not interesting in shot times before that), and starting to toss out extra quarters and periods, the 4th quarter and overtime periods. And in doing that, we start using a new dataframe called df2. 

Next up we'll do some more data conversions: 

        # bin epochs with epochTime
`       df2["epoch"] = [epochTime(s) for s in df2.Time2]
    
        shotTypeDists = [parseShotTypeDistancePlayer(s) for s in df2.Description]
        fgatypes = [s[0] for s in shotTypeDists]
        shotdistances = [s[1] for s in shotTypeDists]
        players = [s[2] for s in shotTypeDists]

        # add back in the new calculated variables as columns in the dataframe
        df2["shottype"] =  fgatypes
        df2["distance"] = shotdistances
        df2["shooter"] = players
`

So epochTime() and parseShotTypeDistancePlayers() are functions which we can talk about later, but for now, it's separated code that deals with the specific logic for those fields. Just following good practice to keep code simpler. And, again, basically the logic here is "do a calculation," "assign it to a local variable," and then "add it back into the Dataframe." (Note: some of this code could be simpler, and condensed on lines, but this was easier and simpler to test and troubleshoot.)

Next up, a little more data cleaning, and then packing it up:
    
`        
        
        df2 = df2[df2["distance"] < 40] # approx 2-3% of a dataset
        
        # done with basic shot analysis
        # collect per-team datasets into one big dataset of all teams
        
        bigdf = bigdf.append(df2)`

So again here, we filtered out shots with distance over 40 feet. 

Last up, we append our per-team dataframe to our big collecting dataframe called "bigdf."  

And those are the basic steps for reading in data with Pandas. 

--- 

Now let's talk about some local logic that we separated out to our helper functions. 
.... 

(add more example code here....)

