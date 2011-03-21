We can easily provide a default implementation of a block that will be used wherever it is specified unless that block has been specified elsewhere, in which case that version of the block will be rendered in it place. A perfect example of this would be by placing a default implementation of a block inside of a layout, and optionally specifying a different implementation to be rendered inside of your view. For example, inside one of my layouts (such as "views/layouts/application.html.erb"), I may provide my default page title:

```
  <title>
    <%= blocks.use :title do %>
      My default page title
    <% end %>
  </title>
```

Then, inside of a specific layout (such as "views/home/index.html.erb"), I may provide a specific page title for that particular view:

```
  <%= blocks.define :title do %>
    A different page title
  <% end %>
```

When the home index page is rendered, it’s page title will be "A different page title" (assuming the HomeController uses the default application layout), but any other page that uses the default application layout will show "My default page title" as its page title. This occurs since the view is parsed first, so the definition of the block named "title" will already exist by the time the layout is rendered. However, for any page that does not specify a definition of the block "title", the default implementation provided by the layout (using the command "blocks.use") will be used.

What would happen, though, if no default implementation were provided? In other words, what if the code in the layout looked like this:

```
  <title>
    <%= blocks.use :title %>
  </title>
```

Well, in the case where the block if defined in the view (as was the case with "views/home/index.html.erb"), a title will be provided for the page. However, for any other page, since it can’t find any implementation of the named block, it will attempt to find a partial by the same name (see [[Render Order]])