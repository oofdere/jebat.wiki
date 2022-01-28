So, you want to implement dynamic frontend functionality (having your cake), but you don't want to write any JavaScript and you don't want to break compatibility with browsers that have JavaScript turned off (eating it too)?

## Setup
HTMX is an extension to HTML that makes this easy. Importing it is as simple as linking it in the `<head>`:
```
<script src="https://unpkg.com/htmx.org@1.6.1"></script>
```

## Implementing a dynamic form to add an image to an album
Rather than explaining the features one-by-one, which the documentation, I'll be explaining how to go from a standard form to one that is dynamic.

### Making a form use HTMX
Suppose we have the following form:
```jinja
<body>
    ...

    <form action="/album/{{ album_id }}/add/{{ image_hash }}" method="post">
        <select id="albums" name="Select album">
            <option value="1">Album 1</option>
            <option value="2">Album 2</option>
            <!-- And so on until -->
            <option value="{{ album.id }}">{{ album.title }}</option>
        </select>
        <input type="submit">
    </form>

    ...
</body>
```

Changing this to use HTMX is as simple as changing the `<form>` tag thusly:
```html
<form hx-post="/album/{{ album_id }}/add/{{ image_hash }}">
```

The server should get the same input as a normal POSTed form, so you shouldn't need to do anything to change the logic. However, chances are that you were returning a full page, which you might have noticed has replaced the form when you hit submit.

### What to render?
HTMX expects the server to return HTML/HTMX code, which will replace the contents of the element that sent the request, which is why yor form was replaced with an entire page.

Thus, the form tag needs to be factored out of the template it's in and put into a partial template, called, for instance, `album_add_partial.html`. And then, in the place the `<form>` was initially, `{% include %}` the partial template you just created. If you did this right, the page shouldn't look any different when you refresh, and the functionality should be the exact same.
```diff
<!-- file: detail_view.html -->
<body>
    ...

-   <form hx-post="/album/{{ album_id }}/add/{{ image_hash }}">
-       <!-- form contents -->
-       <input type="submit">
-   </form>
+   {% include "album_add_partial.html" %}

    ...
</body>

```

```jinja
<!-- file: album_add_partial.html -->
<form hx-post="/album/{{ album_id }}/add/{{ image_hash }}">
    <!-- form contents -->
    <input type="submit">
</form>
```

Then, from the `view()` function, just render this new partial template. Now the form should be replaced by itself.
```py
@blueprint.route("/album/add/<int:album_id>/<str:image_hash>", methods=["POST"])
def add(album_id):
    # logic goes here
    return render_template("album_add_partial.html", albums=all_albums, image=image)
```

Now, when you add an image to an album, it should happen without you being navigated to another page. However, the user gets no feedback about what happened. Thankfully, Flask provides a function, `flash()` to send a message to the template, and in turn to the user.

```diff
# file: album.py
@blueprint.route("/album/add/<int:album_id>/<str:image_hash>", methods=["POST"])
def add(album_id):
    # logic goes here
+   flash(Markup(f'Added to <a href="{album_link}">{album.name}</a>'))
    return render_template("album_add_partial.html", albums=all_albums, image=image)
```

Make sure to use `Markup()` when passing HTML into the template, otherwise it will be rendered as plain text.

```diff
<!-- file: album_add_partial.html -->
<form hx-post="/album/{{ album_id }}/add/{{ image_hash }}">
    <!-- form contents -->
    <input type="submit">
</form>
+{% with messages = get_flashed_messages() %}
+    {% if messages %}
+        {% for message in messages%}
+            <span>{{message}}</span>
+        {% endfor %}
+    {% endif %}
+{% endwith %}
```

Now, submitting should be giving the user a link to access the album the image was added to, as well as a new, empty form using which they could add the image to another album.

### Getting rid of the button
If the user clicks on a dropdown and selects an album, a secondary confirmation that they want to add the image to that album is redundant.

HTMX makes it very easy to use various triggers to decide when the form should be submitted. By default, just like in a normal form, this is `submit`, which submits when `<input type="submit">` is clicked. However, HTMX provides other triggers, like `change` which submits when an element is changed.

```diff
+<form hx-post="/album/{{ album_id }}/add/{{ image_hash }}" hx-trigger="change">
     <!-- form contents -->
-    <input type="submit">
 </form>
```

We can remove the submit button now because the form will be submitted when a change in one of its elements, in this case, the albums dropdown, happens.

### Making it all work without JavaScript
If you disabled JavaScript and attempted to use the form during any step of this process, you might have realized that it no longer works. So, to wrap up, let's make it work.

This is as simple as restoring the parts of the original `<form>` we removed:
```diff
+<form hx-post="/album/{{ album_id }}/add/{{ image_hash }}" hx-trigger="change" action="/album/{{ album_id }}/add/{{ image_hash }}" method="post">
     <!-- form contents -->
+    <noscript>
+         <input type="submit">
+    </noscript>
</form>
```

The `<noscript>` tag only shows its contents when JavaScript is disabled.

So, this works for adding to the album, but we're still returning a form to the user, which because HTMX relies on JS, is rendered on a new page. We can use the `Flask-HTMX` library on the serverside to fix this:
```diff
# file: app.py
+from flask_htmx import HTMX
+
+htmx = HTMX(app)
```

```diff
# file: album.py
+from app import htmx

@blueprint.route("/album/add/<int:album_id>/<str:image_hash>", methods=["POST"])
def add(album_id):
    # logic goes here
+   if htmx:
        flash(Markup(f'Added to <a href="{album_link}">{album.name}</a>'))
        return render_template("album_add_partial.html", albums=all_albums, image=image)
+   else:
+       flash("Successfully added image")
+       return url_for('.view')
```

And boom. You've had your cake and eaten it.