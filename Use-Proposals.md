_This page catalogues proposals that have been made regarding general 'use' of data by AI. It is **only** a summary, not a record of consensus._ 

# draft -02: `ai-use`

From [draft-02](https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-02.html#name-ai-use-category):

> The act of using one or more assets as input to a trained AI/ML model as part of the operation of that model (as opposed to the training of the model).
>
> The use of assets for AI Use is a proper subset of Automated Processing usage.

The working group removed the "AI use" (or inference) category because it was determined to be overly broad and ambiguous. During the meetings, several core issues with the term were identified:

* It blocked basic operations: It was pointed out that the AI use/inference category was so overly broad that it would "block a lot of AI operations," inadvertently preventing systems from performing basic functions like simply running or retrieving information.
* It risked unintended consequences for end users: Participants raised concerns that a blanket restriction on inference could interfere with individual users' rights and socially beneficial applications, such as using AI for accessibility tools (e.g., describing a website for a visually impaired user) or translation.
* It didn't target content creators' actual concerns: The group realized that publishers and rights holders are primarily concerned with substitutive uses—where an AI generates a summary, translates text, or appropriates a style in a way that prevents users from clicking through to the original source.

[Announcement of removal from document](https://mailarchive.ietf.org/arch/msg/ai-control/J9EUiDQS_bpdetMsZwxN8otqXkw) - 8 August 2025:

> In addition, we agreed to discuss adding a preference for 'inference' (now 'use'), and the editors incorporated a proposal for that term into the vocabulary document. At the time, many (including our editors) expressed concern about the need for considerable discussion and work in this area to make it suitable for standardisation. That has proven true; as chairs, we are finding it difficult to see a path to consensus in the foreseeable future.
> 
> To enable the group to focus on shipping its deliverables, then, we are instructing the editors to remove the 'use' term from the document for now. Please note that this does not preclude continued discussion, nor does it prevent us from coming to consensus on including it or an alternative approach (such as the purpose-focused approach that has been alluded to), either in this document or in subsequent work.


# draft -04: `ai-output`

From [draft-04](https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-04.html#name-ai-output):

> The act of using an asset in an AI-based system to generate outputs that are presented to clients of that system.
>
> This does not apply to any assets that are directly provided as inputs to the system by clients. This does not include the construction of the system, only its use.
> 
> This includes the output of search results. This includes outputs that are presented to human users and outputs that are presented to automated clients.
> 
> The AI Output category of use includes whatever model training is necessary to produce the models that are used in the generation of these outputs.
> 
> The use of assets for AI Output is a proper subset of Automated Processing usage.

The ai-output category, which was initially introduced to focus on observable outcomes rather than internal system mechanics, was removed after draft -04 and does not appear in draft -05. During the IETF 124 meeting, the working group encountered several critical issues with the term, leading to its removal:

* Definitional Confusion: Participants found the text extremely difficult to understand, with one paticipant stating they had "read [it] 30 times but don't know what it means". There were unresolved questions about the exact definition of an "output," such as whether it strictly means information presented to a human or if it also includes agent-to-agent interactions where no human is in the middle.
* System and Organizational Boundaries: It proved too difficult to define an external boundary that would allow for testing compliance. Participants pointed out that AI systems often consist of many integrated components spanning multiple administrative domains. It was unclear how an auditor or system builder could determine if an asset processed deep within a system's internal staging or ranking mechanisms inadvertently "leaked" into the final external output.
* Overlap with Training: Participants questioned the practical value of separating a model's training phase from its output phase. For example, if a SaaS company trains a foundation model and subsequently uses it to generate content, drawing a strict line between the organizational boundaries of the training action and the output action may be unnecessary or legally complicated.

[Removal announcement](https://mailarchive.ietf.org/arch/msg/ai-control/BpFDvU2yrXb8J13d7T7j9-YEE58):

> This revision omits the 'top-level' and 'inference/ai-output' terms. As we've said before, we asked the editors to remove those terms because it became apparent that having that specific text in the documents was not helping our discussions move towards consensus.


# draft-silver

From [draft-silver](https://datatracker.ietf.org/doc/draft-silver-aipref-vocab-substitutive/):

> The Act of using one or more assets as input to a trained AI/ML model (as opposed to the training of the model) which results in an output which incorporates, summarizes, aggregates or reproduces the assets, including stylistic elements thereof; provided, however that this category does not cover the use of a lawfully acquired digital asset where carried out directly by an end user (as opposed to a search application or bot) as input to a trained model to create a summary of such digital asset.
>
> The use of assets for AI Substitutive Use is a proper subset of Automated Processing usage [[AIPREF-VOCAB](https://www.ietf.org/archive/id/draft-silver-aipref-vocab-substitutive-00.html#AIPREF-VOCAB)].
>
> This category is distinct from AI Training or Generative AI Training, as it addresses uses that occur after a model has been trained, during inference. It is also distinct from Search, which covers uses that direct users back to the original asset. Substitutive Use, by contrast, describes outputs that replace, reduce the utility of, or make the source asset redundant to users by summarizing, reproducing, or restyling its contents.
>
> Consistent with that objective, this category would not apply where end users are summarising digital assets which they have already acquired, outside of the context of search or retrieving such assets from online locations in summarized form.

During the working group meetings, the draft focusing on restricting "substitutive" use faced several core concerns regarding its definition, scope, and potential unintended consequences:

* Definitional Difficulties and "Line-Drawing": Participants struggled with how to precisely define what constitutes a substitute. One participant pointed out that determining "what is substitutive and what is not" is a very hard question that could lead the group down a "deep rabbit hole". Another participant highlighted the practical "line drawing" difficulties of distinguishing between traditional search and generative summaries.
* User Experience vs. Publisher Traffic: Participants noted that publishers primarily view substitution as anything that causes a decline in referral traffic, such as a user reading an AI-generated summary instead of clicking a link. However, another participant argued that "substitution" might be a bad term because reducing unnecessary clicks (e.g., getting a direct answer to a query) actually improves usability for the end user, even if it negatively impacts the publisher's income.
* Impact on Internal AI Operations: There were concerns about whether a ban on substitutive use would accidentally break backend operations. A participant questioned if an "ai substitutive use" restriction would preclude a system from using an input document for internal relevance and ranking. While another clarified that "ranking is not substitution", the question underscored the risk of overly broad interpretations.
* Application Beyond Web Clicks: It was noted that the focus on "substitutive" use isn't strictly about reducing web clicks. It also extends to scenarios like local search—where a user has already lawfully acquired an asset and simply wants an AI to summarize it or search within it locally, meaning outbound links are irrelevant.

Ultimately, while one participant noted that the proposed draft was "clear about intent," it was acknowledged that the working group had not yet had enough discussion to fully resolve these complexities


# AI-Grounding

Paul [proposes](https://mailarchive.ietf.org/arch/msg/ai-control/z4YfZj3-z4TozoF16qlUldvHL6U): 

> AI-Grounding: The act of using an asset as a source in generating a response to a request, as part of the operation of an AI system, where the asset is not directly provided by the client and the output does not primarily direct users to the location of the asset. This does not include the training or refinement of the AI system.

and goes on to note:

> The condition "does not primarily direct users to the location of the asset" distinguishes `ai-grounding` from `search`. To achieve this it uses the inverse of `search`'s defining characteristic: the `search` category is defined by outputs that primarily direct users to the source. `ai-grounding` covers uses where the output does not primarily perform that referral function. The substitution concern is therefore addressed definitionally rather than asserted.


Martin Thomson [later summarised as](https://mailarchive.ietf.org/arch/msg/ai-control/WBxjrKtkiuh5Ta3QzB23JZaHkcQ):

> Use of an asset by an AI system except for where either:
> * assets are directly provided to the AI system,
> * the usage is AI Training (the category we define), or
> * the usage is Search (the category we define).


# AI-Inference / AI-User-Input

Nate [proposes](https://github.com/ietf-wg-aipref/drafts/pull/216),
with [assistance](https://mailarchive.ietf.org/arch/msg/ai-control/95F2Np0MbcNfGTqq3_yXzPwhQ4I) from Timid Robot:

## 2. Definition

**Inference**: All use of an AI system, except use that modifies the learned parameters of an AI model.

## 4.x.  Inference Directed by User {#ai-inference-user}

Using an asset during inference where the asset has been explicitly selected by a human user. 
This includes assets provided directly by the user or assets whose location has been explicitly specified by the user.

## 4.y. Inference Directed by System {#ai-inference-system}

Using an asset during inference where the asset is selected by the system itself or any other mechanism that is not a human user.


# Grounding / Input / Remix

Laurent [suggests](https://mailarchive.ietf.org/arch/msg/ai-control/0ufrAnTYHNf04P_Y48PGcSd6LIA):

> AI Grounding: The act, for an AI system, of automatically selecting one or more assets for use as input to a trained AI/ML model, as part of the operation of that system.
> 
> AI Input: The act, for an AI system, of using one or more user-selected assets as input to an AI/ML model as part of the operation of that system.
>
> AI Remix: The act of using an asset in an AI system to generate an output generated from a combination of assets.

# Design Team Output

> Use of an asset as input to a model as part of a process that generates [synthetic] [content] in one or more modalities as a result of a request, where the process does not alter the learned parameters of the model.

Or, editorial tweak, replace that last clause with: "This does not include any use that fits in the AI Training usage category."

Of note:
* The key thing is the "input" aspect, which doesn't concern itself with how the input is obtained.
* This is trying to capture the distinction between a generative model and the *use* of the model.
* This is intentionally trying to be ephemeral, with "result of a request" as well as the explicit exclusion of training.
* We will harmonize this with any improvements we make to AI Training and generative use definitions or language.  That includes the disposition of the text with respect to "synthetic".
* We explicitly have not addressed the user/system aspect, which we expect the group to now debate more.

## Alternative one

> Ephemeral use of an asset as input to a model as part of a process that generates [synthetic] [content] in one or more modalities. This does not include any use that fits in the AI Training usage category.