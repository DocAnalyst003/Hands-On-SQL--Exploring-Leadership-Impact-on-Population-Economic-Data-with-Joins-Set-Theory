# 🔗 Hands-On SQL: Exploring Leadership Impact on Population & Economic Data with Joins, Subqueries, & Set Theory


## 📖 Project Motivation
Every Relational database contains multiple datasets, where most of them are connected to each other via a key(common unique value in each dataset e.g ID). Knowing how to join tables in such a database and combine data for analysis is a necessity for any data nerd. This is why I chose to spend time on this section and do this mini project to master how to relate datasets in a database via joins, basic queries, and set theorems. 

This project focuses on a minor analysis of worldview leadership, population, and economies data going back to 2015. The database includes tables like leaders (id, name, country_code, term_start, etc.), countries (code, name, continent, etc.), populations (country_code, year, population, etc.), and economies (country_code, year, gdp, etc.).  

I practiced joins, basic queries, and set theory to combine and analyze this data, understanding how leadership terms align with economic and population trends, such as gdp per leader era or population changes under specific leaders.

## 🎯 Learning Objectives

- Understand why joins are necessary in SQL and relational databases: Joins allow querying data from multiple tables by linking them on common fields, enabling comprehensive analysis in normalized databases where data is spread to avoid redundancy.
- Master basic queries for data retrieval and filtering.
- Apply set theory operations to combine or compare result sets.
- Use subqueries for nested logic.

