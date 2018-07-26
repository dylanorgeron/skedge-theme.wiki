# Changelog

What's new in this version of Skedge?

## Page and API refactor

Initially, all of the pages included in Skedge existed almost entirely outside of WordPress. The goal was to have a project that only tied into the WordPress user system, and to have everything else be written from scratch. Many of the ideas incorporated into the design at this stage were ideas that had worked for other projects. It made sense to me at the time that the same concepts would work here, and for the most part, they did. However, after stepping away from the project for some time and taking another look, a better way to implement the same functionality become apparent. 

### Stop Fighting WordPress

WordPress provides a whole lot of functionality that I initially chose to ignore. I didn't have the best introduction to CMS software, and as a result decided to shun WordPress and opt to write my own code for many things that I didn't have to. While it is enjoyable to build a project from scratch, especially when you're on your own and have almost complete creative control, it often means that you're going to be writing a lot of unnecessary code. Taking advantage of the WordPress page system means that pages can be managed without the need for an FTP client. The look and function of the page can still be completely controlled by the page's template, and it allows WordPress to do it's thing when loading without unnecessarily long load times or security holes. 

### AJAX and PHP

AJAX is great, but in a project that isn't going to be dynamically loading content over and over again on a single page, there isn't a whole lot to be gained. Especially when the page is already written in PHP. Its far better to simply let the page load its data and return the final page down to the client, rather than returning half a page and then fetching the rest while the user enjoys a nice spinner. Cutting AJAX also prevents me from having to jump through hoops trying to get WordPress to play nice. It still allows for the refactored API to exist, meaning that future devs will still be able to make changes to the way the API interacts with the database without having to update 100+ instances of SQL strings. 