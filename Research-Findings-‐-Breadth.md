Breadth measures the diversity of an individual's demonstrated professional capabilities across different skill families. While Depth evaluates how proficient someone is within a particular skill, Breadth evaluates the range of different skill categories they have demonstrated. This distinction is important because professional versatility can provide information about an individual's ability to contribute across functional areas and adapt to different responsibilities.

Research supports the importance of examining the range of responsibilities individuals perform. Morgeson, Delaney-Klinger, and Hemingway (2005) investigated the relationship between job autonomy, cognitive ability, job-related skills, and role breadth. Their findings indicated that role breadth was positively associated with job performance, suggesting that individuals who perform broader sets of responsibilities may provide additional value within their organizations.

Similarly, Nedelkoska and Neffke (2019) examined skill transferability and the relationships between skills across occupations. Their research highlights how directly measuring skills and identifying relationships between them can improve understanding of occupational mobility and skill mismatch.

Together, these findings support evaluating professional capabilities beyond a narrow collection of occupation-specific responsibilities.

One proposed methodology for measuring Breadth is the Jaccard Similarity Coefficient, which calculates the overlap between two sets. Originally introduced by Paul Jaccard (1901), the coefficient is commonly used to measure similarity between collections of binary attributes (Levandowsky & Winter, 1971).

For SBS, two sets would be established:
* **Set A:** All relevant skill families within the selected reference taxonomy.
* **Set B:** The skill families in which the individual has demonstrated capabilities through documented work experiences.

Breadth would be calculated as:

B = [ (A ⋂ B) / (A ⋃ B) ] * 100

The intersection represents the skill families shared by the reference set and the individual's demonstrated skills, while the union represents all unique skill families across both sets (Jaccard, 1901).

For example, if a reference framework contains ten relevant skill families and an individual demonstrates skills in four of them, the resulting Breadth score would be 40%, assuming all four demonstrated families belong to the reference set.

This methodology provides a standardized way to evaluate professional diversity without simply counting the number of individual skills. For example, demonstrating ten programming-related skills should not necessarily produce a higher Breadth score than demonstrating capabilities across programming, communication, project management, and data analysis. Grouping individual skills into families helps distinguish genuine diversity from specialization within one category.

However, the methodology depends heavily on selecting an appropriate reference set. If the taxonomy contains irrelevant skill families, individuals may receive artificially low scores. Additionally, Jaccard treats each family as either demonstrated or not demonstrated, without accounting for proficiency. Therefore, Breadth should measure coverage across relevant skill families, while Depth separately evaluates the level of demonstrated proficiency within them.

### Breadth vs Adjacency

As evaluating the distinctness of pillars is part of the project’s scope, the similarity between Breadth and Adjacency must be considered. Breadth measures capabilities that an individual has actually demonstrated, whereas Adjacency identifies additional skills that may be inferred from relationships between existing capabilities. For example, someone demonstrating programming and database management may possess adjacent capabilities in data engineering, even without explicitly documenting that skill.

Nedelkoska and Neffke (2019) support examining skill relatedness and transferability through occupational transitions and relationships between workplace activities. However, a relationship between two skills does not establish that an individual possessing one has mastered the other.
Consequently, Breadth communicates demonstrated versatility, while Adjacency communicates potential transferable capabilities. Breadth is appropriate for the initial MVP because it can be calculated using documented experiences and standardized skill families. Adjacency should remain a separate post-MVP feature, with inferred skills clearly distinguished from verified capabilities. This allows Skill Bourse to communicate both what a candidate can demonstrate and what they may be capable of developing.

# References

Jaccard, P. (1901). Étude comparative de la distribution florale dans une portion des Alpes et du Jura. Bulletin de la Société Vaudoise des Sciences Naturelles, 37, 547–579.

Levandowsky, M., & Winter, D. (1971). Distance between sets. Nature, 234, 34–35. https://doi.org/10.1038/234034a0

Morgeson, F. P., Delaney-Klinger, K., & Hemingway, M. A. (2005). The importance of job autonomy, cognitive ability, and job-related skill for predicting role breadth and job performance. Journal of Applied Psychology, 90(2), 399–406.https://doi.org/10.1037/0021-9010.90.2.399

Nedelkoska, L., & Neffke, F. (2019). Skill mismatch and skill transferability: Review of concepts and measurements. Papers in Evolutionary Economic Geography, 19(21). https://growthlab.hks.harvard.edu/publication/skill-mismatch-and-skill-transferability-review-of-concepts-and-measurements
