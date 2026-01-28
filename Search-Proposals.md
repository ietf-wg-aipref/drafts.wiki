_This page catalogues proposals that have been made specific to "search" or similar controls._

## draft-01 - `search`

_From [draft-01](https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-01.html#name-search-category):_

The act of using one or more assets to build a search index or as input to a trained AI/ML model that has the purpose of providing search results that include direct links to the location from where the asset was obtained.

## draft-02 - `search`

_From [draft-02](https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-02.html#name-search-category):_

Using one or more assets in a search application that directs users to the location from which the assets were retrieved.

The purpose of defining a distinct Search category is to allow preferences to be expressed about search applications, independent of other categories of use. A distinct Search category allows for preferences specific to search applications, even if the use of AI is involved in their implementation.

The use of assets for Search is a proper subset of Automated Processing usage.

## draft-03 - `search`

_From [draft-03](https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-03.html#name-search-category):_

Using one or more assets in a search application that directs users to the location from which the assets were retrieved.

Search applications can be complex and may serve multiple purposes. Only those parts of applications that direct users to the location of an asset are included in this category of use. This includes the use of titles or excerpts from assets that are used to help users select between multiple candidate options.

Preferences for the Search category apply to those parts of applications that provide search capabilities, regardless of what other preferences are stated.

Parts of applications that do not direct users to the location of assets, such as summaries, are not covered by this category of use.

The use of assets for Search is a proper subset of Automated Processing usage.

## draft-04 - `search`

_From [draft-04](https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-04.html#name-search):_

The Search category of use is a refinement of the AI Output category, with the addition of the following two conditions:

A reference to the location that the asset was obtained is presented as part of the output.
The asset can only be represented in the output with excerpts that are drawn verbatim from it.
If these conditions cannot be met, the asset then is not included in the output.

With both these conditions, a preference to allow Search usage enables the presentation of links and titles in what is considered “traditional” search results.

Like the AI Output category of use, Search includes whatever model training is necessary to produce the models that are used in the generation of these outputs.

The use of assets for Search is a proper subset of AI Output usage.

## draft-05 - `search`

_From [draft-05](https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-05.html#name-search):_

Using one or more assets in a search application that directs users to the location from which the assets were retrieved.

The presentation of any asset that is included in search output includes the following conditions:

A reference to the location that the asset was obtained is presented as part of the output.
The asset can only be represented in the output with excerpts that are drawn verbatim from it.
An asset can be used in ranking, but not present in output.

Internal processing of assets to perform ranking and presentation can include the use and training of AI models. This only includes any training that is necessary to produce models used in the search application.

With both these conditions, a preference to allow Search usage enables the presentation of links and titles in what is considered "traditional" search results.

## draft-madhavan

From [draft-madhavan-aipref-displaybasedpref](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html):

[4.1. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.1)[Indexing and Retrieval](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-indexing-and-retrieval)
The act of allowing or disallowing content collected by web crawlers from being indexed or retrieved for purposes of display. Such preference mechanism can also be applied for cases where digital content is not accessible. In existing implementations, access preferences are typically expressed via the NOINDEX statement set in HTTP header or meta tags.

[4.2. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.2)[Display text](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-display-text)
The act of allowing or disallowing a reproduction of text content collected by a web crawler, except for the title if specified, from the whole or parts of the content to display portions of that content. In existing implementations preference on which text can be used for caption are expressed via the NOSNIPPET statement set in http header, HTML meta tags, or HTML tags properties (data-nosnippet).

[4.3. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.3)[Display text length](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-display-text-length)
The act of limiting the number of characters as a textual display from content collected by a web crawler. In existing implementations quotation length preferences are expressed via the max-snippet statement set in http header or HTML robots meta tags.

[4.4. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.4)[Exact text match](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-exact-text-match)
The act of limiting text content to only an exact match if displaying text content from the document. If this preference is present, text content must be quoted as is or use avoided and an explicit link back to the source of the document used in that instance. One example of existing implementation of text quotation preferences is notranslate.

[4.5. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.5)[Image preview](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-image-preview)
The act of limiting usage and size of images. In existing implementations image preview preferences are typically expressed via the max-image-preview statement set in http header or HTML meta tags.

[4.6. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.6)[Video preview](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-video-preview)
The act of limiting usage and length of videos. In existing implementations video preview preferences are typically expressed via the max-video-preview statement set in http header or HTML robots meta tags.