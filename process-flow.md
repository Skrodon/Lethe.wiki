On this page, we describe the process from take-down Requester (parties who receive take-down requests) towards take-down Takers (parties who process the take-down consequences into their data).

All words which start with a capital have a [[definition]].

# Sources

At the moment, various internet services have their own process to handle take-down Requests. (EU) Laws about chain responsibility require every data handler to implement removal and modification processes: you cannot ignore your responsibility. Taking the legally correct action on the Request is often not easy, sometimes pretty hard.

On the moment, there is no central board which decides whether data has to be removed or changed. Legally, it will need to stay it that way: every Entity is legally responsible to implement their local law in responding to them.  However, it is useful to share and improve the way people submit these Requests, and to share the effort in processing these requests towards the Target.  Some parties can contribute facts about the Request. Some services may share their decisions.

There are quite a number of different [[implementations of take-down requests|existing take-down]], which may require complex or multiple forms to be entered.  There may be a case to produce at least one central service which supports them all.  People arrive on that central service via one of the parties which have to accept take-downs,
and the forms will be styled like that party.  Also, the submitted take-down will be the responsibility of the initial party, which will be explicitly stated in the generic interface.

Parties which may collect new take-downs:
  * website crawlers, like Google, CommonCrawl, OpenWebSearch.EU
  * search engine interfaces, like Google, DuckDuckGo, and Qwant
  * AI applications, like ChatGTP
  * security monitoring services, like NCSC.nl or BSI.de
  * copyright material scanners

Either via a program, or by handling form, these sources produce "Take-down Request" messages, with a unique identifier.

# Evaluation

Any party interested can post Messages with take-down Evaluations.  They refer to a take-down Request message via its unique Identifier.

By sharing their Evaluations, parties can see what other Entities have discovered and/or decided about handling the Request. This may help the decision makers at the Takers to derive their own conclusions.

In generic terms, the Evaluation messages MAY contain
  * the decision made/the action taken
  * textual annotations of the offense
  * textual discussion of the actions taken
  * de-duplication efforts
  * improved take-down link list
  * translations of the take-down fields

# Attachments

The Request and Evaluation messages can have any number of Attachments.  For instance:
  * proofs of identity of the Request author, Request source, Evaluation author
  * proofs of ownership of the targeted website, domain, or urls
  * screenshots of the discussed issues
  * scans/pdfs of formal paper-form take-down notices
  * legal details about the request

# Distribution via Feeds

Distribution of the Requests and related Attachments uses Feeds: involved parties MAY give each other access to their Requests and Evaluations.

Probably, it is useful to make "Feed aggregators", which combine multiple feeds with a single purpose.  For instance, security services may want to combine their streams of phishing site reports, so it get easier for Takers to follow them all.

Feeds may implement filters, to reduce the amount of data which is loaded.

# Takers

Every party SHOULD attempt to handle take-downs seriously, legally only the ones they receive directly. They MAY leave decisions for some time, to receive Evaluations from other parties.
