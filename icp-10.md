### ### icp 10: Sentimental Analysis
# Tasks to be completed:
# Task1
## Sentimental Analysis:
Sentiment analysis is a natural language processing technique used to determine whether data is positive, negative, or neutral. Sentiment analysis is often performed on textual data to help businesses monitor brand and product sentiment in customer feedback, and understand customer needs.

Running the source code:

<img src="https://user-images.githubusercontent.com/46681107/114643083-9bef9b00-9c9a-11eb-8021-9f9ebbd7520b.png" alt="alttext" width="700" height="350">
<img src="https://user-images.githubusercontent.com/77987081/114643536-76af5c80-9c9b-11eb-8b1f-45b474a2e2a5.png" alt="alttext" width="700" height="350">

## Task2:
### a.change the train/test ratio and compare your findings with the original train/test split (70/30). Explain why you are observing these changes (if any).
Changing the ratio and analyzing the results

the ratio train 80% and test 20%. Also, the model is fitting more closely to data which is reflected in val_accuracy
<img src="https://user-images.githubusercontent.com/77987081/114644150-97c47d00-9c9c-11eb-8045-535a34e9eca9.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114643374-289a5900-9c9b-11eb-9339-c824ed478057.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114643862-14a32700-9c9c-11eb-9079-1725d59a6e29.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114643976-4a481000-9c9c-11eb-8ea6-ac4b5d6d6ea9.png" alt="alttext" width="700" height="350">

And for train 60% and test 40% less accuracy

<img src="https://user-images.githubusercontent.com/77987081/114644326-e8d47100-9c9c-11eb-9be6-60fe4dbb2f88.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114644616-73b56b80-9c9d-11eb-84cf-3f5da19c26c5.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114646916-c85ae580-9ca1-11eb-9738-a5762b6a8038.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114647108-21c31480-9ca2-11eb-9d39-78363b991001.png" alt="alttext" width="700" height="350">


And for train 60% and test 40% less accuracy

### b.Change the number of layers in the model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings. 
 ### If we add more layers then the accuracy is very less comparatively

<img src="https://user-images.githubusercontent.com/77987081/114638937-49d66600-9cea-11eb-991f-97e85eb6e967.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114638994-6ffc0600-9cea-11eb-8be9-cbd7d32b88ad.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114639061-9c178700-9cea-11eb-82f0-caee4862d083.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114639175-d123d980-9cea-11eb-9bba-55ace04bc474.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114639252-f9133d00-9cea-11eb-8886-b1c89b87bb0e.png" alt="alttext" width="700" height="350">

### c.Change the dropout ratio in the model and compare results with the original configuration (drop out =0.5). Explain any observed changes.

Dropout ratio of 0.2 resulted in good accuracy and there is no much difference in accuracy if we decrease the dropout ratio to 0.2

<img src="https://user-images.githubusercontent.com/77987081/114639482-9bcbbb80-9ceb-11eb-9804-e47b7a4a637f.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114639539-c158c500-9ceb-11eb-8521-6d7d3c5bb90c.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114639605-eb11ec00-9ceb-11eb-8130-260062cc0d97.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114639837-6ffd0580-9cec-11eb-9ad7-6abe06c6e7d5.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114645082-59f44280-9cf6-11eb-8010-6c95392583e7.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114645518-472e3d80-9cf7-11eb-952c-a53f3549a11e.png" alt="alttext" width="700" height="350">

###  d.Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model.

Reducing sampling of negative and neutral tweets results in low accuracy. 

<img src="https://user-images.githubusercontent.com/77987081/114646119-4e098000-9cf8-11eb-8ca9-6644717e6bdc.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114646260-9163ee80-9cf8-11eb-9c4b-0f794ede19eb.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114646420-d2f49980-9cf8-11eb-94fe-1b360109ea4e.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114647640-0efd0f80-9ca3-11eb-8b83-fd526fdd6fc0.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114648002-a5c9cc00-9ca3-11eb-8376-26ac4ca611ec.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114648087-d3167a00-9ca3-11eb-83af-66a1e4036dbd.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/114648170-fe996480-9ca3-11eb-9ef8-09d472945840.png" alt="alttext" width="700" height="350">

###  e.Change the batch size and report the difference in model performance if any.

Increasing the batch size results in good accuracy

<img src="https://user-images.githubusercontent.com/77987081/114661277-5ec7ef00-9d14-11eb-80eb-f9f40b6372ce.png" alt="alttext" width="700" height="350">
<img src="https://user-images.githubusercontent.com/77987081/114661294-64bdd000-9d14-11eb-92f2-8373c4120337.png" alt="alttext" width="700" height="350">
<img src="https://user-images.githubusercontent.com/77987081/114661338-71dabf00-9d14-11eb-9f43-2f4e80a9c044.png" alt="alttext" width="700" height="350">
### f.Report all the changes into a tabular form for easy comparison.
Hyper parameters    Input values	accuracy	
Train/test ratio	80/30    -       0.93166,
                        60/40        -   0.89802	

No.of layers	Addition of a layer -       0.93,
                  Removing a layer         0.935
	
Dropout ratio	      0.8       -          0.8444,
                      0.2         -         0.846,
	
Sampling of negative
And neutral tweets     5000      -         0.896,
                      10000     -          0.94	,

Batch size	     1024         -       0.948,
                     128          -        0.946.	


