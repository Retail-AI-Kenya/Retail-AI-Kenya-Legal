# Retail AI Kenya Privacy Policy

Last updated: [DATE]

Retail AI Kenya provides a retail messaging and commerce support system for customer communication, product guidance, order-intent capture, operator review, and related retail operations.

This Privacy Policy explains how Retail AI Kenya collects, uses, stores, shares, and protects personal information when people interact with the service.

This policy reflects the current system design, including:
- message-driven retail conversations through WhatsApp and related provider infrastructure
- bounded AI assistance for message interpretation and response drafting
- deterministic backend decisioning using catalog, policy, compatibility, and payment records
- staff review, escalation, and operator-assistance workflows
- payment-state handling that stays separate from conversational assumptions

If there is a conflict between this document and a signed customer agreement, merchant agreement, or applicable law, the signed agreement or applicable law will control.

## 1. Who We Are

Retail AI Kenya is the operator of the service described in this policy. Depending on the commercial relationship and deployment model, Retail AI Kenya may act as a controller, processor, or service provider for the data described here.

Contact details:
- Legal entity name: [LEGAL ENTITY NAME]
- Registered address: [REGISTERED ADDRESS]
- Privacy contact: [PRIVACY EMAIL]
- Support contact: [SUPPORT EMAIL OR SUPPORT URL]

## 2. What The Service Does

Retail AI Kenya is designed for retail messaging operations. A customer can send a message, the system can retrieve relevant store records, choose a bounded backend action, and produce a customer-facing reply or route the case for staff review.

The service is not designed as a freeform autonomous chatbot. AI is used only within bounded workflows such as:
- helping interpret customer messages into structured candidate fields
- helping draft customer wording from a backend-generated response plan
- supporting staff-facing assistance in review-sensitive cases

Deterministic backend decisions remain in control of product recommendations, compatibility handling, policy handling, escalation behavior, and payment-state progression.

## 3. Information We Collect

Depending on how the service is deployed and used, we may collect the following categories of information.

### 3.1 Channel and Contact Information

When a customer sends a message through WhatsApp or another supported channel path, we may collect:
- phone number or channel participant identifier
- display name or profile name if provided by the channel
- provider message IDs and conversation identifiers
- channel delivery-status metadata

### 3.2 Message Content

We collect the content of messages sent to the service, including:
- product questions
- browsing and purchase-intent messages
- delivery and payment questions
- complaints, returns, or warranty-related messages
- attachments or attachment metadata where supported by the channel path

### 3.3 Retail Workflow Information

To support the retail workflow, we may derive or store:
- session state and conversation history
- shortlisted and compared items
- product preferences stated by the customer
- unresolved fields needed to answer a request or progress an order
- review and escalation status
- handoff summaries and operator-facing workflow artifacts

### 3.4 Order and Lead Information

If a customer shows purchase intent or asks to place an order, we may collect or store:
- name
- phone number
- requested items
- variant or option selections
- delivery information
- lead or order status

### 3.5 Payment-Related Information

If payment-related workflow is used, we may collect or store:
- payment attempt identifiers
- requested amount
- payer phone number
- payment-provider callback data
- backend-recorded payment status
- duplicate, mismatched, timed-out, late, or unknown payment-event records
- reconciliation case records when payment anomalies occur

We do not treat chat messages alone as payment confirmation. Payment-related workflow decisions should follow backend-recorded payment status and payment-event records.

### 3.6 Technical, Audit, and Operational Information

We may collect operational and diagnostic information such as:
- timestamps
- event processing outcomes
- audit summaries
- retry and delivery metadata
- error logs
- operator review records
- reason trails
- recommendation traces
- payment-event and reconciliation records

Where configured, some operational views may use privacy redaction rather than showing full raw identifiers.

## 4. How We Use Information

We use the information we collect to:
- receive and respond to customer retail inquiries
- retrieve relevant catalog and policy records
- support product recommendation, narrowing, comparison, and order-intent capture
- handle compatibility-sensitive and uncertainty-sensitive cases
- route cases to operator review or escalation where needed
- generate staff-facing assistance, handoff, and resumed-context artifacts
- process and track payment-related workflow status
- maintain security, reliability, and auditability of the service
- investigate complaints, failures, duplicate events, and payment anomalies
- improve system quality, prompts, review controls, and operational performance

## 5. How AI Is Used

Retail AI Kenya uses bounded AI assistance in limited parts of the workflow.

AI may be used to:
- help interpret customer messages into structured candidate fields
- help draft customer-facing wording from a backend-generated response plan
- support staff-facing operator-assistance workflows

AI is not the final authority for:
- product availability
- product recommendations on its own
- compatibility confirmation on its own
- policy terms
- payment confirmation
- escalation requirements

Those outcomes remain governed by deterministic backend logic, stored catalog and policy records, stored compatibility rules, operator controls, and backend-recorded payment status.

