# Templates
Skedge no longer uses separately maintained pages. Instead, it utilizes WordPress's paging system. There are a a few different components that come together here, but using WordPress will ultimately make things easier to manage.

## Adding a Page

Pages can be added to the site via the 'Pages' tab. Pages should have a title that accurately describe the path of the page. For example, a page that will allow the user to submit a voice form would have the title 'skedge-user-voiceform' because it exists on the url `/skedge/user/voiceform/`. The title wont actually be displayed on the page, so don't worry about that right now. 

## Adding a Template

Now that the base page has been created, it needs a template to go with it. Templates allow you to modify the content on a WordPress page with complete control over it's look and function. In your template, you will have access to a wide selection of WordPress functions to load different components of the page, such as footers, headers, and sidebars.  

To create a template, you will need FTP access to the server. Template files can be added to the `Creative Disturbance` theme directory within the `wp-content` folder. Theme files can be placed anywhere in this folder, but for the sake of organization they have been divided into several sub-directories depending on their function. 

The templates for Skedge are saved in `skedge-templates`. To create a new template, add a new PHP file with the same filename as the title of the page you are creating. Note that for Skedge, each template is used by exactly one page. In other cases, such as a podcast or channel page, one template can be used on multiple pages.

Once you have created your new PHP file, add the following lines at the start: 
```
<?php
    /* Template Name: your-template-name */
?>
```

You will now be able to select your new template from the Template dropdown menu on the WordPress page edit screen. Creating actual content of the template is entirely up to you. There is loads of great documentation on the different functions supplied by WordPress to help make development easier for you, and I highly recommend looking into them.

## Page Logic

With the new API, comes a change in how page logic is handled. Pages no longer have a specific API file. Instead, all of the logic done for the page is done in a PHP block at the top of the page. The API still offers classes to make the logic much cleaner, but will not contain one line methods for any specific page. The reason for this is to prevent class methods from getting too specific and losing versatility. 