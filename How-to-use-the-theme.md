## Browser Compatibility

### Support

The theme supports the last two versions of modern browsers. Supported browsers:

* Chrome
* Firefox
* Safari
* Microsoft Edge

### Compatibility

The theme also can work on older browsers.

* Chrome: v29+
* Firefox: v28+
* Safari: v9+
* Microsoft Edge: v79+
* No IE(Internet Explorer)

## Dark mode

You only need to check whether the `<html>` tag has a `is-dark-mode` CSS class to know the theme is in dark mode or not.

When the visitor clicks the dark mode icon or the web browser switches to the dark mode automatically, the theme will set the `is-dark-mode` CSS class to the `<html>` tag.

## Logo

The theme follows the steps below to find the log:

* Try to use the logo you uploaded via Ghost Admin -> SETTINGS(Left sidebar of Ghost Admin) -> General -> Publication identity -> Publication logo;
* If no uploaded logo, try to use the file `logo.hbs` in the *partials* directory. It must be a SVG logo. You need to copy the logo file to the *partials* directory, and rename it to `logo.hbs`;
* No image logo, to create a text logo using your website name.

The SVG logo has a `logo` CSS class. The text logo has a `text-logo` CSS class. You can use them to change the color of the logo.

You could use the CSS variable `--logo-height` to adjust the default image logo height.

You could style the logo in the global *Code injection*(Site Header) of Ghost Admin, no need to modify the source code.

