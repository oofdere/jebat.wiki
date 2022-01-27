See also: [Modular Applications with Blueprints](https://flask.palletsprojects.com/en/2.0.x/blueprints/) from the Flask documentation.

A `Blueprint()` is similar to a `Flask()` object, but made to be mounted into another blueprint or Flask app. This means our application can be split into multiple files, which:

 - makes it easier to find specific functionality, i.e. deleting an image
 - makes function and variable names saner, since they're now namespaced
 - merge conflicts become less common since all of us will be working on separate files

## How to use
Say you have the following code in `app.py`:
```py
# file: app.py
import os
from datetime import datetime
import thumbnail
from helpers import env
from flask import Flask, render_template, redirect, request, url_for
from flask_login import LoginManager, current_user
from werkzeug.utils import secure_filename

app = Flask(__name__)

app.config["SQLALCHEMY_DATABASE_URI"] = env("SQLALCHEMY_DATABASE_URI")
app.config["SECRET_KEY"] = env("SECRET_KEY")
login = LoginManager(app)
login.login_view = "login"
from models import *

db.init_app(app)

from flask_migrate import Migrate
migrate = Migrate(app, db)

from forms import *
import hashlib

from decorators import *

# ...

@app.route("/upload", methods=["GET", "POST"])
@can_upload
def upload():
    form = UploadForm()
    if request.method == "POST":
        if form.validate_on_submit():
            f = form.file.data
            filename = secure_filename(f.filename)
            extension = filename.split('.')[1]
            image_hash = hashlib.md5(f.read()).hexdigest()
            filename = image_hash + "." + extension
            image = Image(hash=image_hash, extension=extension, caption=form.caption.data,
                          date=datetime.now(), user_id=current_user.id)
            db.session.add(image)
            db.session.commit()
            f.seek(0)
            f.save(os.path.join(app.root_path, env("IMAGE_DIR"), filename))
            thumbnail.create(filename)
            return redirect(url_for('view', image_hash=image_hash))
    else:
        return render_template("upload.html", form=form)

# ...
```

First, factor the functionality out to a blueprint:

```py
# file: upload.py
from flask import Blueprint, request, render_template, redirect, url_for
from flask_login import current_user
from werkzeug.utils import secure_filename

from datetime import datetime
import hashlib
import os

from app import db
from helpers import env
from models import Image
from decorators import can_upload
from forms import UploadForm
import thumbnail

# instead of "app", blueprints should be named `"blueprint"
#! names are case-sensitive
blueprint = Blueprint("upload", __name__, template_folder="templates/upload")


@blueprint.route("", methods=["GET", "POST"])
# notice how our route has no "/" 
# this is because using "/" would require a trailing "/" to be
# added to any forms that POST to "/upload"
@can_upload
def upload():
    form = UploadForm()
    if request.method == "POST":
        if form.validate_on_submit():
            f = form.file.data
            filename = secure_filename(f.filename)
            extension = filename.split(".")[1]
            image_hash = hashlib.md5(f.read()).hexdigest()
            filename = image_hash + "." + extension
            image = Image(
                hash=image_hash,
                extension=extension,
                caption=form.caption.data,
                date=datetime.now(),
                user_id=current_user.id,
            )
            db.session.add(image)
            db.session.commit()
            f.seek(0)
            f.save(os.path.join(blueprint.root_path, env("IMAGE_DIR"), filename))
            thumbnail.create(filename)
            return redirect(url_for("view", image_hash=image_hash))
    else:
        return render_template("upload.html", form=form)
```

And then, in `app.py`, mount the blueprint as follows:

```py
# file: app.py

# notice how we were able to remove a bunch of imports
from helpers import env
from flask import Flask
from flask_login import LoginManager

app = Flask(__name__)

app.config["SQLALCHEMY_DATABASE_URI"] = env("SQLALCHEMY_DATABASE_URI")
app.config["SECRET_KEY"] = env("SECRET_KEY")
login = LoginManager(app)
login.login_view = "login"
from models import *

db.init_app(app)

from flask_migrate import Migrate
migrate = Migrate(app, db)

from forms import *

from decorators import *

import upload
app.register_blueprint(upload.blueprint, url_prefix='/upload')
```

## URL Prefixes
Let's say you're following the JEBAT [URL schema](https://github.com/oofdere/jebat/wiki/URL-Schema) for images and albums without blueprints:
```py
# /image/add
@app.route("/image/add", methods=["POST"])
def add_image():
    # ...

# /image/view
@app.route("/image/<str:image_hash>")
def view_image(image_hash):
    # ...

# ...

# /album/[identifier]/add/[identifier]
@app.route("/album/new", methods=["POST"])
def add_album():
    # ...

# /album/[identifier]/add/[identifier]
@app.route("/album/<int:album_id>/add/<str:image_hash>", methods=["POST"])
def add_image_to_album(album_id, image_hash):
    # ...

# /album/[identifier]
@app.route("/album/<int:album_id>")
def view_album(album_id):
    # ...

# /album/[identifier]/[image_identifier]
@app.route("/album/<int:album_id>/<str:image_hash>")
def view_image_in_album(album_id, image_hash):
    # ...
```

We could implement the same schema while making the function names much saner as follows:

```py
# file: image.py
from flask import Blueprint

blueprint = Blueprint('image', __name__, template_folder="templates/image")

# /image/add
@blueprint.route("add", methods=["POST"])
def add():
    # ...

# /image/view
@blueprint.route("<str:image_hash>")
def view(image_hash):
    # ...
```

```py
# file: album.py
from flask import Blueprint

blueprint = Blueprint('album', __name__, template_folder="templates/album")

# /album/add
@blueprint.route("add", methods=["POST"])
def add():
    # ...

# /album/[identifier]/add/[identifier]
@blueprint.route("<int:album_id>/add/<str:image_hash>", methods=["POST"])
def add_image(album_id, image_hash):
    # ...

# /album/[identifier]
@blueprint.route("<int:album_id>")
def view(album_id):
    # ...

# /album/[identifier]/[image_identifier]
@blueprint.route("<int:album_id>/<str:image_hash>")
def view_image(album_id):
    # ...
```

```py
# file: app.py
import album, image
app.register_blueprint(album.blueprint, url_prefix='/album')
app.register_blueprint(image.blueprint, url_prefix='/image')
```

If we want to call these functions from elsewhere in the application, we just use the namespace:
```py
import album

album_id = album.add() #assuming album.add() returns the new album_id
album.add_image(album_id, image_hash)
```

## Things to note
 - **Do not do `from app import *` in your blueprints.** This will lead to a circular import, which will stop the application from working.
 - When using `url_for()`, you need to use the namespace as well. So `url_for('add_image_to_album')` would become `url_for('album.add_image')`
 - When using blueprints, base your branch on `refactor`, if possible, until it's [merged into main](https://github.com/oofdere/jebat/pull/35)