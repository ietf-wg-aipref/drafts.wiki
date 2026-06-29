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
5. A user submits a prompt to an AI system. The system uses the prompt to fetch a set of documents from the web, processes them to augment the prompt with additional context, and submits the augmented prompt to the underlying AI model.
6. A user is reading a document in a reading system where the text-to-speech feature is powered by AI. He selects a voice and hits the play button.
7. A user submits a PDF document to a translation software powered by an AI model. He chooses a target language and requests a PDF document in return.
8. A user submits a document containing complex wording to an AI System. He requests simplified wording that he can better understand.
9. A user is reading an e-book in an AI-powered reading system. Because he left the book aside for some time, and the reading system tracks where he left, he requests a summary of the previous chapters.
10. A user submits a personal image and a reference image to an AI System. He asks the software to generate a target image from the personal image, in the style of the reference image.
11. A user sends a request to an AI system, which responds with a remix of different documents, with no hyperlink to the source of each document.
12. A user has gathered a set of documents relative to a specific topic. He asks an AI system to process the directory containing these documents, then prompts it to provide precise answers to his questions.
13. A user uses an AI answer system to generate a response to a query. The AI answer system performs inference on 100 webpages to generate an answer, but the output only observably contains content of 5 of those webpages. The other 95 webpages are not observably included in the output.
14. An already-trained AI system performs inference on a set of assets to extract knowledge, opinions, expertise, and experience. It does not immediately generate a response to a request, but instead populates an "Expertise and Experience Database".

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

