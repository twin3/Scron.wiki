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
