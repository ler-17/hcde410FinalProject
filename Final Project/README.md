**Summary**
The purpose of this project is to describe the langauge varieties represented in the Gutenberg Poetry Corpus and how its linguistic composition might introduce algorithmic bias in creative computational langague models. 

The product of this analysis is a summary of the presense of different langauge varieties in the corpus, a written analysis of how this composition might introduce bias, and recommendations for improving the linguistic diversity of creative computational language models. 

**Overview, Background, and Research questions**

The Gutenberg Poetry Corpus contains over three million lines of public-domain poetry from Project Gutenberg. It was assembled to support computational poetry generation, i.e. the use of language models to generate poetry or explore poetic ideas [1]. Language models tend to reproduce, and sometimes amplify, the biases of their training data, and language data is no exception. Models often handle underrepresented dialects poorly, misreading dialect input or producing stereotyped imitations [2, 3]. Because the corpus is assembled from published sources (i.e. more likely to represent "standard" langauge varities) and historical, it will likely favor some English varieties and underrepresent others, a bias that generators trained will inherit.

A.M. Jacobs has conducted research on the Poetry Corpus, showing that the corpus's composition limits resarch findings. He specifically notes that the corpus is mostly composed of older poetic texts, overemphasizing 19th century poets from the British Isles and that this composition limits research findings. It is conceivable that its composition could limit the output of language models [4].

Messner and Lippincott's work explores how literary dialect is shown through a blend of spelling, word meaning, and context. With the limited timeline for this project, I will only have time to analyze spelling and word choice (a limitation discussed below). A full analysis of the linguistic variation in the corpus would include context and semantics. Messner and Lippincott's work also shows how dialect features are interpreted in different ways according to how text is represented in the model. This has less to do with bias introduced at the data level, but shows how linguistic bias can be introduced during at the algorithm level for langauge models trained on the corpus [5]. My analysis will not reveal the only sources of linguistic bias for such models.

This project examines the corpus’s langauge composition through two questions:

How are dialect-marked and archaic lexical features distributed across the Gutenberg Poetry Corpus, and how does this vary by era?
What do these distributions suggest about which English varieties a generator trained on it would reproduce or omit?
Methodology

**Datasets** 

I worked with two datasets for this project.

(1) The Gutenberg Poetry corpus itself (https://github.com/aparrish/gutenberg-poetry-corpus) which I analyzed for lexical and orthographic features (more detail below) and
(2) the Gutenberg, Dammit dataset (https://github.com/aparrish/gutenberg-dammit/) which includes important metadata from Project Gutenberg, used for a period and broad language variety analysis (more detail below)
Lexical / Orthographic feature prevalence: I built a small marker list in three categories:

archaic (e.g., thou, o’er) - these are langauge features that were once common, but have since fallen out of everyday use, but might appear in specific stylistic contexts.
Scots/regional (e.g., dinna, bairn) - these are langauge features that are common to a specific geographical region. Scots is a langauge variety decended from Old English, very similar to Modern Scottish English and spoken in the same region.
elision/eye-dialect (e.g., singin’) - elision is the omission of a speech sound in quick or connected speech, and eye-dialect is the use of non-standard spelling to represent casual or regional speech, both use non-standard spelling to communicate langauge variation.
Each marker will cite a published (and preferably peer-reveiwed) source. I will count matches per 1,000 lines by era. Frequency counts will be transparent, replicable. A full dialect analysis would capture more than orthographic and lexical features, but for the sake of meeting the project deadline, these features will be sufficient in providing a general idea of the corpus's dialect makeup.

Validation/Manual Check I hand-labeled about 100 randomly sampled matches per category (archaic, regional, eye-diact). Time constrained the sample size, but the point of this was to check the precision of my analysis against manual coding, and demonstrate how noise could affect the counts.

Macro-Composition analysis I joined each line in the Poetry Corpus to its Gutenberg, Dammit metadata by Gutenberg ID, then reported the share of lines by author birth/death era and language tag, along with metadata coverage. This shows which macro-periods the corpus emphasizes, and the coverage check shows how far the findings generalize.

**Limitations**
Whose data, values, or perspectives does your project leave out?

Since my project does not work with real langauge models trained on the dataset, but makes inferences about what biases *would* be inherited by language models, I cannot incorporate the experiences of real creative computational poets or creative computational poetry readers.

What does that mean for what your findings can and can't say?

My project cannot make any claims about how the linguistic bias present in a creative computational language model would affect the experience of creating poetry nor the quality of the created poetry since I don't draw on the perspectives of poets or readers. I can't claim that presence or lack of linguistic diverstiy would lead to 'better' or 'worse' creative computational poetry, but simply describe what kind of linguistic bias might be present in creative computational language models. 


[1] Creative Data Generation: A Review Focusing on Text and Poetry (https://arxiv.org/html/2305.08493)

[2] Mixed Messages: The Limits of Automated Social Media Content Analysis (https://cdt.org/wp-content/uploads/2017/12/Mixed-Messages-Paper.pdf)

[3] Linguistic Bias in ChatGPT: Language Models Reinforce Dialect Discrimination (https://aclanthology.org/2024.emnlp-main.750/)

[4] The Gutenberg English Poetry Corpus: Expemplary Quantitative Narrative Analysis (https://www.frontiersin.org/journals/digital-humanities/articles/10.3389/fdigh.2018.00005/full)

[5] Examining Language Modeling Assumptions Using an Annotated Literary Dialect Corpus (https://arxiv.org/abs/2410.02674)