If you want to convert text to SVG, there is a tool called [text-to-svg](https://github.com/shrhdk/text-to-svg).

## Subscription

Go to Ghost Admin -> SETTINGS(Left sidebar of Ghost Admin) -> Labs -> Members (BETA), then turn on **Enable members**. The theme will show the subscription form in the website footer.

Check for more details [here](https://ghost.org/faq/mailgun-newsletters/).

## Post Comments

The theme supports [Cove](https://cove.chat/) and [Disqus](https://disqus.com/). 

### Cove

Any website visitor can see the post comments, but only subscribers are able to leave comments.

The theme enabled *Cove* by default. The *Cove* account has a 14 day free trial.

Please follow the Ghost tutorial: [Cove Comments + Ghost](https://ghost.org/integrations/cove-comments/). You only need to do step 1, step 2, step 3.

When you finished the three steps, you should have a site ID that *Cove* created. Replace the following **Your Cove site ID** with your site ID, then copy the code snippet to the global *Code injection*(Site Header) of Ghost Admin.

```html
<script>
    var covePublication = 'Your Cove site ID';
</script>
```

### Disqus

Anyone is able to leave comments. To enable it:

* To find `disqus_shortname` in the file `partials/disqus.hbs`, then enter your website name that you created in *Disqus*;
* In the file `partials/comments.hbs`, uncomment the `disqus` line and comment the `cove` line.

## Social Icons

Go to Ghost Admin -> SETTINGS(Left sidebar of Ghost Admin) -> Design -> Secondary Navigation. Then create a new item, the label must be one of them:

* codepen
* dev.to
* dribbble
* facebook
* github
* instagram
* linkedin
* mastodon
* medium
* pinterest
* stack overflow
* twitter
* vimeo
* youtube

## Single Author

If the author is only you, you might not want the author page to list your posts simply. You could write a *Ghost page* to do more, then use **Ghost Template Routes** to bind your author URL to the page.

Go to Ghost Admin -> SETTINGS(Left sidebar of Ghost Admin) -> Labs -> Beta features -> Routes, then click **Download current routes.yaml**. In the file `routes.yaml`, add the following to the **routes** section:

```yaml
routes:
  /author/<The Author URL slug>/:
    template: single-author
    data: page.<The Ghost page URL slug>
```
Then upload the new `routes.yaml`.

## Authors Page

Don't like posts, the authors web page doesn't have predefined template file to use, to implement the feature, need some tricks.

* Go to Ghost Admin -> MANAGE(Left sidebar of Ghost Admin) ->Pages,  then create a new page, make sure the URL slug is **team**. Input a page title, such as "Team", then save the page.
* Go to Ghost Admin -> SETTINGS(Left sidebar of Ghost Admin) -> Design -> Navigation. Then create a new menu item, The label doesn't have to be **Team**, you can use *Authors*, or whatever you like. Make sure the URL is correct, the URL slug is **team**.

## Syntax Highlighting

Configuring Prism, then use it to highlight code blocks.

If you only want to highlight a few posts, you can set it individually: 

* Copy the following code to the post *Code injection*(Post header) of Ghost Admin:

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/prism/1.21.0/themes/prism-tomorrow.min.css"/>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/prism/1.21.0/plugins/line-numbers/prism-line-numbers.min.css"/>
```

* Copy the following code to the post *Code injection*(Post footer) of Ghost Admin:

```html
<script>
  window.addEventListener('DOMContentLoaded', (event) => {
    document.querySelectorAll('pre[class*=language-]').forEach(function (node) {
      node.classList.add('line-numbers');
    });
    Prism.highlightAll();
  });
</script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.21.0/components/prism-core.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.21.0/plugins/autoloader/prism-autoloader.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/prism/1.21.0/plugins/line-numbers/prism-line-numbers.min.js"></script>
```

If you want to highlight most of your posts, you can set it only once:

* Find `prism-css`, or `prism-js` in the file `post.hbs`;
* Uncomment the part.

## Search

The theme integrated a built-in local search, site search of DuckDuckGo, Google, Bing, the search service of Site Search 360. The search config file is `partials/search.hbs`.

### Enable the local search

* Go to Ghost Admin -> SETTINGS(Left sidebar of Ghost Admin) ->Integrations -> Custom integrations;
* Click **Add custom integration**;
* Name the new integration **Local Search** or whatever you like. We only need the **Content API Key**;
* Replace the following **Your content API key**, then copy the code snippet to the global *Code injection*(Site Header) of Ghost Admin.

```html
<script>
    var searchContentAPIKey = 'Your content API key';
</script>
```

### Disable the local search

* Remove the code snippet added by **Enable the local search**;
* In `default.hbs`, find `local-search-modal`, comment the line;
* In `partials/search.hbs`, find `local-search`, comment the line.

### Site Search

To use site search of public search engines:

* To disable the local search;
* In `partials/search.hbs`, uncomment the `duckduckgo`, or `google`, or `bing` line.

### Site Search 360

I assume you already have a *Site Search 360* account. To enable *Site Search 360*:

* To disable the local search;
* In `partials/search.hbs`, uncomment the `sitesearch360` line;
* In `partials/sitesearch360`, find `siteId`, then enter your website id of *Site Search 360*.

## Colors

The colors are used by the theme:

```css
:root {
  --c-black: 31, 31, 31;
  --c-grey: 69, 65, 64;
  --c-grey-light: 238, 238, 238;
  --c-white: 246, 246, 246;
  --c-violet: 155, 77, 202;
  --c-blue: 28, 84, 245;
  --c-red: 183, 28, 28;
  --c-green: 51, 105, 30;
  --c-orange: 162, 65, 0;
  --c-pre: #ccc;
  --c-pre-background: #2d2d2d;
  --c-primary: var(--c-violet)
}
```

The colors like `--c-black` are  RGB colors.  Must use RGB values to replace them.

The colors like `--c-pre` are hexadecimal colors. Must use hexadecimal values to replace them.

The colors like `--c-primary`, you can replace them with RGB colors or refer them to other RGB colors. `--c-primary` is the primary color of the website.

## Fonts

The default font is [Inter](https://rsms.me/inter/). You can locate it in the directory `assets/fonts/inter`.

Find `inter.css` in `default.hbs`, then uncomment the line. The theme will use the system fonts.

The theme uses three CSS variables, `--ui-fonts`, `--title-fonts`, `--text-fonts` to control the fonts. The author bio(biography), post excerpts, post content use `--text-fonts`. The post titles use `--title-fonts`. Other places use `--ui-fonts`.

You could adjust the three CSS variables in the global *Code injection*(Site Header) of Ghost Admin.
