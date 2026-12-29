# Where should a shelter focus?

**If the Long Beach Animal Shelter could fund one extra program to ease crowding, which animals and which time of year should it focus on?**

**Answer: cats, before summer.** Cats are the biggest group coming in, almost all of them as strays, and only about 2% of cat visits end with the cat going home to an owner (dogs: about 31%). Summer is the busiest season for intakes.

## The question

A shelter only has so many kennels, staff and foster homes. I wanted to know where one extra program would do the most good, so I broke the decision into three questions:

1. **Who comes in, and how do they leave?** Do dogs and cats end up with different outcomes?
2. **Where do they come from?** Do some jurisdictions send far more animals than others?
3. **When do they come in?** Is there a season when intakes peak?

Each row in the data is one visit to the shelter. The same animal can come in more than once, so my counts are visits, not unique animals.

## What I found

| Question | Finding |
|---|---|
| Who comes in? | Cats are the biggest group: 18,877 cat visits vs 12,747 dog visits |
| How do they leave? | About 31% of dog visits end with a return to owner. For cats it's about 2% |
| Where from? | About 85% of intakes come from Long Beach itself, and strays are the biggest intake type almost everywhere |
| When? | Summer has the most intakes, then spring. Winter has about half as many as summer |

## Recommendation

**More foster homes and adoption events for cats, ramped up in spring before the summer peak.** Cats rarely get the quick exit of going home, so they wait in the shelter for a rescue group, transfer or adoption. Foster homes free up kennels without needing new space, and adoption is one of the main ways cats leave. Location isn't the lever: Long Beach is almost all of the volume.

## Limits

- **It describes the past.** The data stops in September 2023 and may not match how the shelter runs today.
- **It's not cause and effect.** It shows patterns, not why they happen or whether a program would work.
- **Visits, not animals.** The same animal can show up more than once.
- **Intakes aren't space.** I counted how many animals come in, not how long they stay.
- **Sensitive outcomes.** Euthanasia is part of this data. The difference between dogs and cats isn't proof of unfair treatment.

## Taking it further

This started as course work, so it stops at describing the data. To make it strong enough to back a funding decision, I would add:

1. **Length of stay**, the days between intake and outcome, since space depends on how long animals stay.
2. **Shelter days by animal and outcome**, to see which animals and outcomes use the most kennel time.
3. **Seasons split by animal, month by month**, to see whether the summer peak is driven by cats or dogs.
4. **Full years only (2017–2022)**, so the partial 2023 doesn't undercount fall and winter.
5. **A kitten check**, using the under age or weight intake condition by month.
6. **Talking to the shelter** about costs, foster capacity and what staff already know.

## Run it yourself

1. Install the packages: `pip install -r requirements.txt`
2. Open `Workbooks/long-beach-animal-shelter.ipynb` and run all cells. The data file is included in `Data/`.

```
long-beach-animal-shelter/
├── README.md
├── requirements.txt
├── Data/
│   └── animal-shelter-intakes-and-outcomes.csv
└── Workbooks/
    └── long-beach-animal-shelter.ipynb   the full analysis
```

**Data:** City of Long Beach. Animal Shelter Intakes and Outcomes, January 2017 to September 2023. Long Beach Open Data Portal ([archived copy](https://web.archive.org/web/20230929001208/https://data.longbeach.gov/explore/dataset/animal-shelter-intakes-and-outcomes/information/)).
**Tools:** Python, pandas, NumPy, matplotlib, seaborn

## Background and AI disclosure

This started as an exploration I did in a UW data science course (IMT 573). I reorganized that work around one decision and added the recommendation and next steps. All of the code is code I wrote for that course work.

I used Claude (Anthropic) to help restructure the notebook around the decision, and to draft the write-ups and this README from my original notes. The analysis, code and conclusions are my own.
