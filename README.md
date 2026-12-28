# AirBnb Listing Analysis

Paris brought in new rules for short-term rentals in 2015. I used Python to go through 64,690 Paris Airbnb listings and see what changed. New hosts peaked that year, then dropped 27% the next. Elysee is the most expensive neighbourhood, at about €211 a night.

[View the project page](https://gambal2.github.io/airbnb-listing-analysis/).

![AirBnb Listing Analysis](AirBnb_Listing_Analysis_Thumbnail.png)

## The project

This guided project looks at Airbnb listings in Paris and asks two things: what a night costs in each neighbourhood, and what happened to new hosts and prices around the 2015 regulations.

The full file has 279,712 listings from ten cities. Paris is the biggest, with 64,690. I cleaned and grouped the data with pandas in a Jupyter notebook, then charted it with Matplotlib.

New hosts climbed every year up to 2015 and hit 12,147. A year later there were 8,871, and by 2018 just 4,294. Prices went the other way, though not smoothly. Listings from hosts who joined in 2015 average €104 a night, against €138 for hosts who joined in 2018.

That fits the idea that the rules put new hosts off, but I can't prove it from this data. It's a snapshot from early 2021, so "price by year" means what a listing cost then, grouped by when its host joined. Hosts who had already left Airbnb aren't in it at all. And 2021 stops on February 7, so ignore the drop at the end of the charts.

I also built a project page with the code and results for each task, plus a map of Paris drawn from the listings' own coordinates.

**Tools:** Python, pandas, Matplotlib, Jupyter, HTML, CSS, JavaScript

## Objectives, tasks and how I solved them

### Objective 1: Profile & QA the data

**Import/Open the Listings.csv file**<br>
The file isn't valid UTF-8, so `read_csv` fails until you give it an encoding. I used `ISO-8859-1`. It has 279,712 rows and 33 columns.

**Cast any date columns as a datetime format**<br>
Only `host_since` is a date. I converted it with `pd.to_datetime`, which I needed later to group hosts by year.

**Filter the data down to rows where the city is Paris, and keep only the columns 'host_since', 'neighbourhood', 'city', 'accommodates', and 'price'**<br>
One `.loc` call does both. That leaves 64,690 listings and five columns.

**QA the Paris listings data: check for missing values, and calculate the minimum, maximum, and average for each numeric field**<br>
33 listings have no `host_since`, and nothing else is missing. Prices run from 0 to 12,000 with an average of 113.10. Listings fit 0 to 16 guests, 3.04 on average. Those zeros looked wrong, so I counted them: 62 listings have a price of 0, and 54 of those also fit 0 guests. I kept them, since they're under 0.1% of the data, and checked later that they don't change the answer.

![Listings in each city](screenshots/242.png)

### Objective 2: Prepare the data for visualization

**Create a table named paris_listings_neighbourhood that groups Paris listings by 'neighbourhood' and calculates the mean price (sorted low to high)**<br>
There are 20 neighbourhoods. Menilmontant is the cheapest at €74.94 and Elysee the most expensive at €210.54. Elysee still comes first if I drop the zero prices or use the median.

**Create a table named paris_listings_accomodations, filter down to the most expensive neighborhood, group by the 'accommodates' column, and add the mean price for each value (sorted low to high)**<br>
I let `idxmax()` pick the neighbourhood so I didn't have to type "Elysee" in. The mean goes from €79.52 for one guest to €212.10 for four.

**Create a table called paris_listings_over_time grouped by the 'host_since' year, and calculate the average price and count of rows representing the number of new hosts**<br>
I grouped by year and took the row count and the mean price. Each row is a listing, so a host with three listings counts three times. The 33 listings with no date drop out here.

### Objective 3: Visualize the data and summarize findings

**Create a horizontal bar chart of the average price by neighborhood in Paris**<br>
Elysee is well ahead at €211. Louvre is second at €175, then Passy at €161.

**Create a horizontal bar chart of the average price by 'accommodates' in Paris' most expensive neighborhood**<br>
Bigger places cost more, up to €971 for 14 guests. I wouldn't read much into the top end, because that figure comes from two listings. No size from nine guests up has more than 14.

**Create two line charts: one showing the count of new hosts over time, and one showing average price**<br>
Both start at 0 and have a line marking 2015. New hosts rise to that line and then fall for three years. Average price bottoms out in 2014 and drifts up from there (I'm ignoring 2008, which has four listings, and the partial 2021).

**Based on your findings, what insights do you have about the impact of the 2015 regulations on new hosts and prices?**<br>
New hosts were down 27% after one year and 65% by 2018, with a partial recovery in 2019. Average price was 33% higher for hosts who joined in 2018 than for those who joined in 2015, with dips in 2017 and 2019. The timing fits the regulations. A market that was simply filling up could look the same.

**BONUS: Create a dual axis line chart to show both new hosts and average price over time**<br>
I used `twinx()` to put price on the right-hand axis. From 2016 to 2020 the two lines move in opposite directions every year except 2017. Where they cross means nothing, since the scales have nothing to do with each other.

![Average price by neighbourhood](screenshots/243.png)

![New hosts and average price by year](screenshots/244.png)

![What changed after 2015](screenshots/245.png)

### Final question

**Which neighborhood in Paris has the highest average AirBnB listing price?**<br>
Elysee, at €210.54 a night across 1,768 listings.

### Project page

![Project page](screenshots/241.png)

## Files

| File | What it is |
|---|---|
| `Airbnb_Paris_Analysis.ipynb` | The full analysis, with outputs |
| `Listings_data_dictionary.csv` | What each column means |
| `index.html` | The project page |
| `Project_Writeup.md` | The write-up on its own |

## Run it

The listings file is about 158 MB, too big to keep here. Download the dataset from the link below, unzip it, and put `Listings.csv` in the same folder as the notebook.

```bash
pip install -r requirements.txt
jupyter notebook Airbnb_Paris_Analysis.ipynb
```

## Data

Airbnb listings and reviews for ten cities, from the [Maven Analytics dataset](https://maven-datasets.s3.amazonaws.com/Airbnb/Airbnb+Data.zip). This was a guided project.
