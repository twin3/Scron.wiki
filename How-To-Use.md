
Hi and welcome to the how to use guide. This guide is aimed toward the users of Scron rather than the developers integrating it into their projects, in any case we hope the below will help you understand Scron a little better!
  

## So what is Scron?
Scron is a code library focused on trying to make scheduling easier, focusing primarily on run time calculating. Basically you tell it when you'd like a schedule to run using a string formula and it interprets that and outputs when the schedule should next-run based on the current time.
  

>If you're interesting in more of the nitty-gritty coder bits feel free to dive into the rest of the wiki or take a gander at the code itself - it's completely open source and we welcome people to help us maintain and improve!
  

## Examples
We understand some people learn by doing over reading, if you're one of those people then please jump over to the [Examples](https://github.com/twin3/Scron/wiki/Examples) page where you'll find a host of example Scron formulas.
  
  
## Writing a formula
If you've ever used Cron on a unix system then the following will be a breeze, if not, don't panic - it's still just as easy to pick up. The formula is made up of a collection of values, each of which descibe a certain time metric (seconds, hours, day of the month etc), with each value being seperated by a space.

If we focus purely on milliseconds for a moment, I can use `14` to indicate to run on every 14th millisecond, likewise I can say `14-23` in order to run on every 14th, 15th, 16th, 17th, 18th, 19th, 20th, 21st, 22nd and 23rd millisecond. I can use `*` to tell Scron to run every millisecond, or I can specify a collection of values using the comma character such as `2-5,8,100,101` in order to run on every 2nd, 3rd, 4th, 5th, 8th, 100th and 101st millisecond.

The above rules can mostly be applied to each time metric within their individual bounderies, for instance I can't specify the 101st minute as there isn't one, but I can specify the 59th.

The format will use the following (not-interchangeable) layout:
```
# ┌─────────── millisecond (0 - 999)
# │ ┌───────────── seconds (0 - 59)
# │ │ ┌─────────────── minute (0 - 59)
# │ │ │ ┌───────────────── hour (0 - 23)
# │ │ │ │ ┌─────────────────── day of the month (1 - 31)
# │ │ │ │ │ ┌───────────────────── month (1 - 12 || January - December)
# │ │ │ │ │ │ ┌─────────────────────── day of the week (0 - 6 || Sunday - Saturday)
# │ │ │ │ │ │ │ ┌───────────────────────── start of schedule (ddmmyyyy)
# │ │ │ │ │ │ │ │ ┌─────────────────────────── end of schedule / max runs (ddmmyyyy | 1-1000000)
# │ │ │ │ │ │ │ │ │
# * * * * * * * * *
```
  
So for instance I could write `0 0 0 * * * * * *` as my Scron formula in order to run a schedule once every hour at midnight for all eternity. Kinda make sense?  
Breaking it down a little further - What I'm saying with this formula is to run when the millisecond lands on 0 **AND** when the second lands on 0 **AND** when the minute lands on 0, the _*_ character then tells us that hour, day of the month, month etc can be anything. Because we know there is only every 1 moment every hour where the minute is 0 we can understand that it will run once every hour.
  
## Value Types
The following are the values you will be able to use within your formula, if it isnt listed than you can't use it. I believe we have most possibilities covered though! Not all of the below are available for each time metric, read on and you'll find out.
  
#### Integers (0-9)
Integer values are the most commonly used character within a Scron. You will use numeric values to describe the time of day or week numbers or start dates, as and where necessary.
  
#### Asterisk (*) 
The asterisk (*) character is used to describe a "every of this metric that are allowed within the constraints of the other metrics" - so if we * the minute metric it will attempt to produce a schedule that runs regardless of what the minute is, if we specify an hour though, lets say 15, then the minutes will be constrained to only when the hour is 15.
  
#### Comma (,)
Used to provide multiple values, for instance if you want to run a schedule at 5, 20 and 35 minutes past an hour you could supply `5,20,35` for the minute parameter.
  
#### Hyphen (-)
Used to provide a range, for instance if you wanted to only run on the first 3 months of the year you could supply `1-3` to the month parameter.
  
#### L
The letter L is used to indicate the 'last of'. This can **only** be applied to either:
- **'day of the month'** Where it will act as the last day in the month, or
- **'day of the week'** Where it can be supplied alongside a day for acting as 'the last X day in the month'. For instance; `5L` for day of the week will specify the last friday of the month.
  
#### Forward Slash (/)
Forward slash can be combined with ranges to specify step values. For example, `*/5` in the minutes field indicates every 5 minutes. Note that not every numerical value is accepted for each metric, the value specified must be evenly divisibly to the metrics max value; for minutes and seconds that's /2, /3, /4, /5, /6, /10, /12, /15, /20 and /30 because 60 is evenly divisible by those numbers; for hours, it's /2, /3, /4, /6, /8 and /12.
  
  
## Allowed Metric Values
Now you have a basic understanding as to the different value types available, we'll now go over what types each individual metric will allow. Each metric (minute, hour, day of week etc) has different limitations, for instance when specifying an Hour value you're limited to integers between 0 and 23, however for minutes you can go from 0 to 59.
  
#### Milliseconds
Milliseconds must be:
- A single integer within the range of 0-999.
- A * to indicate 'every millisecond'.
- A specific range, eg: `13-400` to indicate all milliseconds within (and including) the given range.
- Any collection of the above using a comma (,) character to seperate.
  
