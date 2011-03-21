Utilizing blocks, we can rethink the way we define our templates. As an example, consider the following layout:

```
<!DOCTYPE html>
<html>
  <head>
    <title>
      <%= blocks.use :title do %>
        <%= title_tag %>
      <% end %>
    </title>
    <%= blocks.use :includes %>
  </head>
  <body>
    <div id="header">
      <div class="wrapper">
        <%= blocks.use :meta_nav %>
        <%= blocks.use :u_nav %>
        <%= blocks.use :sub_nav %>
      </div> <%# end wrapper %>
    </div><%# end header%>
    <div id="body">
      <div class="wrapper">
        <%= flash_message %>
        <div id="content">
          <%= yield %>
        </div>
        <div id="sidebar">
          <%= blocks.use :sidebar %>
        </div>
        <div class="clear"></div>
      </div>
    </div>
    <%= blocks.use :footer %>  
  </body>
</html>
```

What's going on here? Well, we're utilizing many different blocks that are defined either as inline blocks inside a particular view that is rendered, as a partial that's defined inside the current controller's view directory, or as a partial that's defined inside the blocks global view directory (/views/blocks by default). 

The first block we see utilized here is the :title block. The code "blocks.use :title" first checks if there is a block defined inline inside of the view template that is being rendered. If no such block is defined, it will use the default block definition provided as an argument to "blocks.use :title", and would run by default the code "title_tag".

The second usage of blocks in this layout is a reference to use the block :includes. Notice here that no default implementation is provided for :includes. Therefore, the system will look for a block by that name defined within the view template. For example, if we are rendering the assignments index page (where :assignments is the controller and :index is the action), we would first check "views/assignments/index.html.erb" to see if "blocks.define :includes". If not defined there, Blocks will try and render a partial "views/assignments/_includes.html.erb". Should such a file not exist, it will try and render a partial "views/blocks/_includes.html.erb". (See [[Render Order]] for more information).

Suppose we have a file "views/blocks/_includes.html.erb" defined as follows:

```
<%= blocks.use :stylesheets %>
<%= blocks.use :javascripts %>

<%= csrf_meta_tag %>
```

and "views/blocks/_stylesheets.html.erb":

```
<%= stylesheet_link_tag 'reset',
                        'custom-theme/jquery-ui-1.8.7.custom',
                        'colorbox',
                        'application',
                        'typography', 
                        'tables',
                        'forms' %>
```

and finally "views/blocks/_javascripts.html.erb"

```
<%= javascript_include_tag 'jquery-1.4.2.min',  
                           'jquery-ui-1.8.7.custom.min',
                           'jquery.validate.min',
                           'jquery.livequery.min',
                           'jquery.colorbox-min',
                           'rails',
                           'application' %>
```

By building our site like this, we now have major control over what and how things are rendered to the user. If, for example, we are rendering the view stories/show (controller :stories, action :show), we can override the block definition for the block :includes, :javascripts, or :stylesheets either directly inline inside "views/stories/show.html.erb" using "blocks.define", or we could provide a new implementation of any of those blocks by creating a file "views/stories/_includes.html.erb", "views/stories/_javascripts.html.erb", and / or "views/stories/_javascripts.html.erb". 

Furthermore, because we are using Blocks, we now have hooks to render any code before or after any block that is defined. We could, for example, include a javascript file directly after the other javascript includes. In "views/stories/show.html.erb", we could have the following code:

```
<%= blocks.after :javascripts do %>
  <%= javascript_include_tag 'after' %>
<% end %>
```

Let's say we want another javascript file to be included before all the other js files, and one stylesheet before all the stylesheet includes, and another after the stylesheet includes. No problem:

```
<%= blocks.before :javascripts do %>
  <%= javascript_include_tag 'before' %>
<% end %>

<%= blocks.before :stylesheets do %>
  <%= stylesheet_link_tag 'before' %>
<% end %>

<%= blocks.after :stylesheets do %>
  <%= stylesheet_link_tag 'after' %>
<% end %>
```

Using the same approach, we can handle all of our other block definitions in our layout:

* :meta_nav
* :u_nav
* :sub_nav
* :sidebar
* :footer