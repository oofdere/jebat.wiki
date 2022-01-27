# Don't forget to:
 - Use a branch or fork when making changes.
 - Make sure you're up-to-date with either the `main` or ideally the `refactor` branch, and pull from the branch you're basing your edits from regularly. Go through steps 2-7 every time you pull.
 - Write descriptive commit titles.
 - Make reasonable commits. Don't commit a whole feature in one go and don't make a commit every time you change one line. Think of commits as the undo functionality; if you've done enough work that you'd like to be able to come back to it, commit it.
 - Push often, so people can look at your changes.
 - Do not commit irrelevant files. (i.e. IDE metadata like .vscode or environment directories)
 - Tabs are four spaces.
 - Avoid going over 80 characters in one line of code when possible.

## Setup
1. Clone the repo.
2. Create a virtual environment and activate it.
3. Install/update all the requirements.
4. Copy `template.env` into `.env`, change any options you'd like to.
5. Make folders at `$IMAGE_DIR` and `$THUMB_DIR`, by default these are `images` and `thumbnails` respectively, in the repo directory.
6. Run `flask db upgrade`.
7. `flask run` and hope everything works.


