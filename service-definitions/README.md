# Web service definitions for the desktop clients

The build of `web-service-clients` reads these files to make the code that the desktop clients use to talk to the server.
They were made from FAO's 1503a code by the `web-services` build on 2026-12-21.

`FilestreamingService_schema2.xsd` was edited to use `xmlmime.xml`, a local copy of a W3C schema, because the W3C website no longer
serves it to programs.

**If you change a web service**, update these files:
1. Build `web-services`. It writes new definitions to `boundary/wsdl`, which is not kept in git.
2. Copy them here.
3. In `FilestreamingService_schema2.xsd`, change `schemaLocation="http://www.w3.org/2005/05/xmlmime"` to `schemaLocation="xmlmime.xml"`.

The order of items in these files changes with each build, so a comparison shows more differences than there really are.
