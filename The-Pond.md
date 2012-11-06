Possible rapila features to be pondered

## Admin

### Dropbox/Google Drive integration for documents

Could be just an import/export widget or a full fledged API change where documents are not necessarily stored in the database but instead there may be many different `DocumentProvider`s which will load the document from wherever it is linked to, upon requests to `/display_document` (and similar).