# Google Drive

## Vocabulary
Google Drive is just like your file systems : made of **folders** and files. We actually say '**documents**' instead of 'files'. That's all.

## Usage
Google Drive gathers everything related to Jetlag that is neither about work planning nor coding. That doesn't mean you won't find anything about the website or the app, cause you will. Mock-ups, ideas, competitors, business models, overall architecture are examples of what can be found there.

We try to make self-explanatory folders so try not the put stuff at the root 'because you didn't know where to put it'.

### Address
[https://drive.google.com/folderview?id=0B_zghpKx23sHdDd5UDRTRjZRX3M&usp=sharing](https://drive.google.com/folderview?id=0B_zghpKx23sHdDd5UDRTRjZRX3M&usp=sharing)

# Trello

## Vocabulary
Trello is made of **boards** which are sets of **cards**. A card is a particular action to perform. When several cards are related to same feature/project, they're grouped in a board. 

## Usage 

Trello is the work planning tool : it says who's in charge of doing what and when. Not only for code but for all the other operations that need to be performed (including reports, contacting people, writing articles, developing business models). Very often, a Trello board, or a Trello card, will be linked to a Google Drive document because Trello is not supposed to give a full explanation of the work to do.

Since Trello doesn't support boards hierarchy, we prepend the name with the project it belongs to to create sub-boards. We also use different background colors to make distinction between them.

### Address

There is no specific address for our boards. Simply register to Trello then you'll be added to the boards and will be able to see them in your dahsboard.

# GitHub

## Vocabulary
**Issues** are either features to develop, bugs we've found or changes we should perform (like 'create an Angular directive instead of rewriting hundreds of time the same code'). A **commit** (a set of code changes pushed to the server) should be linked to one or several issues in almost 90% of cases. An issue may reference another one if needed. Issues are associated to **labels** (see them as blog post's tags) and **milestones** (one and only one by issue - it's a version of the product).
Explanations about naming conventions, tips with some tech we use, or any code-related information take place in the **Wiki pages** of the project (you're reading one at the moment).

## Usage
We don't explain git servers here. We use GitHub to organize the development planning : who's in charge of coding what and when. We can create an unlimited amount of issues as long as we associate the right labels and the right milestone to it. In the future they may also be used by users to pass bugs on.
Commit messages should reference issues using the hash notation ('blablabl #123').
An issue can be linked to a Trello card or a Google Drive document if needed (more likely to be a Trello card).

### Address
[https://github.com/vpmalley/jetlag](https://github.com/vpmalley/jetlag)