#### Seconds
Seconds must be:
- A single integer within the range of 0-59.
- A * to indicate 'every second'.
- A specific range, eg: `10-15` to indicate all seconds within (and including) the given range.
- Any collection of the above using a comma (,) character to seperate.
  
#### Minutes
Minutes must be:
- A single integer within the range of 0-59.
- A * to indicate 'every minute'.
- A specific range, eg: `0-20` to indicate all minutes within (and including) the given range.
- Any collection of the above using a comma (,) character to seperate.
  
#### Hour
Hours are expressed in 24 hour format where 0 is midnight (the beginning of a new day) and 23 is 11pm. Hours must be:
- A single integer within the range of 0-23.
- A * to indicate 'every hour'.
- A specific range, eg: `4-8` to indicate all hours within (and including) the given range.
- Any collection of the above using a comma (,) character to seperate.
  
#### Day of the Month
Some days of the month will not work for certain months, for instance if you set 31 for all months then some months will be skipped due to them not having a 31st date. Day of month must be:
- A single integer within the range of 1-31.
- A * to indicate 'every day of the month'.
- A specific range, eg: `2-15` to indicate all days within (and including) the given range.
- An "L" to indicate the Last day of the month
- A collection of the above using a comma (,) character to seperate.
  
#### Month
Months are expressed using integers, where 1 is January and 12 is December or a string month value. Months must be:
- A single integer within the range of 1-12.
- A case-insensitive string of: January | February | March | April | May | June | July | August | September | October | November | December.
- A case-insensitive string of: Jan | Feb | Mar | Apr | May | Jun | July | Aug | Sep | Oct | Nov | Dec.
- A * to indicate every month.
- A specified range of months, eg: `3-7` to describe months: March, April, May, June and July.
- A collection of the above using a comma (,) character to seperate.
  
#### Day of the Week
Days of the week are expressed using integers where 0 indicates a Sunday, 1 is Monday, 2 is Tuesday, through to 6 being Saturday, or a string day value. The Day of the week must be:
- A single integer within the range of 0-6.
- A case-insensitive string of: Sunday | Monday | Tuesday | Wednesday | Thursday | Friday | Saturday.
- A case-insensitive string of: Sun | Mon | Tue | Wed | Thu | Fri | Sat | Sun.
- A * to indicate every day of the week.
- A specified range of days, eg: `3-6`.
- An integer or string (listed above) with an appended (with no space) "L" to indicate the last of this day within the month, for instance `4L` would express the last Thursday of the month, and `SunL` would express the last Sunday of the month.
- A collection of the above using a comma (,) character to seperate.
  
#### Start/End Date
Both dates if specified must be 8 characters in length within the format of `ddmmyyyy` where **dd** indicates the date (dates less than 10 must be padded with a 0, example: 04), **mm** indicates the month (01 being January, 12 being December), and **yyyy** being a full year (example; 2019). The only other value accepted in the start/end date parameters are * to indicate 'every' start/end date - meaning it will start immediately and never end. If no start/end date are provided it will also be assumed to start immediately and never end. End date MUST be after the start date.
  
#### End Date/ Max Run
The End Date parameter can also double as a Max Run value, this will allow your schedule to be ran X amount of time before cancelling. This value must be an integer value between 1 and 1000000 and should be used in place of the End Date - both values are not allowed. Using the Max Run value **requires** a Start Date to be provided, without a start date the formula will not be accepted.
  
  
## Break Down
Now you're likely a master of Scron, lets take a look at an example formula and break it down to explain what it's actually doing:
  
`0 0 0 0 * * 1 01042018 *`
  
Lets start by understanding what each metric is being described as:
- Milliseconds are at 0
- Seconds are at 0
- Minutes are at 0
- Hours are at 0
- Day of the month are set to every
- Months are set to every
- Day of the week is 1 (so Monday)
- Start date is 01042018 (so April 1st 2018)
- End date is never ending
  
From the above we can say that the schedule will start on April 1st 2018, it will run when milliseconds, seconds, minutes and hours all hit 0, which basically means it will run once a day at midnight, it won't care about the date or the month but it is constrained to only run on Mondays.
  
So after that, we can determine that the above Scron formula is set to run every Monday at midnight (so first thing in the morning just as Monday begins) starting on April 1st 2018 and continuing for the foreseeable future.
  
  
## What now?
Now you've read through the above its likely time you start trying to write your Scron formula! If the outcome you're looking for is fairly basic then you'll likely find a pre-made example over on the [Examples](https://github.com/twin3/Scron/wiki/Examples) page, if not it's still a good idea to jump over there to get a better idea of what can be achieved using Scron.
  
  
## Hints and Tips
  
#### Missing out the tail end
Because each metric is always presumed to be *, if your formula ends with a collection of * you can actually just miss those trailing * off! For example if you've got a Scron formula that looks like this: `0 0 0 * * * * * *`, you can write it like `0 0 0` and it'll achieve the same thing! 
  
#### Pinpoint precision
Whilst Scron can be used to create a millisecond precise schedule; we don't actually recommend you do that for Javascript! Consider the length of time it would take to actually carry out your scheduled task, chances are it'll take more than a few milliseconds! We would strongly recommend you don't schedule anything closer than 5 seconds apart to avoid disapointment. As computers grow in speed however its easy to see that millisecond precision isn't far off!
  