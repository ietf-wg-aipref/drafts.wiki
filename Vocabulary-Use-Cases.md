# Use Cases

_These are illustrative use cases, collected for the purpose of assuring that the vocabulary is able to express preferences adequately._

_Variance in how the vocabulary is attached (whether by location, client identity, or otherwise) is not considered here._

## Training

Express a preference about the use of content to train a model. E.g.,

1. Prefer that a blog entry be used to train AI models
2. Prefer that a Web site not be used to train AI models
3. Prefer that an image not be used to train AI models
4. Prefer that my content not be used to train a general AI model, but search engine indexing is still allowed
5. Prefer that content obtained from a general-purpose web archive not be used to train AI models, where that preference was expressed at crawl time (e.g. via the Robots Exclusion Protocol or equivalent signal.)

## Use

Express a preference about the use of content by a model after it is trained. E.g.,

1. Prefer that a blog entry not be used as input to a model
2. Prefer that an image be used as input to a model
3. Prefer that my content not be used as input to a model (e.g., style reference, summarization)
4. Prefer that a web site not be used as input to a model unless it for public interest (accessibility, archiving, research, etc.)


## Presentation

Express a preference about how content is presented to users by a model. E.g.,

1. Prefer that content from a website only be presented to users in verbatim [or limited short] excerpts
2. Prefer that a blog entry be prominently linked to when its content is presented to users
3. Prefer that content from an article be cited with its title and a link when presented to users
4. Prefer that content from a recipe is not mixed with other content to generate a new recipe when presented to users
5. Prefer that content from a website not be presented to users without a separate agreement. 

## Likely to be addressed in attachment mechanism

1. Make exceptions for particular crawlers/services from the use category they are a part of
2. Asset-specific attachment of preferences
3. Enable private agreements for content usage, without publicly disclosing where those private agreements exist
4. Rules to resolve conflicting statements of preference (i) within this system, and (ii) with other systems
5. When and how an asset-user's understanding of the preferences applicable to that asset should be updated
6. How to handle an asset-user's desire to make multiple uses of the asset

