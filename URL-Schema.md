# What?
In order to make it simple to create consistent URLs, some rules as to how they should be formed are necessary. This document lays out how routes should be formed in the application to make sure that they are consistent across resources.

## What is a resource, though?
A resource is essentially a class, so for instance an image, an album, and a user are all resources. Resources also have variables and verbs that tell the application what to do with them.

## Verbs???
Verbs are methods for the resource, which are basically classes. The reason for using different names is partly convention, and partly because "class" and "method" already have established meanings elsewhere in the application and the libraries we use.

# The Schema
```
/<resource>/[identifier]/{verb}/[identifier]
```

## Resource
Resources are the individual items we have. At the moment for JEBAT these are `image`, `user`, and `album`.

For a listing of multiple resources, optionally use the plural version of the resource; so a listing of images would naturally be at `/images`, alongside the singular one. (this can be hard to do from blueprints, so singular is the default, even for a multi-view)

## Identifier
Identifiers are what the application uses to locate the resources you're looking for. Identifiers are optional; you can omit them from the path entirely. So, for instance, when adding a new image you won't know the ID beforehand, thus the path should be `/image/add`.

What identifier to use is up to the developer. For instance, albums might not use the album title as their identifier, because they can contain spaces and might be edited, instead opting for the album_id.

## Verb
The verb is the action performed on the `<resource>` you've `[identified]`.

Verbs are required; the default is `view`, and is implied. Other common verbs include:

 - `delete`
 - `add`
 - `edit`

# Examples
## View an image within an album
Let's say you go to an album listing, using the URL `/album/[identifier]`, and click on one of the images. You could send the user to `/image/[identifier]`, but since the album probably contains other related images, it's reasonable that the user might want to look at the previous and next images. In that case, a path like the following could be described using the schema:

```
/album/[identifier]/[image_identifier]
```

Remember that the `view` verb is implied.

Or in flask:

```py
# file: album.py
from flask import Blueprint

blueprint = Blueprint("album", __name__, template_folder="templates/album")

@blueprint.route("/<int:album_id>/<str:image_hash>")
def view_image(album_id, image_hash)
    # logic goes here
    return something
```

Note that the route starts with `/` instead of `/album`. This is because we're in a [blueprint](https://github.com/oofdere/jebat/wiki/Blueprints!-Use-them), which would be mounted under `/album`. Since the routes are namespaced in different files, you can use reasonable names for them, like `view_image` or `delete` without worrying about conflicting with other resources.

Blueprints are mounted as follows:

```py
# file: app.py
from flask import Flask

app = Flask()

import album #assuming we're importing from album.py
app.register_blueprint(album.blueprint, url_prefix='/album')
```

## Comments
```
/image/[identifier]/comment/add
/<res>/[identifier]/<resou>/<verb>
```

Here, the comment is a resource that is under the `/image` resource, as comments can only be posted to and viewed from via images.

Since the `view` verb is implied, just passing an `[identifier]` is enough to retrieve a comment:
```
/image/[identifier]/comment/[identifier]
```

And for completeness, edit and delete:
```
/image/[identifier]/comment/[identifier]/edit
/image/[identifier]/comment/[identifier]/delete
```

One could also use a different path structure:
```
/comment/add
/comment/[identifier]
/comment/[identifier]/edit
/comment/[identifier]/delete
```

What makes one of these better than the other? For this one has to consider the frontend. Well, consider `/comment/add` for instance. Since comments are linked to an image, that means we need to add the image identifier into the POST request as well, via a `<input type=hidden>` tag. There's no point in this added complexity when that information is already in the URL the user is at, since comments will be posted and viewed while looking at the image.

Secondly, there is a missing route that's required above, to retrieve the comment listing for a particular image, and any way of doing it will be ugly, since we need to pass the image identifier, which is completely different from all the other identifiers we use with comments:
```
/comment/[image_id]
# conflicts with the route for an individual comment

/comment/listing/[image_id]
# "listing" is not a resource, identifier, or verb

/image/[image_id]/comments
# this is basically heading towards the above schema
# and with this you'll need completely different paths 
# to add comments
```

What would this look like with the schema outlined in this page?
```
/image/[identifier]/comment
```

Since the `view` verb is implied, the route for listing all the comments for an image would be this simple. What's the difference between this path and the one that came just before it? It's a part of a standard schema, so it's clear to anyone who's read this document how to view a particular comment, or how to add a new one.

Finally, if we decide to add comments to other resources, like albums or user profiles, we could reuse the same schema to do so:

```
/user/[identifier]/comment/add
/user/[identifier]/comment/[identifier]
/user/[identifier]/comment/[identifier]/edit
/user/[identifier]/comment/[identifier]/delete
```

If you're using different blueprints, you can literally just copy and paste the routes (or more likely, mount the comments blueprint under whatever you want comments for) and you're done.

## Upload
The schema for an upload page would be simply `/upload`. Why?

Well, imagine we had an upload page that had the ability to upload multiple images with the same metadata or add images to albums. This page would itself make requests to other endpoints on the site. For each image upload, it would hit `/image/add`, and get back the `[image_id]`. That `[image_id]` can then be passed into the endpoint to add the image to an album.

For metadata, you could start the image upload (`/image/add`) and then edit the metadata, which when you save would post to `/image/[image_id]/edit` for all the images that have already been uploaded. (for the images that haven't started uploading, this info can just be included in the request to `/image/add`)

Maybe the user drags the wrong folder into the upload page and realizes after 100 images upload. No problem, cancelling can just hit the `/image/[image_id]/delete` endpoint for each image, since the [image_id] of every image has been sent to the browser as the uploads occured.

# In conclusion
Please use sane URLs. Please no `/album_add`.