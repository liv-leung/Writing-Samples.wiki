## Table of Contents
1. [Article Life Cycle](#Article-Life-Cycle)
2. [Rule of Two](#Rule-of-Two)
3. [Tools and Functionalities in Salesforce Knowledge](#Tools-and-Functionalities-in-Salesforce-Knowledge)
4. [Visibility for Specific Audiences](#Visibility-for-Specific-Audiences)
5. [What happens if I’m not sure what to do?](#what-happens-if-im-not-sure-what-to-do)


## Article Life Cycle

An article “life cycle” has been implemented to clarify where any given article is within the production process and which steps must still be completed before it can be published in the support site. The steps of this process are:

* New Request
* Development - Distant Future
* Development - Near Future
* Development - In Progress
* Writing
* Review Content
  * Articles in this stage are being reviewed and refined to ensure scientific accuracy
* Review Standards
  * Articles in this stage are being reviewed against the style guide for grammatical and syntactical consistency
* Publish
  * Articles have been reviewed by multiple members of the Knowledge Base team and relevant members of the Science team and it has been determined that the article is ready for publication
* Done

We track this on [Monday.com](https://monday.com/). The board also includes a category for “No Action Needed,” when we start a concept or article through the process and later determine it does not require publication.

The only required steps are Writing, Review Content, Review Standards, Publish, and Done. In cases of very minor modifications, one person can review both content and standards in a single step.

When a card owner finishes a step, they should confirm the owner for the next step, update card ownership appropriately, and move the card to the next step.

[[https://github.com/liv-leung/Writing-Samples/blob/main/kanban.png]]

## The Rule of Two

If possible, articles should be reviewed by two separate people to ensure consistency of standards and grammatical accuracy. Ideally, this would be a member of the Knowledge team and a member of the Science team to verify:
  * Content accuracy (Science)
  * Style standards (Knowledge)
  * General formatting (Knowledge + Science)

### I’m reviewing an article for content! What should I focus on?

Content reviewers should be unbiased and review articles based on their helpfulness and clarity for the average reader of this content. They should ensure that the material they are reviewing is accurate based on the scientific standards established by the Science team and should raise flags if it potentially contradicts any other materials already available in Google Drive or on the Knowledge Base or if it requires additional re-working before it is ready for publication.

### Revisions and Minor & Major Edits

Minor grammatical and/or syntactical revisions do not need to be reviewed by the Rule of Two.

Major re-works of articles, including additions or omissions of information, must be reviewed by a member of the Science team or other relevant SME to ensure content accuracy.

## Tools and Functionalities in Salesforce Knowledge

Initially, articles are in “Draft” mode before they are published and made visible to all internal users and external clients. When changes need to be made or additions added to an article, they need to be placed back into “Draft” mode.
 
If Salesforce states that the article is published but you do not have the option to edit an article, click the “Versions” tab on the left-hand side of the screen. This tab will state which version of the article is most current. An inability to edit indicates that the article is already in “Draft” mode but you are viewing the older version.

It is imperative that editors place articles within the correct data categories before publishing them or they risk navigation errors that may be confusing for the client. If it is unclear which data category an article should be assigned to, you, as the editor, are responsible for seeking guidance from a member of the Knowledge Base team.

### Uploading Images
Images should be uploaded directly into Salesforce via the “Upload Images” icon within the editing toolbar.

[[https://github.com/liv-leung/Writing-Samples/blob/main/Picture%201.png]]

Unless you have no other options, do not copy/paste the image into the editing box. This will lead to issues with resizing when a client is using a smaller or larger than average browser. Once you have uploaded the image/s and saved your article, review the changes by viewing the article in the frontend. Occasionally, the formatting may appear sufficient in the backend but must be adjusted once you view the final published article on the actual site.

### Tags (How articles become visible)
Once an article has been assigned the relevant data categories and is published, it becomes visible in the support site. However, it needs to be given topic “tags” before clients are able to interact with the content.
  * In this way, the Data Category is the “map” the article uses to find its “home.” Topic tags are the “keys” that open the door.

Automatic Topic Assignment is enabled, meaning that articles will automatically receive at least one topic tag once they are published, based on the data category assigned to them by the editor. However, most articles will require more than one topic tag. 

For example, the article “Event Exploration Analysis Overview” will automatically be assigned the tag “Analysis Plans & Explorations” because it can be applied to every article within this data category. However, this article also requires the tags “Event Exploration” and “Explorations” which can not be automated because that would erroneously apply the aforementioned tags to every article within that data category.

You must ensure that, if necessary, your article is given the remaining tags. Currently, the data categories that require multiple topic tags are:
* Measures
* Analysis Plans & Exploration
  * You should note what alphabetical category the article falls into in addition to any other relevant categories
### Checkboxes
Within the Edit box directly above the Save button are 4 check boxes which enable different levels of article visibility:
  * Visible In Internal App
    * This box enables article visibility for all internal staff and is ticked by default.
  * Visible In Public Knowledge Base
    * This box makes articles visible to unauthenticated users and should remain unticked unless stated otherwise.
  * Visible to Customer
    * This box should be ticked for any article that needs to be visible to external users.
  * Visible to Partner
    * This box should remain unticked unless you are told otherwise.

[[https://github.com/liv-leung/Writing-Samples/blob/main/Picture%205.jpg]]

### Flag as New Version
 
This feature saves a previous version of an article when a new version is published and assigns it the next sequential version number as an identifier.

* For very minor updates like typo corrections, etc., uncheck this box.
* For updates that might require us to check previously-published versions, leave the box checked.

[[https://github.com/liv-leung/Writing-Samples/blob/main/Picture%204.jpg]]

## Visibility for Specific Audiences

Some articles have visibility restricted to specific clients. If the article you are working on needs to be limited to one or two clients only, ensure that it is assigned to the correct data categories under “Restricted Articles,” in addition to the necessary regular data categories. If the client is not listed as an option under “Restricted Articles,” reach out to Liv Leung for further assistance. We will create customer org-level profiles. Those profiles will be set to be able to view content in specific Data Categories. 

﻿As long as an article is tagged with the correct customer-specific Data Category, in addition to its navigational Data Category, visibility will work as desired.

[[https://github.com/liv-leung/Writing-Samples/blob/main/Picture%202.jpg]]

## What happens if I’m not sure what to do?
If you are unclear what data category to assign an article to, if you don’t know what topic tag to use, or if you are not sure if an article is ready to be published - ask for help!
Reach out directly to Liv Leung or another member of the Knowledge Base team.
It is better to use the Rule of Two and seek guidance instead of publishing an article that you are not confident about.
For example, incorrectly assigning a topic tag to an article may cause confusion for a client using the search functionality or relying on the chatbot because they may be unable to find the information they are looking for.
