USER FLOWS AND APPLICATION ROUTES

Open index.html in a browser. It contains all six rendered diagrams and links to
full-size SVG files. No server, JavaScript or external resources are required.

Each .dot file is the editable Graphviz source for the corresponding .svg file.
After editing a source file, regenerate it with Graphviz, for example:
  dot -Tsvg personal-account.dot -o personal-account.svg
The index embeds the SVGs; replace its matching inline SVG when regenerating.

routes.json records the view, URL name, example path, method and example arguments
for every labelled view node. Validate these against Django reverse()/resolve()
when application URLs change. Example IDs and tokens are placeholders, not data.

Scope: the three requested user personas and their shared journeys, as implemented
in the reviewed main snapshot 54f689d. Background Celery tasks and external payment,
email and SMS actions are shown as notes rather than invented URL routes.

The documentation branch has a different code ancestry. Do not infer that every
feature on that branch is part of main. These diagrams deliberately omit unmerged
feature routes. They are developer workflow diagrams, not a statement of service
terms, insurance eligibility or permission to operate real vehicles.
