Although the competitor ToDo app has more features with respect to the ToDo app, yet it is performing very badly. 

* The main reason that causes this is that they use a lot of external libraries. 
* Another reason that makes the competitor app take more time to load is because of many different script files that it has which mostly are showing ads. 
* The competitor web app is slow to load, but it allows for data persistence across multiple devices. 
* It also offers a mobile version of the application that can be downloaded to a mobile device's home screen and launched from there. 
* Lots of initiators are coming from external services and script files are mostly showing ads which is not a good practice.

The ToDo web application is fast to load and simple to use.
* It does not use external libraries. 
* It doesn't persist data beyond the current browser session. This issue could be addressed by hooking the app up to a database on the backend. Alternatively, we could persist data using a service worker script. This way the data could be persisted between sessions and the application could be used offline. once the user reconnects to the internet, indexedDB could be used to update the database in the background.
* All script files have written within the page and coming from the related index file.


 
If I were to develop those features into my app 

          opportunities to improve my app                       opportunities to improve the competitor app

then add another part saying that if this and this feature were to be returned in my app, these are the things that we need to take under consideration:

one main reason that the competitor is is performing badly ( you see bad performance result) is because they use a lot of external libraries.

========== you should compare each part that you've already mentioned in separated analysis and bring it here as comparison===========
for ex. one reason that the competitor app takes more time to load is because of many different script files that it has that mostly are showing ads but in our app, it is not like that at all..... script files in our app are coming from the related index.html(it's all written within the page) file while lots of initiators for the competitor app are coming from external service.

datas from the bottom of each page of apps you can put as comparitive datas in a table

competitor:
289 requests
3.5 MB transferred
9.6 MB resources
Finish: 7.3 hrs
DOMContentLoaded: 6.6 hrs
Load: 6.6 hrs

our app:
12 requests
22.6 kB transferred
52.4 kB resources
Finish: 732 ms
DOMContentLoaded: 711 ms
Load: 711 ms


compare tow apps in terms of time and size as well




Comparison............

|                    | ToDo app       | Competitor ToDo app  |
| :---               |     :---:      |        :---:         |
| Well-performed     | **Yes**        | No                   |
| Feature-rich       | No             | **Yes**                  |
| Data persistence   | No             | **Yes**                  |
| Use of external libraries | **No**             | Yes           |


