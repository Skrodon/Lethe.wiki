On this page, we describe the process from take-down Sources (parties who receive take-down requests) towards take-down Takers (parties who process the take-downs into their data).

# Sources

At the moment, various website related services have their own take-down procedure.  Probably, legally, they will need to keep it that way: every entity is legally responsible to correct mistakes.  Laws about chain responsibility require every party to have its own "submit take-down" button.  On the other hand: one entry point MAY share the submitted take-down information with other parties (when the submitter agrees).

There are quite a number of different take-down requests, which may require complex or multiple forms to be entered.  There may be a case to produce at least one central service which supports them all.  People arrive on that central service via one of the parties which have to accept take-downs,
and the forms will be styled like that party.  Also, the submitted take-down will be the responsibility of the initial party, which will be explicitly stated in the generic interface.

Parties which may collect new take-downs:
  * website crawlers, like Google, CommonCrawl, OpenWebSearch.EU
  * search engine interfaces, like Google, DuckDuckGo, and Qwant
  * AI applications, like ChatGTP
  * security monitoring services, like NCSC.nl or BSI.de
  * copyright material scanners

Either via a program, or by handling form, these sources produce "Take-down Request" messages, with a unique identifier.

# Evaluation

Any party interested can post "Take-down Evaluation" messages.  They refer to a Request message via its identifier.

By sharing the Evaluation messages, parties can see what other parties have discovered and/or decided about the Request. This may help the decision makers at the Targets to derive their own conclusions.

Every party can post Evaluations about any Request.  When a party publishes a new Evaluation about the same Request, then the oldest version gets withdrawn.

The Evaluation messages MAY contain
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

Every party MUST attempt to handle take-downs seriously, legally only the ones they receive directly. They MAY leave decisions about indirectly received Requests `undecided`, `stalled`, or `incoming`.
