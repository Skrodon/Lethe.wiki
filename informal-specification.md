In this informal specification, we try to get a grip on the structures without getting into the syntactical details.  The formal specification will be written once the developers agree on this informal version, and have decided on technology (JSON-LD? XML-schemas?)

# Feed

  * Consumers read Feeds of Messages.
  * One Consumer MAY read Feeds from multiple Producers in parallel.  Related Request and Evaluations will arrive out-of-order all the time, so the Feed content must be reordered and able to handle new and updated information about the same Request continuously.
  * Consumers subscribe to a Feed with some filters.  Filters MAY include selection of maximum age, languages used, source territory, target territory, request verdict, and more.
  * The Consumer must also filter the Feed itself again, because its publisher might not be able (f.i. for reasons of efficiency) to subset its stream perfectly.
  * Many Message Consumers are also Publishers.
  * Minimal and Maximal polling interval. Also a "There is more"-flag.

# Messages

  * The Publisher Entity.
  * Zero or more Requests, Request Updates, Evaluations, and Evaluation Updates.
  * A Message is the responsibility of one Entity, but the contained take-down Request and Evaluations MAY have other sources (aggregation).
  * Requests, Evaluations, Entities, and Attachments can be encrypted and/or signed separately.

# Request

  * Initial submission date.
  * Version (DateTime).
  * Normative language, may contain translations.
  * Entity details of the Accuser.
  * Entity details of the Target (when known)
  * Description of the Issue.
  * Jurisdiction realm of Target.

# Issue
  * Webpages, website domains, or Target which need to be changed.
  * Which change is requested: `remove`, `update`.
  * Reason for the change: `copyrighted`, `profanity`, `porn`, 'child porn`, `hate speech`, `fake news`, `fraud`.
  * Attachments that support Issue.

# Evaluation
  * Version (date)
  * Entity details of the evaluating Consumer
  * References to the Request and related processed Evaluations
  * Additional information about the Issue, from the point of view of a Producer.
  * Action considered, or Action taken.
  * Attachments with logs about decision making process.

# Entity
  * Contact details of Person or Organization.
  * Location of signature and encryption keys.
  * Jurisdiction of the Entity. F.i. "NL".  This implies EU and many other treaties which NL signed, related to the DateTime of the processing. 

## Entity Contact Person
  * Personal identity proof.
  * Name, email, postal, website.

## Entity Contact Organization
  * Organizational identity proof.
  * Orga name and department, postal support email, website, involved employees reference.
  * Orga type: `governmental`, `interest group`, `cyber security`, `search engine`, `media`, ...
  * Proof of belonging to the orga type  

# Reference
  * Identifier of Request or Evaluation being referred to
  * Revision of the Request or Evaluation used (DateTime)
  * Relation: `read`, `updated`, `extended`, `summarized`, `unread`
  * Verdict: `taken`, `ignored`, `undecided`

# Attachment
  * Multipart email style [RFC5322](https://rfc-editor.org/info/rfc5322) (MIME headers).
  * MAY use [RFC8255](https://rfc-editor.org/info/rfc8255) about multi-lingual content.

# Action
  * Decision: `ignored`, `complied`, `partially complied`, `undecided`
  * Execution date (DateTime).
  * Attachments about final decision.