![header 2](https://github.com/user-attachments/assets/609d1139-b7f8-4452-9165-90d21c88b2a8)


## 📂 Database Schema

Datasets:

- [Leaders](Leaders)  
- [Countries](Countries)
- [Cities](Cities)
- [Populations](Populations)  
- [Economies](Economies)
- [Languages](Languages)
- [Currencies](Currencies)

### Leadership schema with Datatypes
<img width="1147" height="577" alt="leadership_schema" src="https://github.com/user-attachments/assets/c2403359-ce2f-43f7-9041-4fc571af8a03" />


## 🛠️ Tools & Environment

- PostgreSQL dialect  
- Online SQL editor (DataCamp Learning Platform)

## 🔄 Detailed Exercises Breakdown

### Joins

**Why necessary in SQL and relational DB:** Joins are essential to combine data from multiple tables based on related columns, allowing analysis of relationships in normalized relational databases where data is split to minimize duplication.

#### **INNER JOIN**  

<img width="694" height="406" alt="inner_join_two_columns" src="https://github.com/user-attachments/assets/f02d5a0c-432a-48df-bcda-2abd09d32026" />

**What it is**: Returns only **matching rows** from **left and right tables**.  
**When to use**: When you need complete matches (no NULLs in joined fields). 
**Output**: Intersection of left and right tables on join condition.  
**What I wanted to achieve**: Link cities to countries to get cities per country
**How I did it**: Joined on country_code (ON cities.code = countries.code), using similar fields for linkage.  
 
<img width="1131" height="835" alt="Inner_join_cities_country" src="https://github.com/user-attachments/assets/7dd0dc8b-8b35-46ec-9d33-3a2c01cf871b" />


To further challenge myself, I decided to join languages dataset to the countries dataset and later filter for countries speaking 'Bhojpuri'.


<img width="1131" height="833" alt="inner_join_f_practice" src="https://github.com/user-attachments/assets/fa66397b-cbc0-4ba2-bf88-0bad21637953" />

From this query, I noted that two countries, Nepal and Mauritius speak Bhojpuri. 

To fully master this join and work on my aliasing, I joined the countries and the economies datasets to get data on the inflation rate. From this query, I got 368 rows. 

<img width="1129" height="835" alt="inner_join_alias" src="https://github.com/user-attachments/assets/228ce9d9-d5a8-4853-b75b-9552abec01f7" />

I noticed that this resulted in duplicates, so to limit the dataset and remove duplicates I added filters that ensured the data would output results based on countries code and languages code in 'Pakistan' and India only. 

<img width="1129" height="831" alt="inner_join_no_dupes" src="https://github.com/user-attachments/assets/cd203d94-2078-4493-b707-b65ca91e82b5" />

From this, I noted that there are about 25 languages spoken in Pakistan and India. 

#### **LEFT OUTER JOIN**  

<img width="1025" height="375" alt="left_join2" src="https://github.com/user-attachments/assets/a928a099-e7bc-41fc-b32a-a130fea376bf" />

**What it is**: Returns all left table rows, matching right where available (NULLs otherwise).  
**When to use**: To keep all left data and identify missing right data. **Output**: Left table full, right partial.  
**What I wanted to achieve**: All countries with optional gdp_percapita data to spot gaps in 2010.  
**How I did it**: LEFT JOIN countries and economies on country_code.  

To practice on the use of LEFT JOIN, I joined the whole of the countries dataset to the economies dataset using the CODE, and then filtered the dataset to gdp_percapita values for the year 2010

<img width="1125" height="831" alt="left_join_fields" src="https://github.com/user-attachments/assets/7a268d62-3c77-4c27-ac32-d6462ea7c107" />

To further challenge myself, I decided to build my LEFT JOIN skill by analyzing for the avg_gdp_percapita in 2010 per region and output only the top 10 records as shown below.

<img width="1135" height="693" alt="left_join_complex" src="https://github.com/user-attachments/assets/429bd8b1-f74f-4317-91d0-31b1e684c321" />

**Deduction**; Western Europe had the highest avg_gdp of 58130.96 among 
the regions.


#### **RIGHT OUTER JOIN**  
<img width="1022" height="370" alt="right_join2" src="https://github.com/user-attachments/assets/b5a2d7bc-554f-4e80-90b2-d99911b6b3d3" />

**What it is**: Returns all right table rows, matching left where available.  
**When to use**: To prioritize right table completeness. Output: Right table full, left partial.  
**What I wanted to achieve**: All languages with optional countries data to analyze where each language is spoken.  
**How I did it**: RIGHT JOIN languages and countries on country_code.  
<img width="1137" height="833" alt="right_join" src="https://github.com/user-attachments/assets/8afb0b71-c7e4-403d-9a4b-14c188438e20" />


#### **FULL OUTER JOIN**  
<img width="1021" height="371" alt="full_join2" src="https://github.com/user-attachments/assets/6ab0ca02-50fe-4e59-9ba1-50d0b285fa1c" />

**What it is**: Returns all rows from both tables, with NULLs for non-matches.  
**When to use**: To see full mismatches. Output: Union of left and right with matches merged.  
**What I wanted to achieve**: Complete view of countries, code, region, and their currencies
**How I did it**: FULL JOIN countries and currencies on country_code and limit my query results to 'North America'.  
<img width="1127" height="833" alt="full_join" src="https://github.com/user-attachments/assets/c6082de1-e983-4dd3-b331-228f633af5ea" />


#### **CROSS JOIN** 
<img width="774" height="779" alt="cross_join" src="https://github.com/user-attachments/assets/5e3c9096-6406-44a6-baa0-4751536d6f21" />

**What it is**: Cartesian product, **no** ON condition.  
**When to use**: When there is a need to obtain all combinations. 
**Output**: Every left row with every right row.  
**What I wanted to achieve**: Identify what languages could possibly be spoken in India and Pakistan
How I did it: CROSS JOIN countries and languages.  
<img width="1131" height="835" alt="cross_join_languages" src="https://github.com/user-attachments/assets/ae625dd5-b917-421a-b3be-08db00db4f73" />

**What I deduced**: There are atleast 50 languages that could be spoken in India and Pakistan

#### **SELF JOIN**
<img width="1129" height="827" alt="self_join" src="https://github.com/user-attachments/assets/09819fa7-cc79-4a43-b1c9-d41a703b455b" />

**What it is**: Join table to itself with aliases.  
**When to use**: For intra-table comparisons. 
**Output**: Paired rows from same table.  
**What I wanted to achieve**: Compare population sizes in same country for term overlaps.  
How I did it: SELF JOIN populations as p1 and p2 on country_code, 


### Set Theory
<img width="1366" height="770" alt="venn" src="https://github.com/user-attachments/assets/1ca54691-986d-4e6a-8b51-fb56d678f5c1" />

**Why necessary in SQL and relational DB:** Set operations allow vertical combination or comparison of query results, treating them as sets for union, intersection, or difference.
This is useful in relational DB for data reconciliation or merging without joins.

#### **UNION** 
<img width="727" height="492" alt="union" src="https://github.com/user-attachments/assets/82e456ca-9fe7-4a2e-866a-08c066076190" />

**What it is**: Appends results (removes duplicates).  
**When to use**: Merge similar data. 
**Output**: Combined unique rows.  
**What I wanted to achieve**: To obtain income group and gross savings per country and year. 
**How I did it**: SELECT all fields from economies2015 and unite it with all fields from economies2019

<img width="1131" height="831" alt="union_practice" src="https://github.com/user-attachments/assets/0c11318a-957a-4c8d-bd8b-81d9300472f3" />


#### **INTERSECT**  
<img width="1143" height="630" alt="intersect_two_columns" src="https://github.com/user-attachments/assets/09cdfac1-3842-4172-b7a4-247c889e0cf5" />

**What it is**: Common rows.  
**When to use**: Find overlaps. 
**Output**: Intersection.  
**What I wanted to achieve**: To identify all cities with the same name as a country
How I did it: SELECT name FROM cities INTERSECT SELECT name FROM countries.  
<img width="1129" height="831" alt="intersect" src="https://github.com/user-attachments/assets/0312cfc5-c4fe-4778-a486-5262fd45c6c8" />

**What I deduced**: Only Singapore shares the same city name as the country. 

Intersect looks quite similar to Inner Join but they are quite different. Below is a visual that shows their difference. 
<img width="1213" height="613" alt="join_vs_intersect" src="https://github.com/user-attachments/assets/9a5a5f2d-fca0-4bdf-84e1-768b8a0de036" />
**What I deduced**: That though they look similar, Intersect displays rows that appear EXACTLY THE SAME in both query results while Inner Join displays which rows from two tables MATCH based on a condition. **Thus, Inner Join can produce DUPLICATES but Intersect does not produce duplicates but only UNIQUE rows existing in both queries. **
#### **EXCEPT**  
<img width="726" height="384" alt="except" src="https://github.com/user-attachments/assets/be92e917-534a-48ca-bd5e-e11b5279f0e1" />

**What it is**: Rows in first not in second.  
**When to use**: Find differences. 
**Output**: Difference set.  

#### **UNION ALL** 

<img width="690" height="558" alt="union_all" src="https://github.com/user-attachments/assets/6f726819-c07a-4783-a6e2-13402a1c09dc" />


**What it is**: Appends results (plus duplicates).  
**When to use**: Merge similar data including duplicates. 
**Output**: Combined all similar rows.  
**What I wanted to achieve**: To obtain all country codes and year from both datasets. 
**How I did it**: SELECT all fields from economies and unite it with all fields from populations.
<img width="1125" height="823" alt="union_all_practice" src="https://github.com/user-attachments/assets/8d58e140-b040-48c7-b222-9073ae041759" />


### Subqueries

**Purpose:** Nest for dynamic logic.

#### **Subquery in WHERE**  
**What it is**: Filter based on nested result.  
**When to use**: Conditional on aggregate. 
**Output**: Filtered main query.  
**What I wanted to achieve**: Get records of all data from the populations dataset in 2015 where the life expectancy was more than 1.15 of the average life expectancy.  
**How I did it**: I added a nested WHERE query to get the average life expectancy values that would form part of the conditional WHERE part. 

<img width="1125" height="833" alt="subquery_where" src="https://github.com/user-attachments/assets/9934ce84-62b6-47a0-9bcb-acc43fd4a332" />

**What I deduced**: Only 10 countries had a life expectancy that was more than 1.15 of the average life expectancy. I noted the common feature among the countries is that they were all first world countries. 

To further master the use of nested WHERE subqueries, I set a challenge for myself to deduce how many CAPITAL CITIES were in the cities dataset. To do this, I noted that capital cities are only mentioned in the countries dataset, but since the same capital cities were in the cities dataset, I could filter the output obtained from the cities dataset by only picking names in cities dataset that appeared on the capital field in the countries dataset as shown below. 

<img width="1131" height="833" alt="subquery_where_2" src="https://github.com/user-attachments/assets/dc6ebf37-5ed8-4c02-8884-726a753cc667" />

**What I deduced**: There are 66 unique capital cities in the Cities Dataset. 

#### **Subquery in FROM**  
**What it is**: Derived table.  
**When to use**: Pre-aggregate when you want to avoid using JOINs.  
**Output**: Main query on virtual table.  
**What I wanted to achieve**: Join countries dataset with count of languages records from language dataset as a subquery.  
**How I did it**: As part of the FROM command, I nested a subquery which I aliased as sub to calculate the count of all records in the languages dataset aliased as lang_num and grouped the results on country_code to get the total count of languages used per country. I could then use the code in this subquery to join it to the countries dataset query to get the country names as part of the output as shown below. 

<img width="1133" height="837" alt="subquery_from" src="https://github.com/user-attachments/assets/b00f2b4b-567b-4147-9d09-c6f99edffa5f" />

**What I deduced**: All the top 3 countries (Zambia, Yeltyop' iya, and Zimbabwe) are African countries where diversity in language is quite normal. 

#### **Subquery in SELECT**  

**What it is**: Per-row calculation.  
**When to use**: When you need correlated values in different datasets, even when they are aggregations like Count, Average... 
**Output**: Additional field from another dataset.  
**What I wanted to achieve**: To obtain the count of cities per country.
**How I did it**: I used the countries dataset to get the name of countries and noted that I could only get the concise list of cities from cities dataset. So, I introduced the count of (cities.name) as part of the SELECT command. I then joined the two dataset with a left join to ensure I could get all the countries values with optional cities value (i.e null values where no cities available).   The concise query is shown below; 

<img width="1129" height="829" alt="Subqueries_select" src="https://github.com/user-attachments/assets/f64a3627-d8d3-4fc1-8aa1-98d2cc28428e" />

**What I deduced**: Countries known to be very populated i.e China, Japan, India, and Brazil have the highest number of cities (more than 10 cities).

##### CHALLENGES
I decided to challenge my understanding of nested subqueries by trying to solve two problems; 
A. I wanted to identify the country_code, inflation rate, and unemployment rate of countries/places where the government form was either a monarchy or a republic in 2015. 
  To do this, I identified that the data I would need is in economies and countries datasets. Below is the query I wrote;

<img width="1127" height="831" alt="Subqueries_practice" src="https://github.com/user-attachments/assets/d62980c2-27c7-49d7-83f0-d57e01b8a85b" />
**What I deduced**: There are atleast 124 states that have either the republic or monarchy government form. I noticed that in 2015, Lebanon had no unemployment rate values and had the least inflation rate. In fact, the prices of items was decreasing with time as their currency gained value. 

B. To further challenge myself, I wanted to do a complex query that would help me see the top 10 capital cities in continenets like Europe or like America that had a value in the metroarea_pop, and have the highest city_percapita value. Below is the query I wrote; 
<img width="1133" height="831" alt="Subqueries_challenge_2" src="https://github.com/user-attachments/assets/1c4dd81c-7f7e-4b45-b1f6-e74ddbe541c1" />

## 🏁 Key Takeaways And Conclusions

Understanding how to relate datasets that are relational in a relational database is a requirement for any SQL data nerd. Thus, mastering how to use Joins, Subqueries, and Set theories like Union, Union All, Intersect, and Except is necessary. 
