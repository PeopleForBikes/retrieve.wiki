## Objective

The `retrieve` repository is now home of the `retrieve` crate itself as well as the `pfbcore` crate. Besides, examples are used to provide actual functionalities that we need instead of just being examples. For instance the `to_csv` example is use to convert the City Ratings CSV file to the Shortcode CSV file. On top of having a bad name, it is not the intented purpose of the examples.

In addition, we may need to add more crates to this repository in the future, turning it into a collection of PFB utilities rather than a single project.

Therefore the idea behind this proposal is to create a workspace which would contain all these utilities in one place.

|✅ Pros|❌ Cons|
|---|---|
|More logical grouping of projects|More annoying for releases|
|Easier for devs||

## Potential workspace names

Since the repository would be used as a workspace, it would make sense to rename it. And since our team is the BNA mechanics, it would also make sense to try to fund a name conveying this sentiment, while referring to something which can be found in a garage. Of course we do not need to restrict ourselves too much, and any cool idea is welcome.

- Pegboard

