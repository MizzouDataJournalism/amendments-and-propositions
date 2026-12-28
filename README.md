# Amendments and propositions in Boone County, MO
*Methodology by Mariia Novoselia / Missouri News Network*

KBIA aimed to find out what brings people to the polls. Through interviews we found out that many Boone County residents were motivated to cast a vote in the 2026 general election because of the amendments on the ballot. We then posed the following question: When people show up to vote, which items do they vote on the most? 
### Obtaining data
We downloaded data files for every even-year November general election from 2006 to 2026 from the [Boone County Government](https://www.boonemo.gov/clerk/elections/results/?YEAR=2026#page-target) website. When available (2020-2026), we used CSV precinct results. For the other years, we downloaded PDF precinct results and used Claude to extract data from the PDFs into .csv files. We then verified the totals for each race to make sure all the numbers were extracted correctly by comparing the total number of votes for each candidate (or yes/no response) in the .csv file to that in the .pdf. 
### Calculations
Because each election in our analysis had a different turnout, we decided to compare ballot items based on the percentage of total ballots cast that they received, rather than raw vote counts. To get this percentage, first, we needed to get the total number of votes cast on each item. 

&emsp;*For an amendment or proposition, this meant adding all "yes" votes to all "no" votes.* 

&emsp;*For a race with candidates, we added the totals for each person running, including write-in candidates when applicable (for the 2024 presidential race, this meant adding up the total number of votes for Donald Trump, Kamala Harris, Chase Oliver, Jill Stein and write-ins).* 

Then, we divided the combined number of votes cast for a particular ballot item or race by the total number of ballots cast in the election. 

Through this analysis, we learned that not every voter can vote on every issue. For instance, interstate former residents may only [vote by absentee ballot for presidential and vice presidential candidates](https://revisor.mo.gov/main/OneSection.aspx?section=115.277). To account for this, we subtracted the number of interstate and/or intrastate and/or federal absentee ballots cast from the total number of ballots cast when doing calculations for items these groups were not eligible to vote on.  

See the full analysis in **scripts/year_by_year_analysis.Rmd**. The final product of this script is a .csv file (data/voter_pct.csv), which lists every ballot issue, the year it appeared on the ballot, and the percentage of votes it received.

The second script, **scripts/prettifying_flourish.Rmd** uses voter_pct.csv and prepares it for a Flourish visualization by writing out full titles for each ballot item. 
### Caveats and notes
Electoral districts do not always align with voting precincts. Races that this pertains to include U.S. House Representatives, Missouri House Representatives and Associate Commissioners. People who live in the same voting precinct can live in different U.S. House districts, for example. Therefore, rather than estimating the total number of votes cast in each U.S. House district, we decided to combine the total number of votes cast for all candidates in all districts for an office. 

&emsp;*For the 2026 U.S. House of Representatives race, this meant adding up the votes for Bob Onder, Bethany Mann, Jim Higgins and write-ins for District 3 and Mark Alford, Jordan Herrera, Thomas Holbrook and write-ins for District 4.* 

Doing this ensured that everyone who was included in the count of total ballots cast had a chance to vote on a U.S. representative. 

Our analysis only included races and measures which all Boone County voters could vote on. Local issues, such as Hallsville Proposition U in the 2024 election, were not included because not everyone who cast a ballot was eligible to vote on this measure. 

Some years in our analysis (2018, 2014, 2012 and 2008) included write-in totals for all races, which meant we could not include them in counts for specific offices. In all four cases, these write-ins make up less than 1% of the total number of ballots cast, so this should not be a significant skew of findings. 
