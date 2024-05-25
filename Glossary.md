<dl>

<dt>Blacklight</dt>
<dd>The main discovery interface for our Solr index, providing browsing, searching and filtering interfaces for content and full-text.
<br/><a href="https://github.com/projectblacklight/blacklight">https://github.com/projectblacklight/blacklight</a></dd>

<dt>Blazegraph</dt>
<dd>A graph database, also called a triplestore, we use to store any retrieved linked data or JSON responses from external data sources, such as the Library of Congress or Getty.
<br/><a href="https://blazegraph.com/">https://blazegraph.com/</a></dd>

<dt>CV - Controlled Vocabulary</dt>
<dd>A standardized and curated arrangement of words and phrases that provides a consistent way to identify and describe data. Metadata creators assign terms from vocabularies to improve information retrieval. We use many different vocabularies as appropriate, and publish several of our own through opaquenamespace.org (see below). For Oregon Digital, we group related vocabularies into Controlled Vocabularies (Creator, Scientific, etc.) which then can apply to a metadata field and allow only values from an included vocabulary. The MAP has a tab listing what we use.
<br/><a href="https://docs.google.com/spreadsheets/d/1ien3djlZxcctuAE99XweyuNdMiN5YsrKoYBJcK3DjLQ/edit#gid=1463293167">OD2_MAP: Controlled Vocabularies</a></dd>

<dt>Derivatives</dt>
<dd>For most content file types, we create derivative files, such as thumbnails, for better presentation in viewers or search results. For more info see <a href="https://github.com/OregonDigital/OD2/wiki/Derivatives">Derivatives</a></dd>

<dt>Fedora (aka fcrepo)</dt>
<dd>An open source digital repository system that stores and manages our digital content files and metadata.
<br/><a href="https://fedora.lyrasis.org/">https://fedora.lyrasis.org/</a></dd>

<dt>Hyrax</dt>
<dd>An open-source repository front-end powered by Samvera community technologies, and integrating many parts such as Fedora, Solr and Blacklight.
<br/><a href="https://hyrax.samvera.org/">https://hyrax.samvera.org/</a>
</dd>

<dt>IIIF - International Image Interoperability Framework</dt>
<dd>A standard set of APIs for sharing images and complex materials, usually with an image server (we use RAIS), including canvas sizes and capabilities. Presented as a manifest file (IIIF Manifest) that is then loaded by a IIIF-compliant viewer, in our case Universal Viewer.
<br/><a href="https://iiif.io/">https://iiif.io/</a>
<br/><a href="https://oregondigital.org/concern/images/fx71d6242/manifest?manifest=https://oregondigital.org/concern/images/fx71d6242/manifest">Example IIIF Manifest for Image</a>
<br/><a href="https://oregondigital.org/concern/documents/pg15bf456/manifest?manifest=https://oregondigital.org/concern/documents/pg15bf456/manifest">Example IIIF Manifest for Document</a>
</dd>

<dt>Linked Data</dt>
<dd>A way to describe metadata using URIs, instead of only text strings, to denote entities and concepts, and link other vocabularies or data systems. In our metadata, when a concept such as a name is assigned to content, only the URI is stored in Fedora. Then other parts of the system 'fetch' the rest of the data from the external endpoint. This is stored in Blazegraph, cached for future lookups, and labels are indexed into Solr.
<br/>Example URI for LC Name Authority File for Oregon: <a href="http://id.loc.gov/authorities/names/n79021953">http://id.loc.gov/authorities/names/n79021953</a></dd>

<dt>MAP - Metadata Application Profile</dt>
<dd>A spreadsheet detailing all metadata field specifications.
<br/><a href="https://docs.google.com/spreadsheets/d/1ien3djlZxcctuAE99XweyuNdMiN5YsrKoYBJcK3DjLQ/edit?usp=sharing">OD2_MAP</a></dd>

<dt>oEmbed</dt>
<dd>A simple API to allow content to appear on other sites. Oregon Digital allows for creating works and providing an oEmbed link instead of a file upload, for cases where content already exists in another system and is better managed there. The main use case is providing access to video from campus systems, such as <a href="https://media.oregonstate.edu/">OSU's MediaSpace</a>. We don't have to manage the video directly, but we can still assign the metadata we want for findability.</dd>

<dt>OAI-PMH - Open Archives Initiative Protocol for Metadata Harvesting</dt>
<dd>A protocol developed for harvesting metadata descriptions of records in an archive. Oregon Digital is set up as a Repository that can be harvested periodically.
<br/>Oregon Digital OAI Endpoint: <a href="https://oregondigital.org/catalog/oai?verb=Identify">https://oregondigital.org/catalog/oai?verb=Identify</a></dd>

<dt>Opaque Namespace</dt>
<dd>A linked data service we manage for publishing our own vocabularies, authority data and predicates.
<br/><a href="https//opaquenamespace.org">https://opaquenamespace.org</a></dd>

<dt>RAIS - Rodent-Assimilated Image Server</dt>
<dd>A IIIF-compliant, 100% open source image server for blazing-fast deep zooming. 
<br/><a href="https://github.com/uoregon-libraries/rais-image-server/">https://github.com/uoregon-libraries/rais-image-server/</a></dd>

<dt>Solr</dt>
<dd>A search platform built on Apache Lucene. Our content and metadata is indexed and searchable and Solr provides facets and filters as well.
<br/><a href="https://solr.apache.org/">https://solr.apache.org/</a></dd>

<dt>UV - Universal Viewer</dt>
<dd>Our main content viewer, for viewing, zooming, rotating, and searching.
<br/><a href="https://universalviewer.io/">https://universalviewer.io/</a></dd>

<dt>Valkyrie</dt>
<dd>Sometimes referred to as middleware, Valkyrie is a Ruby gem enabling multiple backends for storing content files and metadata.
<br/><a href="https://github.com/samvera/valkyrie">https://github.com/samvera/valkyrie</a></dd>

</dl>