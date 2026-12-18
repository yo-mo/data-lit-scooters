# What tempo-spatial patterns can be observed in the E-scooters used in Tübingen? 

Jonas Emanuel Molz, Elham Shahrokhi, Victoria Lee Hampel​ 

Repository: [https://github.com/yo-mo/data-lit-scooters](https://github.com/yo-mo/data-lit-scooters)

**Hypotheses**:  
Tübingen has the second largest student population in Germany with university students making up around 34% of the city’s inhabitants [1]. According to Oostendorp et al 2022, the younger German demographic (aged 18 \- 29\) is the largest group of users of shared E-scooters at 43.5% [2]. 

We therefore stipulate that students are responsible for a significant proportion of scooter usage. A shift in student population in Tübingen could thus cause a noticeable change in the usage pattern of E-scooters in the area which is what we expect to happen during the winter break when a portion of students leaves Tübingen and returns thereafter. We hypothesize a decrease in overall usage during this time and usage being similar before and after (**H1**). 

In a similar vein, we expect that the usage patterns differ between weekdays and weekends during university lecture time. During the daytime (8:00h-18:00h) of weekdays we hypothesize that students use e-scooters to get from or to class as well as other university buildings such as libraries. Hence changes of e-scooter availability close to university buildings should follow the 2h rhythm of the start or end of those classes (**H2a**). Conversely, we expect scooter availability close to university buildings to remain mostly static during the winter break, on weekends with the exception of libraries open during this time, as well as during the evening and night of those weekdays if the university building is not in the proximity of the inner city  (**H2b**).

Finally, we suspect that the availability of alternative transportation affects the reliance on E-scooters.  We thus expect to see the largest peaks in usage within our collected data when buses are completely unavailable on Christmas Eve after 18:00h and on New Year's Eve after 21:00h (**H3**).

**Data source**:   
GovData  \- [https\://www\.govdata.de/suche/daten/gebundelte-daten-e-scooter-sharing-baden-wurttemberg3f93e](https://www.govdata.de/suche/daten/gebundelte-daten-e-scooter-sharing-baden-wurttemberg3f93e)   
Offered by MobiData BW, it  offers a feed of all major e-scooter providers containing the latest available location and battery level of every available scooter. 

Data is collected from this feed starting at 27.11.2026 21:00h at least every minute. Temporal resolution is limited by the update frequency of the scooter operators but is expected to be within 5 minutes [3].

**Planned analysis**: 

To quantify overall usage we will compare the number of available scooters at subsequent time-points checking that scooters reappear with a lower or equal battery level within a maximum time frame (say 1h). Fully charged e-scooters appearing or low-charge e-scooters disappearing, but not accounted for, presumably stem from rebalancing or maintenance performed by the scooter operators and are ignored. Otherwise we infer that at least one trip per difference has been taken. Using this estimate we plan to answer (**H1**) by testing for a difference in mean w.r.t.  the distributions of the number of simultaneously ongoing trips during the winter break and during university lecture time, similarly testing for (**H3**).  

To determine the number of available scooters close to university buildings, we will first identify common parking spots and then associate each group of university buildings with a polygon containing those yielding the number of available e-scooters per group of buildings. University buildings in the inner city will be ignored since they are in no-parking zones. We then test for (**H2a**) by comparing the availability per building group between time windows starting at the end of classes and lasting for 45mins as well as the remainder.

As a qualitative answer to our research question we plan to provide plots of the ongoing number of trips, availability per building group and a heatmap of available scooters over time.

**What results would prove us wrong:**

* H1: Stable unchanging patterns regardless of winter break/student presence  
* H2: No recognizable patterns even during university lecture time  
* H3: No peaks clearly outsizing the rest of our data


\[1\] “Tuebingen Wilkommen Broschüre.” *Tuebingen.De*, www\.tuebingen.de/Dateien/Broschuere\_auf\_Englisch.pdf. Accessed 17 Dec. 2026\.  
\[2\] Rebekka Oostendorp, Michael Hardinghaus, “Shared vs. private e-scooters: Same vehicle – different mode? Empirical evidence on e-scooter usage in Germany”, Transportation Research Procedia, 2023, [https\://doi.org/10.1016/j.trpro.2023.11.703](https://doi.org/10.1016/j.trpro.2023.11.703).  
\[3\] General Bikeshare Feed Specification. \-[https\://github.com/MobilityData/gbfs/blob/master/gbfs.md\#data-latency](https://github.com/MobilityData/gbfs/blob/master/gbfs.md#data-latency) 
