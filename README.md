# Chittimutti Uma Maheshwar Reddy

I’m a computer science student working with Python, Java, and JavaScript. I’m interested in how software arrives at an answer, from ranking a search result to evaluating a classifier.

## Selected projects

| Project | What to look at |
| --- | --- |
| [Rental listing search](https://github.com/maheshreddy636/real-estate-rag-search) | A browser demo and Python CLI that rank six fictional listings, filter by monthly rent, and quote the sentence behind each match. |
| [Interior studio HTTP server](https://github.com/maheshreddy636/Developing_Server-Side_Application_Using_Node.js) | A Node.js server written with the standard library. The page shows its own request details, and integration tests check routing, content types, and HTTP methods. |
| [Email classification experiment](https://github.com/maheshreddy636/CYBER_SECURITY_MINIPROJECTS) | A scikit-learn pipeline that learns vocabulary from the training split. The eight-message dataset makes it easy to inspect each held-out prediction and see the limits of the result. |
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
