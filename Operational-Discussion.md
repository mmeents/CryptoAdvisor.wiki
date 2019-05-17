a quick overview of what it is:

XCore is a set of Background Worker objects that monitor all the queues and when Commands are found executes code for the command.  XCore is from CObject which descends from ConcurrentDictionary which was built to operate in the background threaded environment.    

API Keys are stored in the users AppData folder and are password defined AES encrypted.  The first time through if the file does not exist the app will prompt for the keys and a password to encrypt the keys.  2nd time it will prompt for the password to unlock the keys. 

Markets are hardcoded in a soft way.  Top of the Form1.cs file. They can be added to and removed from as needed.

Markets other than BTC may be more buggy than others.  

App maintains a Dictionary of CMarket objects for each market returned by Market Summary call or Live Push notification.

Clicking the Top closes the market view.

Clicking the market opens the market view for the market.

Needs work but it's a start x2.  

Matt
