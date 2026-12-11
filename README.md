# Chittimutti Uma Maheshwar Reddy

I’m a computer science student working with Python, Java, and JavaScript. I’m interested in how software arrives at an answer, from ranking a search result to evaluating a classifier.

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
