Oddly enough for two of the leading Business Intelligence tools - [SAP business object](https://mindmajix.com/sap-bodi-interview-questions), the more traditional BI powerhouse and Tableau the new kid on the block rising steadily - there is not much literature comparing the two. In a sense I can see why since while the two tools belong in BI space they are entirely different in their approach, architecture, licensing, typical clientele etc. Plus Business Objects is considered a full blown BI tool(with SAP Lumira as Tableau's competitor - a tool that never really took off)  while Tableau positions itself as a Data Discovery tool primarily.  That said we are in the process of leveraging both at my organization and hopefully this post can help other BI evangelists as well as prospective customers looking for best solutions.

Disclaimer - Although my experience with Business Objects is pretty extensive, with Tableau it is more rudimentary. So do take my feedback with that backdrop. So without further adieu here goes.

Versions compared : SAP Business Objects XI 4.1 SP7. Modules covered - Web Intelligence & Designer. Tableau Desktop 9.3

1) Architecture: Business Objects engine is built on ROLAP(Relational Online Analytical Processing) architecture. What it means is that Business Objects does not store data, it works off data stored (typically in a Data warehouse) and works off it. Tableau works on in-memory architecture where the data connection can be live, or in form of extract, that is leveraged for analysis. In-memory is a bit like cube (or MOLAP) architecture of yesteryears.

End users access Business objects via browser(mostly, although desktop version is available) while Tableau is more of a Desktop application where the end result can be pushed to end user (consumed via Desktop or free reader). There are other means as well including embedding on Websites, linking etc. but broadly speaking these are the popular methods.

2) Metadata Management/Data Governance: Business objects uses a semantic layer called Universe. The business rules are defined here including table joins, object definitions, pre-defined filters, list of values, hierarchies etc. This is probably Business Objects biggest strength ensuring a true self-service environment while still adhering to data governance and security.

Tableau has a bit of catching up to do in this area. It does allow tables to be joined and relationships to be created, and also leverage custom SQL. But initial experience has been less than flattering. Also just by Desktop architecture there is a risk that data governance is always going to be a bit of challenge, unless closely watched.

3) Data Pull: Oddly enough as unflattering Tableau's metadata layer is, its data pull is pretty fantastic. To test out I tried pulling a 10 million record using Tableau Desktop, Web Intelligence and Oracle SQL plus. Tableau was quickest to pull it. When you are dealing with large volume data, which is true every time today, this is a huge plus.

4) Getting to data: Business Objects semantic layer (Designer) is pretty easy to build and maintain (although it can get pretty complicated based on the deployment as well). It can save end users lot of hassles in terms of understanding data architecture while also maintaining standard rules. Tableau analysts will need to have a basic understanding of corporate data assets and ability to write SQL. If not, they have to depend on team of database developers to write for them.

5) Data blending: Tableau's Desktop architecture allows data blending very easily. An analyst can easily integrate data from a relational table (traditional Data warehouse), with data pulled from 3rd party (Google Analytics, Sales Force etc), with corporate spreadsheets etc. This allows the Analysts to have quick turn around without waiting on all data to be in-house.

Business Objects strength in 4) becomes a weakness here as WebIntelligence can read off Universe only (and Excel spreadsheet but the user has to be using Java applet mode). if the data does not exist in DW it can not be accessed. There are workarounds for this (create a new universe based on Sales force data using connectors, for example) but it is not as flexible.

6) Self-Service: One of the key expectation of Business Intelligence tool is ability to provide self-service. Business Objects allows self-service in a very intuitive manner. End users can learn the tool fast and build reports rather quickly. The time to value is truly dependent on the semantic layer (universe) design.

I found myself struggling with Tableau here. The report (worksheet) building is rather easy and intuitive but the issue is getting to the data. Unless you know exactly what you need, and have the extracts and/or live connections built that way, it is difficult to answer every question.

7) Charting/Visuals: This may be one of the key reasons why you are here. Yes Tableau scores hands down here. Not only in terms of ease of use to visualize but also doing simple things (knowing which chart type to use and when). It is very easy to customize the chart (text box, updating chart axis etc.) and can really cut down development lifecycle.

Probably single biggest area of improvement for Business Objects. Its charting still remains sub par.

8) Analytical functions: Web Intelligence has a very rich calculation engine that allows end users to create very complicated formulas. Tableau calculation engine is robust but it does take a while to understand how table calculations works (I am still learning). A lot of this also has to do with how the two tools get to data. Tableau stores data at a row level and so when you define a formula with Count function (for example), you may also have to check to use CountD (count Distinct). Business Objects groups rather seamlessly and so this is often not an issue.

Tableau provides very easy access to create Trend Lines, Average, Percentile etc. This can be very useful if you are wanting to quickly project/forecast where you are heading. I found this very useful in Tableau.

9) Dashboard: I find both tools to be unflattering here. Business Objects sells other tools (Xcelsius, Design Studio) for this purpose while Tableau does have Dashboarding capability but its template based approach left me lackluster.

10) Mobility: Although a buzz word today, this is also a pet peeve for all BI evangelists, and perhaps of other technologies too. The primary reason being a total lack of standard in Mobile space. What works on one device does not work on other. And while iOS is all the rage today nobody knows what future holds (remember Blackberry). Hence I am skipping this one for now. Sorry.

11) Agility: Tableau is much more agile here, partly because it is still on way to maturity and also that it is build on fairly recent architecture, this allows it to adopt new technologies very well. Case in point, the recent integration with Narrative Sciences, which will allow a Tableau visualization to be narrated in common language. This is definitely a fascinating phenomenon in the Siri-era.

Bottomline: So which of the two is better? Depends. If you are a large enterprise with sensitivity on data governance, data accuracy, data security, standard pre-defined reporting while providing robust self-service and long term ROI go the SAP Business Objects route. If you want short and quick time to value, if data blending is a major ask, or solving quick analytical challenges, and of course data discovery go Tableau. You may also, budget permitting, get both tools snd really build out a top analytical environment as they can be very suuplementary.

Whichever you pick do remember that in the end it is not the tool who will change the analytical fortune of your Enterprise, but who will you put behind those tools. The human resource would be the most critical factor. But then you probably knew that already, didn't you.

Good luck!