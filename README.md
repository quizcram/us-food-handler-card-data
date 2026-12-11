# US food handler card data

One open dataset about food handler cards in the United States: which states require a card by state law, how soon a new worker must get it, and how long it lasts. Each row names the law, links to its source and carries the date it was checked.

| File | Rows | Latest check |
|---|---|---|
| food-handler-card-requirements-by-state.csv | 50 states and DC (8 with a statewide card law) | 2026-10-29 |

Live version with the full table: https://quizcram.com/food-handler-card-requirements-by-state

Also on Kaggle: https://www.kaggle.com/datasets/quizcram/us-food-handler-card-mandates-by-state

License: CC BY 4.0. Reuse it freely, including commercially, and credit QuizCram with a link.

## Columns
- state, state_code: state name and two-letter code.
- statewide_card_law: true when a state law requires food workers to get a card.
- days_after_hire: days a new worker has to get the card, when the law says.
- valid_years: how long the card stays valid.
- law: the statute or rule.
- note: exemptions, local rules and other details.
- source_url: the page the row was checked against.
- checked: the date the row was last checked (ISO 8601).

## Method and limits
- Only statewide law is covered. A county or city can require a card where the state does not.
- Rules change. Confirm with the state or local health department before you rely on a row.

## Cite
QuizCram. "Food handler card requirements by state." https://quizcram.com/food-handler-card-requirements-by-state (data checked 2026-10-29). CC BY 4.0.

QuizCram is not affiliated with any state agency.
