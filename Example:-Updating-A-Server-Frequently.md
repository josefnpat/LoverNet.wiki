To ensure you are sending data to the server as quickly as possible, consider:

* How often are you sending LoverNet's payload. (configure with `:setClientTransmitRate()`)?
* How much data is being sent. (Consider [[updating non-vital data less frequently|https://github.com/josefnpat/LoverNet/wiki/Example%3A-Updating-A-Server-Infrequently]].)?
* How large are your function calls (e.g. a function named `p` will be smaller than a function named `getNewPlayerPositions`.)?
* Are you sending data that can be easily compressed by the SerDes (default Bitser)?
* How long does it take the server to process data? (Is there a timeout / validate to ensure that not too much information is processed. e.g., see: [[Example: Sending Latest Data To Server]]))

With these few things in mind, sending data can be very fast.