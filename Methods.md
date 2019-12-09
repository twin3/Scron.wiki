Find below the collection of methods that the Scron library currently provides. These functions can be utilised through your application however you wish, we've tested through regular website usage, NextJS website use and React Native application use and in all cases we experienced great results! (But we would say that - try it for yourself!).
  
### update(formatString)
The update function simply allows you to re-define the Scron format string again without having to re-initialise the object itself. I don't really know the speed benefits compared to initialising an object, but I would imagine its maybe slightly faster (not that you'd notice). The code that is run on both update() and new() is the same.
```
const s = new Scron("0 0 30 9 * * 1");
s.update("0 0 0 * * * 1 01042018 *");
```
  
### toString()
The toString method is provided in order to regurgitate the format string back out in a user friendly and readable manner. It will produce a sentance that you can then display back to your users to allow them to easily see when their Scron will be run.
The toString() method will always first check a validation result that it triggered when you first initialised the object, if this has failed then this method will always return the error string produced by the validate() method.
```
const s = new Scron("0 0 30 9 * * 1");
console.log(s.toString());
// Example output: 
// "Runs every month on Mondays, on the 9th hour, on the 30th minute, at 0 seconds and at 0 milliseconds, for all eternity."
```
  
### validate()
Validate will do just that - validate your Scron. The regex took a few days to perfect and you can see why by scrolling down to the bottom of this page where I have very kindly included the Regex for external use. This function will output a true bool if everything looks good, otherwise it'll return an error string explaining whats going wrong and which parameters are at fault. The [INT] value within the error string next to each invalid parameter defines the index of the incorrect parameter - just to make life easier when trying to diagnose which has gone wrong. 
```
const s = new Scron("0 0 30 9 * * 1");
console.log(s.validate());
// Returns true
s = new Scron("* * /> * 54 * 7");
console.log(s.validate());
// Returns "Invalid Minutes[3], Day of Month[5] and Day of Week[7]."
```
  
### nextRun(fromDate?)
The nextRun() function will calculate the next run time based on the Scron format you have provided on initialise and the current date time (or the optional fromDate param if provided). This function will output a date type object in UTC format - do with it what you wish! 
```
const s = new Scron("0 0 30 9 * * 1");
const nr = s.nextRun()
console.log(nr ? nr.toUTCString() : "No Schedule Found");
// Example Output:
// Mon, 15 Apr 2019 09:30:00 GMT
```
If you want to calculate multiple dates in the future you can simply provide the result of the last nextRun() into a new nextRun()...
```
const s = new Scron("0 0 30 9 * * 1");
let nr = s.nextRun();
console.log(nr ? nr.toUTCString() : "No Schedule Found");
nr = s.nextRun(nr);
console.log(nr ? nr.toUTCString() : "No Schedule Found");
nr = s.nextRun(nr);
console.log(nr ? nr.toUTCString() : "No Schedule Found");
nr = s.nextRun(nr);
console.log(nr ? nr.toUTCString() : "No Schedule Found");
// Example Output:
// Mon, 15 Apr 2019 09:30:00 GMT
// Mon, 22 Apr 2019 09:30:00 GMT
// Mon, 29 Apr 2019 09:30:00 GMT
// Mon, 06 May 2019 09:30:00 GMT
```
  
### run({ callbackFunc({ state, run(), error?}), synchronous, startDate })
The run() function can be used after a Scron formula has been specified in order to run the scron live in the JS. Each time the Scron works out it must be run, it will fire off the callbackFunc specified in the parameters passing back the current state of the Scron, a callback function for use which sncronous is `true` and an error string which may or may not be there depending if an error occured.
- **callbackFunc** - Defines the function that will be called once a Scrons next run time is reached. The callbackFunc will return three possible parameters as follows:
  - **state** - This will be either `Running`, `Finished` or `Error`.
  - **run** - This will be `null` if the `synchronous` option is `false`, otherwise it will be a function that can be used to trigger the next run of the scron. If `synchronous` is `true` scron will call the callbackFunc() and wait for the run() function to be called before continuing with the next run.
  - **error** - This will only be available if an error has occured and will hold a user-friendly string value representing the issue.
