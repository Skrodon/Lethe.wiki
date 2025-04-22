On this page, and attempt to formalize the terms used.  In this documentation, when these words are used with a leading capital, then it refers to these definitions.

# Take-down

  * Request: a **take-down request** is an attempt to get content of websites removed or altered.  This does imply that the demand is correct or legal.  The request may target the source of the content, collections which contain the content, or published information based on that content.
  * Issue: (a description of) the information which needs to be removed or changed.

# Legal

  * Accuser: the Entity which submits the Request.
  * Action: describes how the Takes has implemented the Request.
  * Entity: a legal Entity, which can be a Person or an Organization.
  * Jurisdiction: an area which MAY have its own regulation, as defined by [ISO-3166-1](https://en.wikipedia.org/wiki/ISO_3166-1)
  * Target: the Entity which publishes the (possibly infringing) Issue.
  * Taker: an Entity which implements the actual take-down.

# Messaging

  * Attachment: free-format additional information.
  * Consumer: an Entity which processes Messages.
  * Evaluation: a report with additional information about a Request or other Evaluations.
  * Encrypted: content only shared between Entities who share a secret, not public information.
  * Identifier: a sequence of `[a-zA-Z0-9_-]+` which is bound to a single Request or Evaluation.
  * Message: a unit which groups Requests and Evaluations, produced by a single Entity.
  * Producer: an Entity which produces Evaluations.
  * Reference: pointer to a Request or Evaluation.  It encapsulates an Identifier and a Relation statement.
  * Relation: the way an Evaluation relates to a Request or to some other Evaluations.
  * Requestor: the source legal Entity which formulated the take-down Request.
  * Signed: content proven to be produced by an Entity, but publicly available.
  * Update: a new version of a Request or Evaluation which replaces an older version.  Older versions need to be disguarded.