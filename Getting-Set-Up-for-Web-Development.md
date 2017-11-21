The guide below is meant to show how you can get your computer set up for some web development work:

## Getting Started

To get started, you'll need to install the following dependencies on your development machine:
* [Google Chrome](https://www.google.com/chrome/browser/features.html)
* [Sublime Text](https://www.sublimetext.com/) on your development machine.
* [Python](https://www.python.org/)

Once those are installed, you'll want to create a simple html page into which you can write your JavaScript. To do so, create a file named `index.html` on your desktop and copy the following into that file:

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset='UTF-8'>
    <title>Hello JavaScript!</title>
  </head>
  <body>
    <div class='content'>
      <h1>Hello!</h1>
    </div>

    <script></script>
  </body>
</html>
```

This file above is an example of an HTML document. HTML is the language in which web pages are written. The `<script>` tags in HTML documents are used to include JavaScript on a page. In what follows below, we'll type all of our JavaScript between the opening `<script>` tag and the closing `</script>` tag.

## Starting a web server

Once you've saved your index.html file, we'll want to start a web server on your desktop. To do so, you'll need to open a terminal:

| Operating System | Command |
|---|---|
| OSX | type COMMAND+SPACE_BAR, type <i>terminal</i>, and hit ENTER |
| Windows | go to Programs/Apps -> Anaconda3 -> Anaconda Prompt |

After starting your terminal, we'll need to change directories to your desktop:

| Operating System | Command |
|---|---|
| OSX | `cd ~/Desktop`  |
| Windows | `cd C:\Users\YOUR_USERNAME\Desktop` |

Once your terminal is on your desktop, you can start a local webserver by running:

| Python Version | Command |
|---|---|
| 2.7 | python -m SimpleHTTPServer 7000 |
| 3.x | python -m http.server 7000 |

You can now open Chrome and navigate to `localhost:7000`, which should display a friendly greeting:

![Server running](./images/server-running.png)

If you don't see this greeting, let us know so we can help you!

## Chrome's Developer Tools

After starting Chrome you'll want to open the <b>Chrome developer tools</b>. On OSX, you can access the developer tools by going to `View -> Developer -> Developer Tools`. On Windows, you can click the `three dots in the upper right hand corner -> More Tools -> Developer Tools`.

Once the developer tools are open, click the three dots at the top of the developer tools toolbar, and click `Show console drawer` so you can see your console (we'll discuss this below). Once this is done, the developer tools should look something like this:

![Chrome dev tools](./images/chrome-dev-tools.png)

We'll discuss the different aspects of the dev tools during the session. For now, let's leave the dev tools open so we can investigate different aspects of the webpage in which we'll type our JavaScript.
