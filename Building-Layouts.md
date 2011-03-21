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

The second usage of blocks in this layout is a reference to use the block :includes. Notice here that no default implementation is provided for :includes. Therefore, the system will look for a block by that name defined within the view template. For example, if we are rendering the assignments index page (where :assignments is the controller and :index is the action), we would first check "views/assignments/index.html.erb" to see if "blocks.define :includes". If not defined there, Blocks will try and render a partial "views/assignments/_includes.html.erb". Should such a file not exist, it will try and render a partial "views/blocks/_includes.html.erb". (See [[render_order]] for more information).

Suppose we have a file "views/blocks/_includes.html.erb" defined as follows:

```views/blocks/_includes.html.erb
<%= blocks.use :stylesheets %>
<%= blocks.use :javascripts %>

<%= csrf_meta_tag %>
```

and "views/blocks/_stylesheets.html.erb":

```views/blocks/_stylesheets.html.erb
<%= stylesheet_link_tag 'reset',
                        'custom-theme/jquery-ui-1.8.7.custom',
                        'colorbox',
                        'application',
                        'typography', 
                        'tables',
                        'forms' %>
```

and finally "views/blocks/_javascripts.html.erb"

```views/blocks/_javascripts.html.erb
<%= javascript_include_tag 'jquery-1.4.2.min',  
                           'jquery-ui-1.8.7.custom.min',
                           'jquery.validate.min',
                           'jquery.livequery.min',
                           'jquery.colorbox-min',
                           'rails',
                           'application' %>
```