So you want to integrate Scron into your application or website - awesome!
  
This is a fairly simple process, currently the lib isnt available through npm so I'm afraid no npm install command will currently work, we might look into doing this later but we can't see a reason to do this right now - perhaps when we begin introducing versioning but the lib is still in infancy.
  
_Please don't import the file remotely from this Github! It will not work. The reason it won't work is because the Javascript file will be served with the wrong headers._
  
### Implementation
All you'll need to do is download the scron.min.js or scron.js file (the only reason we would suggest using the non minified file is if you're debugging or helping improve the library) and import it into your ES6 compatible application/website. Just like this...
```
import Scron from '../libs/scron.js';
const s = new Scron("0 0 0 * * */2 5L 01012018 *");

// Output a user-friendly description of the Scron
console.log(s.toString());

// Output the next run time (as a date)
console.log(s.nextRun());
```
  
### Problems
Should you experience any issues whilst using the library please raise a new [Github Issue](https://github.com/twin3/Scron/issues) and someone from here or over there will hopefully come to the rescue. Alternatively if you're interesting in helping out we would always encourage you to attempt to resolve the issue yourself and share your findings!