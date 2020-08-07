## Competitor ToDo web app analysis results

The competitor is a feature-rich todo web application that runs in the browser and is supported by a database that allows for data persistence.


### Overview

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-audit-result1.png)

The lighthouse audit performed on the competitor web app revealed relatively low scores across all checks.
***

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-performance.png)

The performance score showed a particularly long time to interact. This result is a bit concerning, as the entire premise of the application is based on user interaction. The web app loads advertisements in iframes. This isn't the best practice. It creates extra calls to the server which slow page loading times. This could be mitigated by lazy loading the iframes or choosing an alternative method to display adds.


***

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-accessibility.png)

Accessibility issues on this web app include contrast ratio issues. This causes problems for people with impaired vision and should be addressed in the initial design of the web app. The iframes used aren't correctly marked.


***

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-bestpractices.png)

* The web app doesn't use https as it's transfer protocol. This means the web app is vulnerable to man in the middle attacks, whereby hackers can easily intercept data moving between the user's browser and the web app's server.

* Javascript libraries with known vulnerabilities are used.

Overall, the web app isn't particularly secure and needs to implement best security practices.

***

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-SEO.png)

There's a missing viewport meta tag which dramatically decreases SEO.


***

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-PWA.png)

The following points should be addressed in order for the web app to pass a PWA audit:

Implement HTTPS

* Use a service worker script
* include a manifest.JSON file
* Include a theme color meta tag
* Resize content to fit the window size (currently misconfigured)
* Include a viewport meta tag
