## Overview

Testing is done using the [Selenium IDE](http://docs.seleniumhq.org/projects/ide/) and a basic testing suite of scripts defined in the [selenium-ide folder](https://github.com/hollyfeldl/my-httpd/tree/master/selenium-ide). The scripts are configured to run as if the site is hosted at 127.0.0.1 which would be the case when running the container locally. 

## Testing Process

1. Generate the container locally
2. run `docker run -it -p 80:80 -p 443:443 my-httpd:curtest`
3. launch the Selenium IDE in Firefox and run the `test_markrank_net_suite.html` suite


