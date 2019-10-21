# Progress Tracking Page #

### Code Collaboration ###

> fork this repo to your own github repo, pull the latest update, and clone it in your local.For your own repo, submit the filtered dataset only, keep the original dataset in your local, use .gitignore file to untrack the git history of the large files. Feel free to edit the .gitignore file. 

> When you finish the code, please create pull request and let us know, so we can merge your branch to the head node, and everyone is on the same page. 

### Data Cleaning / Filtering <Date Oct. 20th 2019 - Oct. 27th 2019> ###

* Uber Movements (traffic time)

1.  [Toolkit](https://www.npmjs.com/package/movement-data-toolkit)
1.  Raw Data 
1.  [other refer](https://hackernoon.com/visualizing-uber-and-lyft-usage-in-san-francisco-928208b1978a)

Uber Movements Data, need to have:

> **Map segmentation method** (open street map/ or google map? currently the data set is compatible with OSM nodes)

-- **Xiaoxun** please work on it. You need to go through the OSM and figure out how to use and get the OSM working with SF, and our Uber data, and it should be working with our other dataset geoJSON. Refer to the toolkit link and find the relationship between OSM nodes and Uber Movements segmentation IDs. And try to use geoJSON format for collecting info. [Best if you could provide a solution to map the SF city and project the movement data to it]

> **Data Sampling** (Sampling frequency? Daily hours? 2018 - now historical data, need to have a reliable reference filtered dataset, AKA given A-B locations, 1. valid info to predict traffic time exists. 2. valid info to show the within in radius area traffic condition (Monday to Sunday)

-- **Xingjian** and **Rui Jia** please work on this topic in pair. You need to think about how to extract the speed data, and use which attribute to represent the subregions, and format the data in geoJSON. 


* Zillow (SF zipcode based historical rental price trend, datapoint saved in geoJSON format) -- **Xufan** is working on it

* SFPD (API, filtered data within radius, retrieved in geoJSON) -- **Muyang** is working on it

* Yelp (business.json, reformat to geoJSON with filtered SF only businesses) -- **Changxuan** is working on it


### Algorithm development <Date Oct. 27th 2019 - Nov. 5th 2019> ###

###  Backend Database development <Date Oct. 27th 2019 - Nov. 10th 2019> ###

### Backend/Frontend API <Date Oct. 10th 2019 - Nov. 17th 2019> ###

### Demo UI development <Date Oct. 17th 2019 - Nov. 24th 2019> ###

### Testing <Date Oct. 17th 2019 - Nov. 24th 2019> ###