## 6. Legal Bases For Processing

Depending on the commercial relationship and applicable law, we may rely on one or more of the following legal bases:
- performing a contract or taking steps requested before entering into a contract
- legitimate interests in operating, securing, and improving retail messaging operations
- compliance with legal obligations
- consent, where required

Additional jurisdiction-specific wording may be added for particular markets or deployment models.

## 7. Channel Providers and Other Service Providers

Retail AI Kenya may use third-party providers to support message delivery, infrastructure, and operational workflows.

These may include:
- WhatsApp channel providers or business solution providers
- hosting and database providers
- logging, monitoring, or error-reporting providers
- payment providers or payment infrastructure partners

We may use third-party messaging and infrastructure providers to deliver and support the service.

For messaging workflows, this may include providers such as Twilio and Meta/WhatsApp infrastructure where needed to deliver, route, and support customer messages.

We do not provide unrestricted third-party provider access through customer-facing AI features. Provider integrations remain controlled through backend systems and operational access controls.

## 8. Operator Review and Escalation

Some customer interactions may be routed to staff review or escalation instead of being handled automatically.

This can happen when the system detects:
- complaints
- negotiation attempts
- risky compatibility questions
- unsupported requests
- uncertainty that should not be flattened into a confident answer
- payment anomalies or reconciliation-sensitive cases

When this happens, staff may see:
- message content
- session context
- product context
- review reasons
- handoff summaries
- operator-assistance suggestions
- payment-state or reconciliation context where relevant

These workflows are intended to support human review and operational handling rather than fully autonomous decision-making.

## 9. Payment-State Handling

If payment-related features are used, the system records payment attempts and payment events separately from the messaging conversation.

This is done so that:
- payment completion is not inferred from chat messages alone
- duplicate or mismatched payment evidence can be investigated
- timed-out or late payment callbacks can be handled safely
- staff can review reconciliation-sensitive cases

Customer-facing payment messaging should follow backend-recorded payment status rather than conversational assumptions.

## 10. Logging, Monitoring, and Audit Records

We may keep logs and audit records to:
- understand what the system did
- investigate failures or disputes
- review escalations and operator actions
- verify delivery and callback handling
- investigate payment anomalies
- support internal quality and security reviews

These records may include:
- event summaries
- review records
- escalation records
- operator feedback
- recommendation traces
- channel audit summaries
- payment-event and reconciliation records

Where feasible, logs may use privacy-redacted summaries instead of exposing full raw identifiers in all operator-visible surfaces.

## 11. Data Sharing

We may share information:
- with channel providers needed to deliver messages
- with hosting, infrastructure, monitoring, or support vendors acting on our behalf
- with payment providers where payment-related workflow is used
- with merchants, staff, or operators handling customer interactions
- where required by law, regulation, court order, or lawful request
- in connection with a business transfer, subject to applicable law

We do not sell personal information unless this policy is updated to say so explicitly.

## 12. International Transfers

Depending on the provider stack and hosting arrangement, personal information may be processed in countries outside the customer’s home jurisdiction.

Where this happens, appropriate legal or contractual safeguards should be used as required by applicable law.

## 13. Security

We use reasonable technical and organizational measures designed to protect personal information against unauthorized access, misuse, alteration, or loss.

Examples may include:
- access controls
- audit logging
- bounded service interfaces
- provider credential management
- privacy redaction in selected operational views
- review and escalation controls for higher-risk cases

No method of transmission or storage is completely secure, and we cannot guarantee absolute security.

## 14. Data Retention

We retain information for as long as needed to operate the service, support customer interactions, investigate disputes or anomalies, comply with legal obligations, and maintain appropriate records for security and audit purposes.

Specific retention schedules may vary by record type, deployment model, legal obligation, and operational need.

If formal retention schedules are adopted, they should cover at least:
- message content
- order and lead records
- payment-event and reconciliation records
- review and escalation records
- audit logs

## 15. Your Rights

Depending on applicable law, individuals may have rights such as:
- access
- correction
- deletion
- objection
- restriction
- portability
- withdrawal of consent where consent is the basis
- complaint to a regulator

To make a privacy request, contact us using the details in the Contact Us section below.

## 16. Children

Retail AI Kenya is intended for retail commerce interactions and is not designed specifically for children.

If a deployment is directed at children or collects information from children in a regulated context, additional notices and controls may be required.

## 17. Changes To This Policy

We may update this Privacy Policy from time to time.

When we do, we will update the date at the top of the policy and, where appropriate, provide additional notice.

## 18. Contact Us

For questions about this Privacy Policy or privacy-related requests, contact:

- Privacy contact: [PRIVACY EMAIL]
- Business contact: [BUSINESS CONTACT]
- Postal address: [POSTAL ADDRESS]