- **synchronous** - This option must be either `true` or `false`. The default (if nothing is supplied) is for Scron to run asynchronously. If Scron is run Synchronously it will provide a run() function in the callbackFunc which must be run in order for the next scheduled time to be triggered, otherwise Scron will simply sit waiting. This is useful if you need to run a large amount of code and you want Scron to not trigger another run until you're finished processing. Running Asynchronously will cause Scron to fire the callback then instantly work out the next run, it won't wait until you've done whatever you need to do in your callback. The Async option is useful if you're not looking to run a huge amount of code and don't want to risk missing a schedule hit.
- **startDate** - This will allow you to start the Scron running but not actually begin processing until a particular date and time. This field should be a Javascript Date object or a ticks value.
  
Example for the run() function:
```

// Create a Scron that will run (as output using the Scron.ToString() function:) "Runs from Sunday 1st December 2019 on the 23rd hour, on the 42nd and 43rd minute, every second, until the end of time."
const scron = new Scron("0 * 42-43 23 * * * 01122019");

// Setup the run callback function which will begin our process.
scron.run({
    callback:({ state, run, error }) => {
        switch(state){
            case scron.RunStates.Error:
                
                // Errored
                console.log("Run into an error - had to stop");
                error && console.log(error);
                break;

            case scron.RunStates.Finished:

                // Finished running this Scron
                console.log("No more run times are available with this scron. If you need it to run forever try not specifying an end date or max run amount!");
                break;

            default:
                
                // Otherwise we'll be running (Scron.RunStates.Running)
                console.log(">> This is where our run code would go...", `Time is: ${Scron.toDateFormat(new Date(), "dddd dd MMMM yyyy HH:mm:ss:fff")}`);
                    
                // When we're done - we can recall the run process. Depending how long we take in this function
                // and depending on how our Scron is setup we may skip a run or 2 if we're running syncronously
                // (if we're running asynchronously then the run() will be null so won't be called)
                !!run && run();
                

        }
    },
    synchronous:false, // <- We're running Asynchronously in this example
    startDate:new Date().getTime()+30000 // <- Start 30 seconds from now
})
```
  
### toDateFormat(dateObj, formatString)
Static function to return a nicely formatted date string based on the date object passed through and the format style you provide. As a formatString example, you could provide "dddd MM yyyy HH:mm:ss" to format the dateObj date into a string like: "Monday 01 2019 23:14:56". The following lists all available format string options:
- **dddd**  - Full day string, example "Monday"
- **ddd**   - Short day string, example "Mon"
- **dd**    - Two digit date, example 14, 03 or 23
- **d**     - Date without padding, example 14, 3 or 23
- **MMMM**  - Full month string, example "March"
- **MMM**   - Short month string, example "Mar"
- **MM**    - Two digit month number, example 03, 08 or 11
- **M**     - Month number without padding, example 3, 8 or 11
- **yyyy**  - Full year, example 2019
- **yyy**   - Three digit year, example 019
- **yy**    - Two digit year, example 19
- **y**     - Single digit year, example 9
- **HH**    - Two digit 24 hours hour, example 04, 13 or 24
- **H**     - 24 hour without padding, example 4, 13 or 24
- **hh**    - Two digit 12 hours hour, example 04, 01 or 12
- **h**     - 12 hour without padding, example 4, 1 or 12
- **mm**    - Minute with padding, example 04, 23, 59
- **m**     - Minute without padding, example 4, 23 or 59
- **ss**    - Second with padding, example 07, 34, 55
- **s**     - Second without padding, example 7, 34, 55
- **fff**   - Three digit padded milliseconds, example 009, 098 or 349
- **ff**    - Minimum of 2 digit padded milliseconds, example 09, 98 or 349
- **f**     - Milliseconds with no padding, example 9, 98 or 349
- **^**     - Use after an integer value to nth it, example 9th, 23rd
  
To use:
```
Scron.toDateFormat(testDate1, "dd^ MMMM yy");
```
