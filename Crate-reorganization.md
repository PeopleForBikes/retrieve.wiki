## Objective

The `retrieve` repository is now home of the `retrieve` crate itself as well as the `pfbcore` crate. Besides, examples are being used to provide actual functionalities that we need instead of just being examples. For instance the `to_csv` example is used to convert the City Ratings CSV file to the Shortcode CSV file. On top of having a bad name, it is not the intented purpose of the examples.

In addition, we may need to add more crates to this repository in the future, turning it into a collection of BNA utilities rather than a single project.

Therefore the idea behind this proposal is to suggest a new way to organize these tools, would it be to create a workspace which would regroup all these utilities in one place, or a Swiss army knife kind of tool.

## Proposed solutions

### Workspace

|✅ Pros|❌ Cons|
|---|---|
|More logical grouping of projects|More annoying for releases|
|Easier for developers||
|Potentially easier to use the logic in other services||

#### Potential crates for the workspace

- **Core**: contains the models, utility functions and all the pieces that can be shared between the BNA projects. In addition it is also used to generate Python bindings.
- **Retrieve**: a CLI tool to easily retrieve any BNA data set.
- **Convert**: converts a City Rating CSV file into a Shortcode CSV file that will be useable by `svggloo` to render templates.
- **Assets**: contains BNA assets like City Ratings CSV file, brochure template, etc.

Optionally we could also add:

- **svggloo**: while this tool does not require to be in the same workspace and could totally keep living in its on repository, it is also a foundational component of the automated workflows we are building.

### BNA Swiss Army knife

A CLI single tool regrouping all the BNA utilities. 

|✅ Pros|❌ Cons|
|---|---|
|A very convenient tool like `git`, `gh`, etc.|Potentially more difficult to add a functionality to another type of usage (e.g. webservice)|
|Easier to release|Limits us to a CLI tool|

## Potential workspace/Swiss army knife tool names

Since the repository would be used differently, it would make sense to rename it. And since our team is the BNA mechanics, it would also make sense to try to find a name conveying the multi-tool idea, while referring to something which can be found in a garage. Of course we do not need to restrict ourselves too much, and any cool idea is welcome.

- Pegboard

