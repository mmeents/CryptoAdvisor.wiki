quick overview of what it is:

Set of 3 Queues that timers are set up to pop off an item and process it.  

Main Queues are:

* Polo Queue -- A Queue of command objects each representing a call against Poloniex API. The Queue is rate limited to not exceed 6 requests per sec.  Processing of the results of the calls queues up in the next queue.
* Command Queue -- A Queue of commands to execute.  For most Polo Queue object the processing of the results queue up and get processed within the Command tic.  
* Live Feed Queue -- Process the Live Push notifications.  Live notifications come at any time and do not wait for your pc to process them.  So results from the live feed are inserted into the Live Feed Queue as soon as they arrive and control is passed back asap. 

Polo API Keys are stored in the users AppData folder and are password defined AES generated encrypted.

App maintains a Dictionary of AppMarket objects for each market returned by Market Summary call or Live Push notification.

Main screen is rank order listing of hottest market. Bottom is the selected markets.  Green bar is the balance.

Clicking the green bar closes the market view.

Clicking the bottom market opens the market view for the market or switches from another market.


All commands running from PoloQueue save to LastObject within appMarket above for processing during a CommandQueue tick.   

Live when it's working also save's the ticks to the Dictionary 

Main Timers

* Draw Timer, draws everything on every tick.
* Polo and Command timers for execution of items off the queue.
* Feed Timer that process the Live Market Summary Details coming off the live feed.
* TimeTimer for algo trading and variable recalculating. 

Needs work but it's a start.  

Matt
