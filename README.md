# Data Analysis and Machine Learning: Assignment 2

# a) Permission
Wikisource's (https://en.wikisource.org) "robots.txt" allows "friendly, low-speed bots" to view article pages and blocks only certain paths. Under "User-agent: *", it lists "Disallow: /w/", "Disallow: /api/", "Disallow: /trap/", "Disallow: /wiki/Special", "Disallow: /wiki/Spezial", and "Disallow: /wiki/Spesial", but all 50 URLs that I scraped are ordinary poem pages that start with "/wiki/", so none of them are prohibited.
Wikisource operates under the Wikimedia Foundation Terms of Use, which states, "Reuse of content that we host is welcome ... Any reuse must comply with the underlying license(s)." They only prohibit "automated uses of the Project Websites that are abusive or disruptive of the services." My scraper sent a named User-Agent and waited one second between requests, thereby putting no heavy burden on the site. In addition, the poems I used are all out of copyright, and I have cited each one by its URL, as asked by the attribution rule.

# b) Scraping
I scraped 50 poem pages from Wikisource on 9th December 2026, taking the text from the "poem" blocks where the page has them and from the main content otherwise. However, some problems still remain in the texts; some of them still end with a "Retrieved from..." line and some of them begin with the poem's title. Despite these problems, though, every poem appears to be complete.

# c) The Annotation Task
The task is to classify each poem by its main function by using one of three labels: "narrative" for a poem that tells a story or recounts events, "descriptive" for a poem that shows what a person, place, object, or scene is like, or "reflective" for a poem that expresses a thought, feeling, attitude, argument, or advice. It is interesting for these texts since poems often mix modes; a poem may begin with events and end with a lesson, for example. Hence, the annotators have to decide what most of the poem does, and not just what the poem is about. This thereby makes the boundaries between the labels rather unclear at times, and it tests whether the guidelines can solve this lack of clarity.

# d) The Pilot Round
Between the two annotations, 80% of the poems had the same label, specifically 16 out of 20, so this showed that the initial guidelines were clear but not always fully reliable. The disagreements included "pilot_2" (descriptive vs narrative), "pilot_9" (narrative vs reflective), "pilot_10" (narrative vs reflective), and "pilot_20" (descriptive vs reflective). Hence, I added rules to the second version of my guidelines to address this; a speaker who only looks at something or pauses is not counted as a sequences of events, and a poem addressed to someone to express a certain feeling is considered reflective, even if events are recounted. In addition, images used to make a point about an abstract idea are reflective, and a closing lesson only counts if it covers most of the poem; if there is an even split, then the label is decided by the final stanza(s). In the end, I edited the task, changed one rule, edited one rule, removed one unclear case, and added two examples, changing the latter to a numbered list instead of bullet points.

# e) The Main Round
The second version of the guidelines were easier to apply, especially since a great deal of the 20 new poems clearly fit one label, and the ones that did not were settled by the new tie-break rule. To take "poem_2" as an example, about half of the lines recounted events, whereas half were metaphoric speech, so the rule that an even split is decided by the final stanza(s) gave it the label "narrative" as the poem ends with the burning babe vanishing and the narrator remembering that it is Christmas day.

# f) My Classmate's Name and AI Use
The second annotator in the pilot round was Nora.
I used AI, specifically Perplexity, to come up with the two invented poems that I used as examples in guidelines v2. I also used it to confirm which packages I needed to include in my requirements.txt and to write the code in the "# Cleaning" cell of "scrape.ipynb" after I struggled to get the text extraction and cleaning right.
