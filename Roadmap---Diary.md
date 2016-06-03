This is the Road-map of the project:

Intended is to document the thought process and the road-map of the project without being any technical documentation.

# Diary Log:
## December 2015

* 15.11.2015 - 15.12.2015
   * The first research proposal is finished! 
        * 1st Research proposal: https://docs.google.com/document/d/1qLDj-Zje-iMmThMh1-NZAizofXU32OGfd9xej7uXDj4
            
   * A Scraper was started with R and RCurl (waste of time!) and rvest
        * rvest: https://cran.r-project.org/web/packages/rvest/index.html
        * RCurl: https://cran.r-project.org/web/packages/RCurl/index.html

## January 2016
* 19.01.2016
   * Second meeting with Lessman (presentation of 1st research proposal. Feedback was twofold: on the one hand side the market calculating part came out to be quite interesting for Lessman, on the other hand side the data is not sufficient for the project.

   * Also, a Twitter fetcher was created in R with. It work but unfortunately it did not convince my Prof quite much. the original concept was batched. The data triangulation resulted to be not representative (1%) and would lead to another focus (de-anonymization) instead of Sentiment Analysis.
        * tweet_extractor: https://github.com/gralgomez/tweet_extractor

   * The current concept is to start with all reviews (??) and find out possible phenomena at the course choice. Mr Lessman suggested to not only lead SA on the reviews but then compare the with the demographics of the instructors. make a comparison of the features chosen at the main page/ presentation video and possibly to run a visual SA analysis on either the profile pictures and/or the videos.

* 26.01.2016
   * First version of the Scraper was created! First the IDE had to be chosen and PyCharm was the clear winner among all other IDEs for Python.
   * Bottom up approach: 
        * Stage 1: Starting scraping the informations on the first page: review, user_info (one course, one page)
        * Stage 2: Proceed with multi-pages in order to scrape all reviews and all informations (one course, all pages)
        * Stage 3: Fetch all courses pages and hope to apply same script for one course with regex (all courses, all pages)
   * Stage 1 (one course, one page)

* 27.01.2016

   * Last BeautifulSoup version: 4
       * New features: Fetching of head and body of HTML. Currently all reviews ca be extracted. The format of date has yet to be changed and also the review id has to be yet extracted. Both are tag attributes. Also utf8 coding should be stated globally and not locally.

* 29.01.2016 - 09.02.2016 [BREAK]

## February 2016
* 10.02.106
   * Thinking about the difference between Beautiful Soup and Srapy:
        * Scrapy: http://scrapy.org/
        * Nice Scrapy Tutorial: http://doc.scrapy.org/en/latest/intro/tutorial.html

        * BeautifulSoup: http://www.crummy.com/software/BeautifulSoup/bs3/documentation.html#Using%20tag%20names%20as%20members

   * I have been working until now with BeautifulSoup which is actually NO fetching library but rather a HTML parser which involves at the same time some (dis-)advantages. When remaining within the domain of an HTML document BeautifulSoup comes in very handy to extract and transform information. However in this case when fetching data on higher scale, Scrapy might be a better choice since it has many functionalities already built in that ease the process of fetching large amount of data.

   * I am a bit frustrated, since I have built the entire Stage 1 / 2 scraper with Beautiful Soup and current I am struggling with fetching the course list due to the inner structure of the Coursetalk site. I can only either fetch them based on the providers or the subject which will either ways lead to further iterations (and deep hierarchies) to fetch the data.

* 11.02.2016

   * Today I successfully launched the Coursetalk Spider in Scrapy. I am currently writing for the csv outcome to finish. If I succeed, I will soon have over 40 K courses however with no reviews. The next step to consider is if an integration between BeautifSoup and Scrapy makes sense or If the one source code should be converted into the other one. Time to write back to Shea and Prof Lessman with the good news! The Scrapy code was inspired by snowneji. See https://github.com/snowneji/Coursetalk_Spider.

* 14.02.2016

   * Happy Valentine's! I am still struggling with the "in-between storage" of the course reviews. My list index is out of range. I was thinking to re-make the second part with Scrapy.  

   * Currently all high-level for every course can be extracted including the URLs. With Beautifulsoup I can access each individual course and extract each review and user-data. Since I have more than 3-4 for loops the data storage got really messy... :(

   * Until now I have 67304 reviews for a total of 45543 courses. 38418 courses (~ 57%) have no reviews. Currently calculating the significance of the data proportion. 28886 courses with 67304 reviews can be processed.

   * *data: review_sum, null probability 0.5, X-squared = 1349.7, df = 1, p-value < 2.2e-16, alternative hypothesis: true p is not equal to 0.5, 95 percent confidence interval: 0.4254443 0.4329377, sample estimates: p: 0.429187* 

   * Slicing and Subsetting data with Python (Pandas lib): http://www.datacarpentry.org/python-ecology/02-index-slice-subset. Panda turned out to be a real breakthrough! It is quite similar to the R notation. (lookup also http://chrisalbon.com/python/pandas_dataframe_importing_csv.html)

* 15.02.2016

   * Just a quick in-between sum-up: 
   * [COURSES] Overall, the platform has 45543 courses and even though only 57% were reviewed, there are at least 28886 courses with a total of 67304 reviews to be further analyzed. 

        * The courses have 9 'unique' variables:

        * *"Course_instructor", "COURSE_NAME", "course_rating" (total), "course_university", "course_review_num" (total), "course_desc", "course_url", "course_provider", "course_price"*

        * Nevertheless, the variables can be still extended. For example, it is quite easy to get the number of participants in the course or to calculate if the course is either technical or not. Unfortunately the drop-out rate cannot be directly extracted, however, the price of the courses is an interesting variable that can be examined in more detail.

   * [REVIEWS] The reviews have been a total of 8 also unique variables:

        * *"Date", "rating" (user), "status" (completed, taking now, dropped), "review", REVIEW_NUM "(user)" course_completed_num "(user)" user_name "," review_id "*

        * The IPs of the students can be possibly be extracted in the future.

## March 2016

* 03.03.2016
   * Although the crawler code is yet not ready (the for loop scope between the course to review data is still faulty) I decided to move on with a first round of TM/SA for the first reviews set (Python course). It is the first time I use R for this issue. Previously I have used Pythons NLTK library which still remains a good alternative and/or complement.
   * The process aimed will be:
        * Data identification/collection: (crawler) [Information Retrieval]. The data is however still as a data frame form. In R at least an intermediary step is needed to convert the csv into either a set of documents (doc per row) or a whole document (line per row). We will further see the differences and why this step although minor of great importance is.

        * Data normalization:  lower case conversion, tokenization, lemmatization, annotation (POS-Tagging, Sentiment Tagging) 
        * Sentiment Analysis (lookup of the normalization part is even needed): Use of N,Adj.... what about Verbs? Text analytics (length of sentence, #Adv, #Verbs, subjectivity, objectivity)
 
   * Corpus creation. Until now two methods have been tested with the "tm" library of R:
      1.  One method converts csv -> set of documents (i.e row to doc) and 
      2.  the other method converts csv -> one document (i.e row to line)
   * See below the output of each method. Specially the term # is different. (SOLVED ----> difference due to stopwords)

`> tdm`

`<<TermDocumentMatrix (terms: 10636, documents: 1)>>`

`Non-/sparse entries: 10636/0`

`Sparsity           : 0%`

`Maximal term length: 78`

`Weighting          : term frequency (tf)`


`> dtm`

`<<DocumentTermMatrix (documents: 2780, terms: 10502)>>`

`Non-/sparse entries: 78260/29117300`

`Sparsity           : 100%`

`Maximal term length: 78`

`Weighting          : term frequency (tf)`

   * TermDocumentMatrix {tm} - R Documentation

   * Term-Document Matrix

   * Description: Constructs or coerces to a term-document matrix or a document-term matrix.

   * Usage:

`TermDocumentMatrix(x, control = list())`

`DocumentTermMatrix(x, control = list())`

`as.TermDocumentMatrix(x, ...)`

`as.DocumentTermMatrix(x, ...)`

   * Value

   * An object of class TermDocumentMatrix or class DocumentTermMatrix (both inheriting from a simple triplet matrix in package slam) containing a sparse term-document matrix or document-term matrix. The attribute Weighting contains the weighting applied to the matrix.

   * Examples

`data("crude")`

`tdm <- TermDocumentMatrix(crude,control = list(removePunctuation = TRUE,stopwords = TRUE))``

`dtm <- DocumentTermMatrix(crude, control = list(weighting = function(x), weightTfIdf(x, normalize = FALSE), 
stopwords = TRUE))`

`inspect(tdm[202:205, 1:5])`

`inspect(tdm[c("price", "texas"), c("127", "144", "191", "194")])`

`inspect(dtm[1:5, 273:276])`

* 03.03.2016 (II)

   * In order to start creating a structure which helps to keep a future overview the code(s) (w. issues) will be referred as within the DM/TM Process stage they belong to. As a reminder, the main DM/TM Process stages are:
     1. [SELECTION]
     2. [PREPROCESSING]
     3. [TRANSFORMATION]
     4. [DM/TM/SA]
     5. [INTERPRETATION/EVALUATION]

   * A new R code has been tested which process the output of the crawled courses. The new R class:
     1. reviews from [SELECTION] are loaded
     2. reviews (csv) are converted into a Corpus
     3. Corpus is normalized: (1-) tokenization {punctuation, number, special character removal}, (2-) language identification & stopwords removal
     4. Corpus is Stemmed (check again)
     5. TDM/DTM Review/Term Matrix
     6. Term Freq Matrix is created and plotted

* 04.03.2016
   * There is an overview of the different variables for both datasets (Courses/Reviews)
   * Today I talked with Maike about the whole setting. probably will clean all instances which are not relevant and then merge both csv's so that each review is mapped with the course info.
   * I figured out that at Review dataset V$3 = V$9 (status or course stage). However, the values of both variables which were created with  the same regex but at different scopes are different. I will have to check this later out.
   * I was thinking of either starting with Dropped/Completed/Taking Now or just aggregate all reviews and compare them with these groups. I already started taking a peak on the analytics (see below):
  
`summary(reviews.empty$course_rating)`

    `Min.  1st Qu.   Median     Mean  3rd Qu.     Max. `

`0.000000 0.000000 0.000000 0.003904 0.000000 6.000000 `


`> summary(reviews.nonempty$course_rating)`

   `Min. 1st Qu.  Median    Mean 3rd Qu.    Max. `

  `0.000   8.000   9.000   8.365   9.000  10.000 `

* 08.03.2016

   * I created a block diagram of the whole process in order to get a better overview of the concept. (done with Google Draw) Prof Lessman liked it:)
![](https://docs.google.com/drawings/d/13wA4MNa48z0641YRkwDbIr8jOTk8S158QZeJMpYE7m0/pub?w=1499&h=939)


   * Today was the second meeting with prof. Lessman. Below his comments on the current state of the thesis:
        * "1- Forschungsfragen müssen konkret skizziert werden bspw:* 1.1 Ich möchte das machen,* 1.2 Wie mache ich das, 1.3 Mit welchem Daten,* 1.4 Welche Methoden (Modelle),* 1.5 Warum
        * Bzgl der Modelle, genau die Variablen schauen,
        * Daten am besten nach Nutzern gruppieren (Nutzern x Kursen)
        * Nutzerprofil erstellen (Freq, Completed)
        * SA vor LSI 
        * SA hat andere Features als klassische TM bspw Punctuation, Gross/Klein
        * Berechnen ob Nutzer mehrfach im Kurz kommentiert haben (rausfiltern)
        * Berechnen ob Nutzer Intensiv nutzer sind
        * Berechnen ob Nutzer nach den Dropout die Kommentare geschrieben haben (Vergleich Kurs Datum mit Review Datum)
        * Fragen Coursetalk wie meiner Arbeit den helfen kann (Mngt artig bzw. welche Interessen vertretten werden)
        * Forget Demographics
        * Forget Dropout exact Berechnung"

* 13.03.2016
   * I figured out that the first part of the scrapper does not normalize the extracted text and thus when saving the data in csv format some of the text gets shifted to other columns. I will have to redo it today.
   * I also started already working on the Market calculation of the MOOCS. For that I used (I'm using) the WDI data bases available for R. The code was already uploaded to github under:(moocs_market_estimation/mooc_market_calc.R)
   * Double checked with Coursera, waiting for response now

* 14.03.2016
   * Worked today on the MOOC market estimation part. I gathered my data which I uploaded to Github \data*
   * Also, I started today writing on the thesis. 
   * Went to the Pruefungsbuero to get my TANS

* 15.03.2016
   * Also worked today on the MOOC market estimation part. More content than I had ever thought.
   * I think I have my data ready, currently thinking on how to analyze the data if a logit regression would be enough. I am gaining more and more the impression that with the MOOC problem we are rather talking about the digital gap problem and emergent economies. 
   * I will have to talk to Prof. Lessman and define how deep I analyze this topic, it could be a whole thesis on its own. [Remember to point out in thesis that analysis will be kept high-levelish?]

* 23.03.2016
   * Working currently on Literature review

* 24.03.2016
   * Working currently on Literature review
   * Found out that the double for loop can (hopefully) be solved with a 2dimensional array. Currently working on that. Good that my vast knowledge on data structures will come in handy (irony*)

## April 2016

## May 2016
* 27.05.2016
   * Posted following Problem to the Stackoverflow community: http://stackoverflow.com/questions/37486994/converting-character-factor-to-numeric-without-na-coercion-in-r
   * 