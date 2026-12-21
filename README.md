# Skill-Based Staffing Matcher

A small Python project that answers a question every consulting company asks: **who should we put on this new client project?**

You describe a client request as a list of skills. The notebook then:

1. keeps only people with enough free hours (a hard rule, not a score),
2. ranks them by how well their skills match, using TF-IDF and cosine similarity,
3. builds a team that covers every required skill, and reports any skills nobody available has,
4. estimates the team's weekly cost against a budget.

All people, skills, free hours and hourly rates in this project are **fictional**.

## Example

Client request: `python, nlp, scikit-learn, sql, rest api, docker, api testing` (15 free hours needed). Output is shortened here; the notebook shows more rows.

```
AVAILABLE, ranked by skills:
  name         role skill_match  free_hours                           has
 Rohan    Developer         48%          28 docker, python, rest api, sql
  Diya  QA Engineer         18%          32                   api testing

GOOD SKILLS BUT TOO BUSY:
 Aarav  AI/ML Engineer      54%           6

PROPOSED TEAM:
  Rohan (Developer, 28h free) covers: docker, python, rest api, sql
  Diya (QA Engineer, 32h free) covers: api testing

SKILLS NOBODY AVAILABLE HAS: nlp, scikit-learn
People who have them but are too busy:
  Aarav (6h free) has: nlp, scikit-learn

Total weekly cost: Rs 16,500   |   Budget: Rs 20,000
Within budget, Rs 3,500 to spare.
```

The most useful part is the gap report: the best AI person (Aarav) has only 6 free hours, so the tool says so instead of hiding him.

## How it works

- **TF-IDF** gives each skill a weight. A skill few people have counts for more than one everyone has.
- **Cosine similarity** scores how close each person's skills are to the request.
- **Greedy team building** repeatedly picks the available person who covers the most still-missing skills.
- **Cost** is hours per week multiplied by each role's hourly rate.

## Design choice: availability is a rule, not a weight

My first version combined skills (70%) and availability (30%) into one score. A person with perfect skills and 4 free hours still ranked first for a 20-hour job. I changed it so people below the free-hours minimum are removed first, then the rest are ranked by skills. There are no made-up weights to defend.

## Run it

Open `staffing_matcher.ipynb` in Google Colab and run the cells from top to bottom. Change `need`, `hours_needed` and `weekly_budget` to try other requests.

## Limits

- All data is fictional.
- Skill matching compares skill names only. It does not measure how good someone is.
- `hours_needed` is used both as the minimum free hours and as the booked hours per person.
- The greedy team builder gives a good team, not always the smallest or cheapest one.
- It is a decision aid. A manager makes the final call.

## Tools

Python, pandas, scikit-learn
