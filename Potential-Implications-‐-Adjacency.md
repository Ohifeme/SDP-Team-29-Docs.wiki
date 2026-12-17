## Proposed Skill Adjacency Scoring Approach

Alex Kastanos

Based on the research conducted so far, the proposed approach for implementing skill adjacency within the Skill Bourse Score (SBS) uses O*NET occupational data as the foundation for measuring relationships between skills. The objective is to identify skills that are closely related to a professional's demonstrated abilities and determine whether they should receive partial credit within the scoring framework.

### Skill Taxonomy Decision Matrix

| Criteria | O\*NET | Lightcast |
|---|---|---|
| Skill Rating | Importance and level ratings | Different rating structure |
| Data Updates | Periodic | More frequent |
| Accessibility | Publicly available | Licensing conditions apply |
| Main Advantage | Standardized occupational comparisons | Emerging and detailed skills |
| Main Limitation | May lag behind changing demands | Less directly aligned with current research |

*Sources: National Center for O\*NET Development (n.d.-b); Lightcast (n.d.).*

**Preliminary Decision:** O\*NET was selected as the initial resource for adjacency research because its standardized skill importance and level ratings support occupational comparisons. Lightcast remains a potential alternative for further investigation.

### Measuring Skill Similarity

The first step of the proposed approach is to develop a method for measuring similarity between skills. ONET provides information about the importance of skills and the levels required across different occupations (National Center for ONET Development, n.d.-b). These measurements provide a foundation for comparing occupational skill profiles and identifying potential relationships between skills.

One possible method would involve comparing how frequently certain skills appear together across occupations and examining their importance ratings. Skills that appear across similar occupational profiles could be considered candidates for adjacency. However, this relationship would need additional evaluation because occupational similarities do not necessarily indicate that two skills are interchangeable.

A mathematical similarity calculation, such as cosine similarity, could also be investigated to compare numerical skill profiles. Further research would be needed to determine whether this method accurately represents skill relationships and whether another calculation would be more appropriate.

### Determining Adjacency Thresholds

Another important consideration would be establishing a threshold for determining when two skills are sufficiently related to qualify as adjacent.

For example, a similarity score could be calculated for two skills, with relationships exceeding a selected threshold being considered potential adjacencies. The threshold would need to be tested rather than selected arbitrarily.

A threshold that is too low could result in unrelated skills receiving credit, while a threshold that is too high could exclude legitimate transferable skills. Testing multiple thresholds across different occupational categories could help determine an appropriate balance.

### Assigning Credit to Inferred Skills

Once an adjacent relationship has been identified, the next consideration would be determining how much credit the inferred skill should receive.

The proposed approach assigns reduced credit to inferred skills compared to directly demonstrated skills. The strength of the relationship and the supporting evidence available from the professional's resume or AI-guided work journal are important considerations when determining the appropriate amount of credit.

#### Illustrative Adjacency Calculation

Consider an individual who has demonstrated programming capabilities and may possess related debugging skills. The following example illustrates how an adjacent skill could receive partial credit.

| Measurement | Illustrative Value |
|---|---:|
| Demonstrated programming score | 80/100 |
| Skill similarity score | 0.80 |
| Adjacency threshold | 0.70 |
| Inferred skill credit multiplier | 0.50 |
| Inferred debugging score | 40/100 |

Since the similarity score of 0.80 exceeds the threshold of 0.70, debugging qualifies for provisional recognition in this example.

**Inferred Skill Score = Demonstrated Skill Score × Credit Multiplier**

**80 × 0.50 = 40**

The individual would receive a provisional debugging score of 40/100 rather than the full demonstrated programming score of 80/100.

All numerical values are hypothetical and are intended solely to illustrate how partial credit could be assigned to inferred skills. The similarity calculation, adjacency threshold, and credit multiplier have not been finalized or validated.

The framework could also distinguish inferred skills from verified skills when presenting results, allowing users and potential employers to understand the confidence associated with each assessment.

### Evaluating Accuracy and Fairness

Before an adjacency scoring approach could be incorporated into SBS, it would need to be evaluated for accuracy and fairness.

One potential evaluation method would involve testing the calculations using occupational profiles from O\*NET and examining whether the identified relationships are reasonable. Additional comparisons across unrelated occupational fields would help determine whether the method produces consistent results.

The evaluation should also consider whether certain occupations receive disproportionately high or low inferred skill credit because of differences in how their skills are represented in the underlying data.

Although these approaches provide possible directions for implementing adjacency, no final scoring formula, similarity threshold, or credit assignment method has been established. Further research and testing will be necessary to determine whether the proposed approach can reliably support the SBS framework.


## References

- Lightcast. (n.d.). *Lightcast skills taxonomy FAQs.* https://lightcast.io/our-data/taxonomies/open-skills/faqs

- National Center for O\*NET Development. (n.d.-b). *O\*NET database.* O\*NET Resource Center. https://www.onetcenter.org/database.html