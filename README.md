# very-lean-dev

Vibe coded prototypes without a backend for Silverstripe CMS admin interface.

This particular prototype is just a random idea to fill in fields based on page content using a simulated XHR request to an AI endpoint (there's no actual request, it's just a simulation).

## GitHub page

https://emteknetnz.github.io/very-lean-dev/

## Process

### Save a snapshot of Silverstripe CMS admin interface

1. Install the https://addons.mozilla.org/en-US/firefox/addon/single-file/ Firefox extension (or chrome)
2. Manage Extension > Preferences > Infobar > (untick) display an infobar when viewing a saved page
3. Use the extension to save a "all in one" html page of the Silverstripe CMS admin interface
4. Open your Downloads folder and copy the html file it generated and save as index.html if a new dir

### Vibe code prototype

Add a script tag into the saved html file like this:

```js
<script>
document.addEventListener('DOMContentLoaded', () => {
  // my script
};
</script>
```

Use a combination of manual JS coding to get you started to save some basic operations e.g. 

```js
    var updateTitle = (text) => {
        var titleField = document.querySelector('#Form_EditForm_Title');
        if (titleField) titleField.value = text;
    };
```

Once you have something crude, then add your script to Gemini web-chat canvas tool and vibe code the rest (I used it on the "thinking" setting which is probably Gemini Flash 3 with thinking on)

### Deployment

Host the index.html file on github pages or similar static hosting.
