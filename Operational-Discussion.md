quick overview of what it does:

Set of 3 Queues that timers are set up to pop off an item and process it.  

Main Queues are:

* PoloQueue -- Rate limited to not exceed 6 requests per sec.
* CommandQueue -- Process Polo results que.
* Live Feed Queue -- Process the Live Push notifications.

Polo API Keys are stored in the users AppData folder and are password defined AES generated encrypted.

App maintains a Dictionary of appMarket objects for each market returned by Marketsummary call or Live Push notification.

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
