## Research Aim : 
Understand the evolution from 1995 to 2022 of databases creations and discontinuations.

## Research questions: 

1. What is the evolution over time of the number of new databases published each year?

**Hypothesis** : IT IS BELIEVED THAT, AS TECHNOLOGY ADVANCES AND BECOMES MORE ACCESSIBLE, THE NUMBER OF RESEARCH PROJECTS WILL INCREASE AND CORRESPONDINGLY THE NUMBER OF PUBLICATIONS OF AFOREMENTIONED RESEARCH

**Methods** : TO CONFIRM/DISPROVE THE HYPOTHESIS, THE TEAM SEPARATED THE THE PUBLICATIONS BY YEAR AND TALLIED THE NUMBER OF PUBLICATIONS

**Potential visualizations**: FIG 1. IS A GRAPH THAT SHOWS THE RISE AND FALL OF THE NUMBER OF PUBLICATIONS WITHIN EACH YEAR CONFIRMING THE TEAMS HYPOTHESIS
___________
FIG 1:

file:///C:/Users/nurud/Downloads/FIG%201.(1).png
____________________________________________________________________________________
2. What is the evolution over time of the number of databases discontinued each year?

**Hypothesis** : IT IS HYPOTHESIZED THAT NUMBER OF DATABASES THAT ARE DISCONTINUED IS DECREASING

**Methods** : WITHIN THE PROVIDED DOCUMENT ONLY 845 DATABASES WERE DISCOUNTED FROM 2282 DATABASES, WHICH MEANS THAT 1437 STILL AVAILABLE  

**Potential visualizations**: PIE PLOT 
______________________________________________________________________________________
3. NAR requires published databases to be maintained for at least 5 years after publication. For databases that are currently discontinued, how long were these databases were available ?

**Hypothesis** : 51 DATABASES WERE OPERATIONAL FOR ONLY A FEW MONTHS, HOWEVER IN THE COMING YEARS, THE LENGTH OF TIME INCREASED,  MORE THAN 60% OF 2282 ENTRIES ARE STILL AVAILABLE, INDICATING THE AVERAGE RUN TIME IS 26 YEARS

**Methods** : TABULATED THE LENGTH OF TIME BETWEEN PUBLISHING DATE AND LAST KNOWN AVAILABILITY

**Potential visualizations**: BAR GRAPH
~~~~~~~~~~~~~~~~~~~~
## Dataset description:

2282 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- last_accessible_year : If the database is not accessible in 2022, date of the last accessible year archived in the wayback machine
