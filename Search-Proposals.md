_This page catalogues proposals that have been made specific to "search" or similar controls. It is **only** a summary, not a record of consensus._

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

> Using one or more assets in a search application that directs users to the location from which the assets were retrieved.
>
> The presentation of any asset that is included in search output includes the following conditions:
>
> * A reference to the location that the asset was obtained is presented as part of the output.
> * The asset can only be represented in the output with excerpts that are drawn verbatim from it.
>
> An asset can be used in ranking, but not present in output.
> 
> Internal processing of assets to perform ranking and presentation can include the use and training of AI models. This only includes any training that is necessary to produce models used in the search application.
>
> With both these conditions, a preference to allow Search usage enables the presentation of links and titles in what is considered "traditional" search results.

The main criticisms of this proposal and the "search" term in general include:

* The "Verbatim" Constraint and Redefining Search: The strict requirement that search outputs only use verbatim excerpts has faced significant pushback. Critics have noted that this constraint "gets us in trouble" because modern search tools frequently provide helpful summaries rather than just verbatim snippets. This has sparked ongoing mailing list discussions seeking clarification on generative search and the "verbatim" constraint, as well as an open GitHub issue (#181) arguing that the definition "attempts to redefine established search behavior".
* Scope and Unintended Effects: There is disagreement over the boundaries of the term. GitHub issues highlight concerns that the category is "too Broad" (Issue #173) and may lead to "Unintended Effects" (Issue #187). Because the lines between traditional search and new AI applications are increasingly blurred, defining search without capturing or breaking other AI behaviors has proven problematic.
* Calls for Replacement with Display-Based Preferences: Some working group members argue that the search category should be removed entirely in favor of "display-based preferences" (Issue #171). Proponents of this approach argue that controlling how text is presented to the user—such as specifying text length limits or requiring exact text matches—is a more precise way to restrict generative AI summaries without needing to define "search".
* End-User Confusion: It has been pointed out that "search" is a category that lay users struggle to understand in this context. Critics argue that content creators generally care more about the purpose of a tool—specifically, whether an AI creates a competitive substitute for their work—rather than the technical classification of whether a system is performing a "search"

## draft-madhavan

From [draft-madhavan-aipref-displaybasedpref](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html):

> [4.1. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.1)[Indexing and Retrieval](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-indexing-and-retrieval)
> The act of allowing or disallowing content collected by web crawlers from being indexed or retrieved for purposes of display. Such preference mechanism can also be applied for cases where digital content is not accessible. In existing implementations, access preferences are typically expressed via the NOINDEX statement set in HTTP header or meta tags.
>
> [4.2. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.2)[Display text](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-display-text)
> The act of allowing or disallowing a reproduction of text content collected by a web crawler, except for the title if specified, from the whole or parts of the content to display portions of that content. In existing implementations preference on which text can be used for caption are expressed via the NOSNIPPET statement set in http header, HTML meta tags, or HTML tags properties (data-nosnippet).
>
> [4.3. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.3)[Display text length](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-display-text-length)
> The act of limiting the number of characters as a textual display from content collected by a web crawler. In existing implementations quotation length preferences are expressed via the max-snippet statement set in http header or HTML robots meta tags.
>
> [4.4. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.4)[Exact text match](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-exact-text-match)
> The act of limiting text content to only an exact match if displaying text content from the document. If this preference is present, text content must be quoted as is or use avoided and an explicit link back to the source of the document used in that instance. One example of existing implementation of text quotation preferences is notranslate.
>
> [4.5. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.5)[Image preview](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-image-preview)
> The act of limiting usage and size of images. In existing implementations image preview preferences are typically expressed via the max-image-preview statement set in http header or HTML meta tags.
>
> [4.6. ](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#section-4.6)[Video preview](https://www.ietf.org/archive/id/draft-madhavan-aipref-displaybasedpref-01.html#name-video-preview)
> The act of limiting usage and length of videos. In existing implementations video preview preferences are typically expressed via the max-video-preview statement set in http header or HTML robots meta tags.

The proposal for display-based preferences has faced several criticisms and concerns regarding its scope, applicability, and potential side effects:

* Limited Scope to Web Text: A participant pointed out that the proposal seemed narrowly focused on web text-based content. He questioned how a display-text preference would be relevant or applicable to other media formats like images, or to text that exists outside of a web page surface.
* Applicability to Non-Display Uses: A participant highlighted that the concept of "display" struggles to apply to all AI use cases. For example, in code generation, ingested code might be reused as a functioning library rather than being explicitly "displayed" as text to the user. He noted he was struggling to define "display" in a way that applies universally across different applications.
* Risk of Perverse Incentives and Web Spam: A participant expressed concern that setting specific text-length allowances could create the "wrong incentives." He worried platforms might choose to display suboptimal or low-quality content simply because it fits within the allowed character limits, which could inadvertently increase web spam.
* Complexity: A participant felt the draft was "a bit complicated," specifically noting that the working group might not want to stress over different modalities to the extent the draft did, and suggested the need to condense it.
* Alignment with the Charter and Context: Some had a hard time fitting the proposal into the broader context and the working group's charter scope. He suggested that some of the specific display constraints might be better suited as additional arguments or flags alongside a more general "search" category, rather than replacing the core vocabulary entirely.

