## GOAL: ##
Be able to Answer following questions:

 - (MAIN) If **event** occured how would it affect the share price of **stock**?

 - (Dual) If **stocks** follow **pattern** what most likely **event** does this entail?


## Methodology ##
Idea 1: Embed Company SEC 10k filings utilizing existing models like BERT then compare geometric similarity metrics, like cosine or Euclidean distance between string representations of event descriptions to derive most similar / nearest companies to events.

Sub-Idea 1 Define a reasonable metric for a company/stock to be "affected"

Idea 2: Train classifier for 'affected' stocks using combined event embedding and public combany sec embedding

Idea 3: Use Probabilities of token outputs on Major LLM models


## Structure ##
Idea 1:
 - Download SEC 10ks from SEC API
 - Use Bert or OpenAI API to embed full 10k or 
 only Business section

 Data columns:
 | Company Name | Company_ID | Stock Ticker name |
 | Full embedding | 
 | Business Section embedding | 
 | Pointer to Time Series values for stock |

Idea 3:
- Create Prompt Completion Pairs 
## Validation ## 
Idea 1:
 - Research past major global events
 - Create multiple prompts describing the Global Event
 - Convert Prompts to embeddings 
 - Create a set of 'affected' public stocks
 - Validate that embeddings similar to prompt retrieve 'affected' stocks

## Definitions of Affected ##
Share Percent change exceeds past month variance
    (Binary)
Percent Change
    (Scaling)
Raw Volume change
    (Scaling)
Positive or Negative Change
    (Binary)
Amongst top 20 Positive Percent change
    (Binary)
Amongst top 20 Negative Percent change
    (Binary)