The following are a collection of examples showing how you can achieve certain timings with Scron. If you believe you have an advanced example which could help someone else please help by adding it into the collection.
  
**Run every second forever**  
`0`  
  
**Run every minute forever**   
`0 0`  
  
**Run every hour forever**  
`0 0 0`  
  
**Run once a minute at 10 seconds past**  
`0 10`  
  
**Run every Monday at midnight starting on April 1st 2018 and never ending**  
`0 0 0 0 * * 1 01042018 *`  
  
**Run on the first Tuesday of each month at midnight**  
`0 0 0 0 1-7 * 2 * *`  
  
**Run on the last Friday of every other month (feb, apr, jun, aug, oct, dec) starting on the 1st January 2018**  
`0 0 0 * * */2 5L 01012018 *`  
  
**Run at 9:30am every Monday**  
`0 0 30 9 * * 1`  
  
**Run on the last Wednesday of June, July and October at 10am**  
`0 0 0 10 * 6,7,10 3L`  
  
**Runs on the last day of August and December at 12am**  
`0 0 0 12 L 8,12`  
  