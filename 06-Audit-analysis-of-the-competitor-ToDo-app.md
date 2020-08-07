## Competitor ToDo web app analysis results

The competitor is a feature-rich todo web application that runs in the browser and is supported by a database that allows for data persistence.

### Overview

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-audit-result1.png)

The lighthouse audit performed on the competitor web app revealed relatively low scores across all checks.

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-performance.png)

The performance score showed a particularly long time to interact. This result is a bit concerning, as the entire premise of the application is based on user interaction. The web app loads advertisements in iframes. This isn't the best practice. It creates extra calls to the server which slow page loading times. This could be mitigated by lazy loading the iframes or choosing an alternative method to display adds.

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-accessibility.png)

Accessibility........

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-bestpractices.png)

Best Practices..............

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-SEO.png)

SEO..........

![](https://github.com/F-Gholami/Todo-App/blob/master/images/competitor-todo-app-PWA.png)

PWA............