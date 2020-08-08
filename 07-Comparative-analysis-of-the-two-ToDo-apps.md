## Comparative analysis of the two ToDo apps with the competitor ToDo app

Although the competitor ToDo app has more features with respect to the ToDo app, its performance scores are lower than the ToDo apps'.

A full comparative analysis of the tow applications and their cons and prons are explained in the following table:

| ToDo app       | Competitor ToDo app  |
|     :---:      |        :---:          |
|Does not use external libraries|uses a lot of external libraries|
|All script files have written within the page and coming from the related index file|Lots of initiators are coming from external services and script files are mostly showing ads|
|Doesn't persist data beyond the current browser session*|Allows for data persistence across multiple devices| 
|Does not have a mobile version|Offers a mobile version of the application that can be downloaded to a mobile device|
|Low accessibility for disabled and screen readers|Low accessibility for disabled and screen readers|
|High score for Best Practices, only an error in the log section which is negligible|Low score for Best Practices, does not use http which creates insecurity with hackers|
|Adding a meta tag to increase the Serch Engin ranking|Adding a meta tag to increase the Serch Engin ranking|

*This issue could be addressed by hooking the app up to a database on the backend. Alternatively, we could persist data using a service worker script. This way the data could be persisted between sessions and the application could be used offline. once the user reconnects to the internet, indexedDB could be used to update the database in the background|Allows for data persistence across multiple devices



### Total time to load for each application

**Competitor ToDo app:**
92 requests,
1.2 MB transferred,
3.1 MB resources,
Finish: 2.07 s,
DOMContentLoaded: 1.20 s,
**Load: 1.80 s**

**ToDo app:**
12 requests,
22.5 kB transferred,
52.4 kB resources,
Finish: 361 ms,
DOMContentLoaded: 254 ms,
**Load: 254 ms**





