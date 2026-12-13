# Chittimutti Uma Maheshwar Reddy

I’m a B.Tech Computer Science and Engineering student specializing in Cyber Security at Karunya Institute of Technology and Sciences, graduating in 2028. I work with Python, Java, JavaScript and SQL. I’m open to internships in software engineering, cybersecurity, IT and machine learning.

[Portfolio](https://mahesh-reddy-636.flowingaudio64.chatgpt.site/) · [Résumé](https://mahesh-reddy-636.flowingaudio64.chatgpt.site/Mahesh-Reddy-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/chittimutti-uma-maheshwar-reddy-8040313a1/)

## SMS Triage Lab

[Try the classifier](https://mahesh-reddy-636.flowingaudio64.chatgpt.site/sms-lab/) · [Source code and tests](https://github.com/maheshreddy636/CYBER_SECURITY_MINIPROJECTS/tree/main/sms-lab)

How many more spam messages get through if false alarms are cut in half? I built a browser demo that lets you move the review threshold and see both costs.

- I kept equivalent messages together when splitting 5,574 texts and fitted TF-IDF on training data only.
- On 1,115 held-out messages, logistic regression caught 136 of 150 spam messages and flagged 10 legitimate texts. Raising the cutoff from 56 to 80 reduced false alarms to 5 but missed 5 more spam messages.
- I checked the JavaScript scorer against Python for every held-out message. The browser runs the model locally.

## Selected projects

| Project | What to look at |
| --- | --- |
| [Rental listing search](https://github.com/maheshreddy636/real-estate-rag-search) | BM25 search with exact quotations and a budget filter. A [16-query evaluation](https://github.com/maheshreddy636/real-estate-rag-search/tree/main/evaluation) shows how requiring every word changes the results. |
| [Interior studio HTTP server](https://github.com/maheshreddy636/Developing_Server-Side_Application_Using_Node.js) | A standard-library Node.js server that renders request details and revalidates assets with ETags. [Follow five captured HTTP exchanges](https://maheshreddy636.github.io/Developing_Server-Side_Application_Using_Node.js/). |
| [Email classification experiment](https://github.com/maheshreddy636/CYBER_SECURITY_MINIPROJECTS) | A scikit-learn experiment comparing Naive Bayes with a majority baseline. [Inspect all eight held-out predictions](https://github.com/maheshreddy636/CYBER_SECURITY_MINIPROJECTS/blob/main/evaluation.md). |
| [Two-pointer algorithms in Java](https://github.com/maheshreddy636/java-basic-programs) | Three linear-time array algorithms with independent reference implementations. The checks enumerate all 19,531 height arrays of length zero through six with values zero through four. |
| [Java object-oriented laboratory](https://github.com/maheshreddy636/opps) | Eight compilable exercises covering interfaces, custom exceptions, threads, file I/O, and Swing. Each has a documented entry point. |

## Try one in a minute

[Try the garden search in Coimbatore](https://maheshreddy636.github.io/real-estate-rag-search/?q=garden&city=Coimbatore&beds=2&rent=18000). Lower the rent limit by ₹1 and search again to see which listing drops out.

To run the same query and its tests locally, use Python 3.9 or newer.

```sh
git clone https://github.com/maheshreddy636/real-estate-rag-search.git
cd real-estate-rag-search
python -m src.app garden --city Coimbatore --bedrooms 2 --max-rent 18000
python -m unittest discover -s tests -v
```

The example returns Courtyard Flat at INR 18,000 per month and quotes the listing’s garden description.
