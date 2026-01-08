
# Nataliia-python-practical-task

 This following project is an individual task to check my understanding of how to use Python.
 

## Project Instructions
You are a Data Analyst applicant at GlobalTech, a company which contracts for data analysis 
with government departments. As part of your application process, you have been provided 
with population statistics, and asked to answer the 5 questions below using Pandas for data 
manipulation and Matplotlib for visualisations where applicable.

Questions:
1. How many countries had no recorded population data (0) for the year 2000? List these countries along with their regions.

2. Calculate the total population for all African countries in 2010. Create a bar chart showing the population distribution across African countries in 2010. 

3. Determine the average population of countries in South America for the year 2000. Highlight countries with populations above and below this average. Include the lists in your analysis. 

4. Identify the countries with populations exceeding 1000 million in 2007. Create a bar chart or scatter plot to display all countries' populations in 2007, marking those above 1000. 

5. Calculate the total population growth in Europe between 2000 and 2010. Identify the top 5 European countries by population growth during this period, and create a line plot showing the population changes of these countries from 2000 to 2010.
## Answers
Countries with No Population Data in 2000

59 countries had no recorded population data in 2000. The full list can be found in ![The list of countries without population data](files/No_recorded_population_in_2000.csv)


Total Population of Africa in 2010

The total population of African countries in 2010 was 991.0 mln
![Bar chart of African population in 2010](images/population_distribution_Africa_bar.png)

Average Population in South America (2000)

The average population of South American countries in 2000 was 24.5 mln. However, there were countries with population higher than average, as you can see in ![The list of countries with higher population](files/SA_countries_with_high_population.csv)
whereas other countries had population lower than average, as shown in ![The list of countries with lower population](files/SA_countries_with_low_population.csv)

Countries with Population > 1000 Million (2007)

Countries with population more than 1000 mln in 2007 were China(1310 mln) and India (1124 mln). These numbers make a dramatic difference to the populations of other countries in the world, as you can see from ![Scatter graph of world population distribution](images/world_population_2007_scatter.png)

Population Growth in Europe (2000–2010)

The total European population in 2000 was 714 mln, but decreased by 8 mln and constituted 706 mln in 2010.

The only countries that showed population growth in that decade were Spain(6 mln), France(4 mln),United Kingdom(3 mln), Sweden/Italy/Netherlands/ireland (1 mln each). The increase in population was not dramatic, as you can see from ![the line plot of population growth for these countries between 2000 and 2010](images/population_growth_europe.png)

## Script
import pandas as pd
import matplotlib.pyplot as plt

data = pd.read_csv('population.csv')
dataF=pd.DataFrame(data)
print(dataF.head())
print(dataF.info())
print(dataF.isna())

# 1) How many countries had no recorded population data (0) for the year 2000? 
# List these countries along with their regions. 

no_rec_pop=dataF[(dataF['population']==0) &(dataF['year']==2000)]
result=no_rec_pop['country name'].count()
print(result)
print(no_rec_pop)
list= no_rec_pop.iloc[:,4:6]
print(list)
list.to_csv('No_recorded_population_in_2000.csv')

#2) Calculate the total population for all African countries in 2010. 
# Create a bar chart showing the population distribution across African countries in 2010. 
African_pop=dataF[(dataF['continent']=='Africa') & (dataF['year']==2010)]
population_total=African_pop['population'].agg(['sum'])
print(population_total)

African_pop_clean=African_pop[African_pop['population']>0]
print(African_pop_clean)

countries=African_pop_clean['country name']
population_nb=African_pop_clean['population']
plt.barh(countries, population_nb)
plt.xlabel('population')
plt.ylabel('country')
plt.title('Population distribution across Africa in 2010')
plt.tight_layout()
plt.show()

#3) Determine the average population of countries in South America for the year 2000. 
#Highlight countries with populations above and below this average. Include the lists in your analysis.
SA_pop=dataF[(dataF['continent']=='South America') & (dataF['year']==2000)]
SA_pop_avg=SA_pop['population'].agg(['mean'])
print(SA_pop_avg)
SA_pop_high=SA_pop[SA_pop['population']>24.5]
print(SA_pop_high)
SA_pop_high.to_csv('SA_countries_with_high_population.csv')
SA_pop_low=SA_pop[(SA_pop['population']<24.5) & (SA_pop['population']>0)]
print(SA_pop_low)
SA_pop_low.to_csv('SA_countries_with_low_population.csv')


