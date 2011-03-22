The best way to show how the three different types of blocks (inline-blocks, controller-level blocks, and global blocks) are related is through example. Suppose I have a layout "views/layouts/application.html.erb" that uses a block. Somewhere in the layout, I have the following code:

```
<%= blocks.use :sidebar %>
```

Having a sidebar on a site is a common enough example. As is often the case, as well, we would want to have a default sidebar for every page that utilizes the "application" (default layout), so we create a global block (the file "views/blocks/_sidebar.html.erb":

```
<%= link_to "Assignments", assignments_path %>
<%= link_to "Stories", stories_path %>
```

Every page is now going to show this sidebar on it. However, let's suppose that we want all of the assignment pages (ones rendered by the assignments controller) to have a different sidebar. No problem. Simply create a controller-level block (the file "views/assignments/_sidebar.html.erb):

```
No items in sidebar
```

This means that all controllers except the assignments controller will utilize the default sidebar, the assignments controller will utilize the new sidebar.

However, maybe that's not enough. Suppose that we want the assignments/index action to have a sidebar of its own. Also easy. Open up the view file "views/assignments/index.html", and anywhere, add your sidebar block definition:

```
...
<%= blocks.define :sidebar do %>
  My new, improved sidebar for the index action
<% end %>
...
```

Now, when I access the assignments/index action, I'll see the newest sidebar, when I access any other assignment action, I'll see the assignment specific sidebar, and any other controller, I'll see the default sidebar.