List templates can be used with the `[[Document list|DocumentListFrontendModule]]`, `[[Link list|LinkListFrontendModule]]`, `[[Tag|TagFrontendModule]]` frontend modules. List templates always consist of two files, `<name>.tmpl` and `<name>_item.tmpl`, both residing in the same directory, anywhere below `[[CONTEXT_DIR]]/templates`. The former template is used to render the whole list (once) with each item being rendered by the `_item` template.

## Available Identifiers in the item template

### Applicable to all models

* `{{id}}` The rendered item’s id (not commonly used)
* `{{name}}` The item’s name.
* `{{title}}` The item’s title. The same as the name for Links and Documents.
* `{{link_text}}` The item’s link text. The same as the name for Links and Documents.
* `{{description}}` The item’s description. Equals to the name for Links.
* `{{url}}` The URL you’ll want to link to. For Documents, this is the direct link to the document. For links, this is already the external link URL.

## Applicable to documents and links

* `{{category_id}}` The id of the category the item is in. Aliased as `{{link_category_id}}` for links and `{{document_category_id}}` for documents.
* `{{category}}` The name of the category the item is in. Aliased as `{{link_category}}` for links and `{{document_category}}` for documents.

### Applicable only to documents

* `{{size}}` The document’s size, in kibibytes.
* `{{license}}` The identifier of the license the document is under.
* `{{license_url}}` Link to the document’s license (if any)
* `{{license_image}}` Logo-URL of the document’s license (if any)
* `{{license_disclaimer}}` A String like “©1987 Rick Astley. All Rights Reserved.”
* `{{preview=size}}` A html fragment yielding the code for previewing the document in a specific size.
* `{{dimension=width}}` The width of the document (if it’s an image).
* `{{dimension=height}}` The height of the document (if it’s an image).
* `{{document_type}}` The mimetype string of the document.
* `{{document_kind}}` The document kind (the part of the mimetype that comes before the slash). One of `image`, `text`, `audio`, `video` and `application`.