#4) Identify the countries with populations exceeding 1000 million in 2007. 
#Create a bar chart or scatter plot to display all countries' populations in 2007, marking those above 1000. 
high_pop_countries_2007=dataF[(dataF['population']>1000) & (dataF['year']==2007)]
print(high_pop_countries_2007)
dataF_clean=dataF[(dataF['population']>0) &(dataF['year']==2007)]
newdf=dataF_clean.sort_values(by= ['population'])
print(newdf)
countries2007=newdf['country name']
population2007=newdf['population']

plt.scatter(x=countries2007, y=population2007, s=newdf['population']*10, alpha=0.3)
plt.xticks(rotation=90)
plt.tight_layout()
plt.show()

#5)Calculate the total population growth in Europe between 2000 and 2010. 
# Identify the top 5 European countries by population growth during this period, 
# and create a line plot showing the population changes of these countries from 2000 to 2010. 
europe_pop=dataF[(dataF['continent']=='Europe') & (dataF['year'].isin([2000, 2010])) & (dataF['population']>0)]
europe_pop_2000=europe_pop[europe_pop['year']==2000]
europe_pop_2000 = europe_pop_2000.rename(columns={'population': 'population_2000'})
europe_pop_2000_total=europe_pop_2000['population_2000'].agg(['sum'])
print(europe_pop_2000_total)
europe_pop_2010=europe_pop[europe_pop['year']==2010]
europe_pop_2010 = europe_pop_2010.rename(columns={'population': 'population_2010', 'B': 'Y'})
europe_pop_2010_total=europe_pop_2010['population_2010'].agg(['sum'])
print(europe_pop_2010_total)
print(europe_pop_2010_total - europe_pop_2000_total)

merged_europe_pop = pd.merge(
    left=europe_pop_2000,
    right=europe_pop_2010,
    how="inner",   
    on="country name"
)

print(merged_europe_pop)
merged_europe_pop.drop(['id_x','year_x','continent_x', 'id_y', 'year_y',
                'country_id_y','continent_y'], axis=1, inplace=True)
merged_europe_pop['population_growth'] = merged_europe_pop['population_2010'] - merged_europe_pop['population_2000']
print(merged_europe_pop)
growth_sorted=merged_europe_pop.sort_values(by='population_growth', ascending=False)
highest_growth=growth_sorted.iloc[0:7]
print(highest_growth)

years=[2000,2010]
Spain_p=[40,46]
France_p=[59,63]
UK_p=[59,62]
Sweden_p=[8,9]
Italy_p=[57,58]
Netherlands_p=[15,16]
Ireland_p=[3,4]

plt.plot(years,Spain_p,label='Spain')
plt.xlabel('Population number')
plt.ylabel('Year')
plt.title('Population growth in Europe between 2000 and 2010')

plt.plot(years,France_p,label='France')
plt.plot(years,UK_p,label='UK')
plt.plot(years,Sweden_p,label='Sweden')
plt.plot(years,Italy_p,label='Italy')
plt.plot(years,Netherlands_p,label='Netherlands')
plt.plot(years,Ireland_p,label='Ireland')
plt.legend()
plt.show()

## Key takeaways

The population in the world remains unevenly distributed. Other countries are dwarfed in comparison with India and China, each of these countries has more population than entire continents of Africa or South America.

In Africa, there is great contrast between Nigeria and other countries, with even closest competitors (Ethhiopia, Egypt and Congo) reaching only slightly more than half of its population.

In South America, Brazil has the highest population numbers, with almost 5 times more people than its nearest rival, Colombia, and almost 60 times more than the country with the lowest recorded population, Uruguay.

Contrary to common opinion, European population decreased between 2000 and 2010, with only 7 countries showing population growth, and that quite insignificant, and the rest of the continent either showing no change in population numbers, or losing their population.

However, we need to keep in mind that the analysis was limited to the available data, and quite a lot of countries all over the world still have population records missing.

Further exploration could provide more insights, in particular it would be informative to consider the data on population density and GDP of countries and find any correlations there with the population numbers.
It would be beneficial to see the demographic data for Europe to understand the impact of migration vs birthrates on population growth and decrease.
