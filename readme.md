# Rental product recommendation system
### A classic recommendation system challenge — but for a children’s product rental marketplace! $10,000 prize for the winning solution

link: <https://www.kaggle.com/competitions/rental-product-recommendation-system/overview>

# Overview
Predicting the next product page a user will visit based on their previous actions during the same browsing session.

This is a session-based next-item prediction task built on real user behavior from an online rental marketplace. More precisely, the platform focuses on children’s products, including strollers, car seats, toys, and other baby and toddler items that families rent for short- or long-term use. As a result we want to improve our perfomance metrics: primary, number of daily orders.


# Description
Your task is to build a model that, given the metadata of a browsing session and the sequence of visited pages, predicts which product pages the user will visit next.

---------------------------------------------------------------------------

# Evaluation
Submissions are evaluated using [Recall@6](https://en.wikipedia.org/wiki/Evaluation_measures_(information_retrieval)#Recall)

For each session in the test dataset, your task is to predict which product_id values will appear in the user’s browsing history after the last recorded event in the test session fragment.

Your model must output exactly 6 different product IDs per session.

### Important Notes on Evaluation
All predictions in the test set are made **exclusively for sessions from the new site.**
Although the dataset includes historical data from both the old and the new site, only sessions from the **new site** appear in the test portion used for scoring.

Therefore:

- Your model must generate predictions **based on the item catalog of the new site.**
- All product identifiers used in your submission must be product_id values from the new site.


---------------------------------------------------------------------------------------

# Code and Model Requirements
All models submitted to this competition must be prepared and executed entirely offline, without relying on any external services or network connectivity.

Participants must ensure that:

- All computations used to generate the submission file are performed locally or on the participant’s own hardware.
- The solution does not require access to the Internet at any stage of inference or submission preparation.
- No external APIs, cloud services, hosted models, online databases, remote content, or remote feature stores may be queried.
- All resources required for generating predictions (models, embeddings, vectorizers, lookup tables, etc.) must be included in the participant’s own environment and must not depend on external downloads.
- The submission file must be fully reproducible from the data provided in the Data section of the competition.

Solutions that depend on Internet access or external compute resources while producing the submission file may be disqualified according to the competition rules.


-------------------------------------------------------------------------------------

# Submission File
Your submission must contain a header:

visit_id,product_ids

Each row must contain:

- visit_id — session identifier
- product_ids — exactly 6 different product IDs, space-delimited

Example:


```
visit_id,product_ids
6970478551166091000,463480210 463480211 463480999 463480998 463480997 463480996

```

Only visit_id values from the test set should appear in your file.

----------------------------------------------------------------------------

# Prizes
Total Prizes Available: $10,000

- **1st Place** - $10,000

---------------------------------------------------------------------------------
## Fair Play and Rule Enforcement
Any form of cheating, including participation using multiple accounts, is a violation of both the competition rules and Kaggle platform policies.

The public leaderboard should be considered provisional. Before any prizes are awarded, top submissions will be manually reviewed, including checks for duplicate models, suspicious account activity, and overall compliance with the competition rules. Submissions found to violate the rules will be disqualified.

In cases of suspected abuse or suspicious patterns, we will escalate them to Kaggle through the appropriate support channels.

Our goal is to ensure a fair and meaningful competition.

---------------------------------------------------------------------

## Questions and Discussion
If you have any questions about the dataset, the task, the evaluation, or encounter issues while preparing your solution, feel free to reach out to us.

We host an open community where participants can ask questions, report problems, and discuss approaches with organizers and other competitors.

Join our Discord server:

https://discord.gg/dsycKMBHKr

We actively monitor the channel and will do our best to respond quickly.

----------------------------------------------------------------------

# Citation
Alexey Graudyn, Dmitry Usov, and Pavel Sinai. Rental product recommendation system. https://kaggle.com/competitions/rental-product-recommendation-system, 2025. Kaggle.