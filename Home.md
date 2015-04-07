# Introduction

Given the goal of creating an IMDB style website that displays information about celebrities and the crimes they have allegedly committed, how should we model the data on the server side? Also, what is a reasonable API for querying this data? Note that there is an extension of this problem: we would like the platform to be reasonable not only for our internal use, but also for any arbitrary third-party that would like to query our database.

## Data Representation
From a development perspective, we tackled this problem before defining the API. (This is a bit of a simplification as in practice there were additional iterations of both our models and our API after we finished drafting a “v0”.) We determined that having an existing model of our data would simplify the initial API design work. This may have been a less enticing option if the data to be represented were a bit more complex, but, given the nature of the website, the data unfolded naturally. Without discussing the modeling in too much detail (as we will dive down into this problem and our solution a bit more in the next section), we found that if we modeled our data in terms of the three pillars, the result was a natural division into columns.

## API Design
The key to our API design iteration process was taking on the perspective of a client of our API. We wanted anyone using the platform to be able to interact with it as a black box for any arbitrary use of the data. What is interesting about this process is that, in reality, the design process involves defining what these arbitrary uses might look like. The end goal was to produce a minimal API; in other words, we wanted to minimize the total number of queries and to make each response as concise as possible. Ultimately we determined that: the pillars would be queried in isolation; a client would either query a pillar as a whole or an individual member of a pillar; whole pillar queries were likely to be used for internal logic or listing and therefore should respond with minimum information; and individual member queries should respond with all data associated with a member (rather than dividing the member query into arbitrary permutations that unnecessarily increase complexity).

## Use Cases
In the case of our website, the primary use case is purely for fun and to satisfy curiosity. Did you know George Clooney has been arrested for civil disobedience or that DMX seems to enjoy driving without a license? 

In the case of the API, the primary use case is to populate a website such as the one we are building. However, it may also be used from a research standpoint (querying the data with no intention of displaying it in an IMDB-style website). Most end uses seem to segregate into one of these two camps.
