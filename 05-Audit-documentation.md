# Analysis and comparison of ToDo web app with competitor web app

Google's lighthouse audit was used for my analysis and comparison of the ToDo web app and a competitor ToDo web app.

The competitor web app can be viewed at the following URL: http://todolistme.net/

## ToDo web app analysis results

### Overview

The Todo web app is a browser-based web application and is not connected to a backend database.

![](https://github.com/F-Gholami/Todo-App/blob/master/images/todo-audit-result1.png)

The lighthouse audit overview scores positively in the areas of **Performance** and **Best Practices**. There are however quite a few improvements that can be made to the ToDo web app in the areas of **Accessibility**, **SEO**, and **PWA**(progressive web app).


![](https://github.com/F-Gholami/Todo-App/blob/master/images/todo-app-performance.png)

Performance scores are excellent, with no areas in need of improvement. This is due to the ToDo app not needing to load any large scripts or image files.


![](https://github.com/F-Gholami/Todo-App/blob/master/images/todo-app-accessebility.png)

Accessibility should be improved for users with limited vision and for screen readers. These issues can be resolved by increasing the colour contrast on the page, and by increasing the font size of the small text at the bottom of the page. Aria roles should also be included in order to allow screen readers to navigate through the site in a logical and user-friendly order. Reference should be made to WCAG accessibility standards when developing online applications.

![](https://github.com/F-Gholami/Todo-App/blob/master/images/todo-app-bestpractices.png)

There was one error recorded in the console with regard to a javascript file not being found. This particular error is negligible as the file in question is used for the jasmine test environment, which is separate from the running of the ToDo app. This error may be mitigated by removing the link to the file in the index.html file.

![](https://github.com/F-Gholami/Todo-App/blob/master/images/todo-app-SEO.png)

In order to amend the SEO issues, the site should include a meta tag stating the viewport dimensions. Font sizes should also be adjusted to fit with W3C web standards.

![](https://github.com/F-Gholami/Todo-App/blob/master/images/todo-app-PWB.png)

In order to enhance the ToDo web application with progressive features, the following adjustments should be made:

* Include a service worker (to store content for offline viewing)
* Include a manifest.JSON file (to store information about launching the web app from a mobile phone home screen icon)
* Include a meta tag in the index.html file referring to the theme color.
* Include a viewport meta tag in the index.html file.
* Use of indexDB.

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

### Comparison

..............

