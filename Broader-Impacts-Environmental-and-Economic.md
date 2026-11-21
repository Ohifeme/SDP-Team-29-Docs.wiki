## Environmental and Economic Factors

**Section owner:** Ohifeme Unuigboje

### Environmental factors

The SBS is software, so its direct environmental impact is small compared with physical products. Its main footprint is the computing power and data storage needed to keep millions of scores current. A naive design would recalculate every person's score on a fixed schedule, even when nothing has changed. Because our Recency design changes a score only gradually over months and years, scores can instead be recalculated **only when new evidence arrives**, such as a new verified log entry, with occasional batch updates for aging. This cuts unnecessary computation without making scores less accurate.

The work log also stores links to finished work rather than copies of large files, which keeps storage needs low. There is a modest indirect benefit as well: if verified, skills-based profiles reduce the number of in-person interviews and assessment visits needed to judge candidates, some hiring travel could be avoided. We have not measured this effect, so it should be treated as a possibility rather than a finding.

### Economic factors

**For workers,** a trustworthy skills score could open jobs to people who have the skills but not the usual credentials, such as a degree or a well-known former employer. The design choices on the [[Recency and External Validation](https://claude.ai/chat/Research-Findings-Recency-and-External-Validation)](Research-Findings-Recency-and-External-Validation) page matter here. If the score required expensive certifications, or penalized gaps in a job history, it would favor people who already have money and stable careers. Basing Recency on each skill rather than on employment dates, and letting clients, former coworkers and free Skill Bourse assessments provide verification, keeps the score from becoming a new financial barrier.

**For employers,** a verified score could reduce the time and cost of screening candidates and lower the risk of hiring someone whose skills were overstated. Verification is not free, however: coworkers and managers spend time confirming entries. This is why we recommend one-tap, timecard-style approval.

**For Skill Bourse,** fairness has a direct economic side. A score used in hiring can fall under consumer-protection and anti-discrimination law, which means costs for bias audits, legal review and a process for people to dispute their scores. Building fairness into the design from the start is cheaper than fixing it after launch, and it is a selling point for employers who could otherwise be held responsible for a biased hiring tool.