# GoHighLevel service acceptance checks for agencies
Use this index to select the result your account manager should verify. Scenarios are illustrative. Run the checks in an approved test location and keep client data out of this repository.

<a id="crm"></a>
## CRM, pipelines and sales operations

[How to test a GoHighLevel pipeline with two deals for one contact](https://www.scaleghl.com/services/implementation-library/crm/)

- Move a sample deal to Won but keep a second deal for the same contact open. [GoHighLevel CRM Pipeline Design](https://www.scaleghl.com/services/specialties/crm-pipeline-design/)
- Submit two deals for one person and confirm deal-specific values remain distinct. [GoHighLevel Custom Field Setup](https://www.scaleghl.com/services/specialties/custom-fields/)
- Link one company to two sample assets and verify a change to one asset leaves the other untouched. [GoHighLevel Custom Object Implementation](https://www.scaleghl.com/services/specialties/custom-objects/)
- Check a household sharing one phone stays separate if your policy requires it. [GoHighLevel Contact Deduplication](https://www.scaleghl.com/services/specialties/contact-deduplication/)
- Send a sample inquiry after hours and confirm the agreed fallback receives it. [GoHighLevel Lead Assignment Setup](https://www.scaleghl.com/services/specialties/lead-assignment/)
- Send consecutive samples, exclude one rep and check redistribution and duplicate handling. [GoHighLevel Round-Robin Lead Routing](https://www.scaleghl.com/services/specialties/round-robin-routing/)
- Reopen a deal and check the automation creates only the task specified by the rule. [GoHighLevel Sales Task Automation](https://www.scaleghl.com/services/specialties/sales-task-automation/)
- Send the same returning lead twice and verify the correct single opportunity changes. [GoHighLevel Opportunity Reopening Rules](https://www.scaleghl.com/services/specialties/opportunity-reopening/)
- Close two synthetic deals under different reasons and verify they are counted once each. [GoHighLevel Lost Deal Reporting](https://www.scaleghl.com/services/specialties/lost-deal-reasons/)

<a id="workflow"></a>
## Workflows and follow-up

[How to diagnose a GoHighLevel workflow with a control contact](https://www.scaleghl.com/services/implementation-library/workflow/)

- Trace one wrong outcome from enrollment to the last action that touched the record. [GoHighLevel Workflow Audit](https://www.scaleghl.com/services/specialties/workflow-audit/)
- Replay the same path and confirm unrelated eligible records keep their intended behavior. [GoHighLevel Workflow Repair](https://www.scaleghl.com/services/specialties/workflow-repair/)
- Book one synthetic lead and leave one unbooked. Verify each branch and then reschedule. [GoHighLevel Appointment Follow-Up Automation](https://www.scaleghl.com/services/specialties/appointment-follow-up/)
- Place two test calls from a controlled number and verify only the agreed response is sent. [GoHighLevel Missed-Call Text Back](https://www.scaleghl.com/services/specialties/missed-call-text-back/)
- Reply before the next wait ends and confirm the remaining nurture stops for that test contact. [GoHighLevel Lead Nurture Automation](https://www.scaleghl.com/services/specialties/lead-nurture-automation/)
- Add one excluded test record and verify it stays out of the send list. [GoHighLevel Dormant Lead Reactivation](https://www.scaleghl.com/services/specialties/dormant-lead-reactivation/)
- Accept a synthetic quote before the next send and verify the prospects branch exits. [GoHighLevel Quote Follow-Up Automation](https://www.scaleghl.com/services/specialties/quote-follow-up/)
- Mark one appointment no-show and another attended and confirm only one is enrolled. [GoHighLevel No-Show Rebooking Automation](https://www.scaleghl.com/services/specialties/no-show-rebooking/)
- Replay the same event and verify the receiver recognizes the idempotency key or other agreed duplicate control. [GoHighLevel Workflow Webhook Setup](https://www.scaleghl.com/services/specialties/webhook-workflow-setup/)

<a id="calendars"></a>
## Calendars, scheduling and forms

[How to validate booking changes in GoHighLevel](https://www.scaleghl.com/services/implementation-library/calendars/)

- Check the last allowable appointment near closing time and confirm the buffer is honored. [GoHighLevel Service Calendar Setup](https://www.scaleghl.com/services/specialties/service-calendar-setup/)
- Temporarily remove one tester's availability and verify the booking routes to an eligible teammate. [GoHighLevel Round-Robin Calendar Setup](https://www.scaleghl.com/services/specialties/calendar-round-robin/)
- Move a controlled appointment across dates and check the old reminder and staff record. [GoHighLevel Calendar Reschedule and Cancellation Setup](https://www.scaleghl.com/services/specialties/calendar-reschedule-flow/)
- Simulate success and failure in test mode. Confirm only outcomes permitted by your policy become bookings. [GoHighLevel Appointment Deposit Setup](https://www.scaleghl.com/services/specialties/appointment-deposits/)
- Create a controlled busy event and check the same window is unavailable to visitors. [GoHighLevel Calendar Sync Troubleshooting](https://www.scaleghl.com/services/specialties/calendar-troubleshooting/)
- Submit a clean controlled entry and check contact fields, owner and confirmation. [GoHighLevel Lead Capture Form Setup](https://www.scaleghl.com/services/specialties/form-builder/)
- Submit one edge-case answer and confirm the lead reaches the intended fallback. [GoHighLevel Survey Qualification Setup](https://www.scaleghl.com/services/specialties/survey-qualification/)
- Abandon a synthetic entry mid-flow and verify incomplete records follow the agreed policy. [GoHighLevel Multi-Step Intake Setup](https://www.scaleghl.com/services/specialties/multi-step-intake/)
- Open the embed on mobile and check calendar selection, sizing and fallback link. [GoHighLevel Booking Calendar Embed](https://www.scaleghl.com/services/specialties/calendar-embed/)

<a id="web"></a>
## Funnels, websites and conversion pages

[How to run a GoHighLevel funnel launch check from the campaign URL](https://www.scaleghl.com/services/implementation-library/web/)

- Start at the campaign URL and verify the resulting test record and thank-you path. [GoHighLevel Sales Funnel Build](https://www.scaleghl.com/services/specialties/sales-funnel-build/)
- Check the CTA, disclosure and success message on a small viewport. [GoHighLevel Landing Page Build](https://www.scaleghl.com/services/specialties/landing-page-build/)
- Visit the main pages and submit one test inquiry from a service page. [GoHighLevel HighLevel Website Build](https://www.scaleghl.com/services/specialties/website-build/)
- Load the original entry URL, then complete the revised path with a test lead. [GoHighLevel Funnel Redesign](https://www.scaleghl.com/services/specialties/funnel-redesign/)
- Submit one test from each variant and validate the measurement labels. [GoHighLevel Funnel A/B Test Setup](https://www.scaleghl.com/services/specialties/funnel-ab-testing/)
- Verify the preferred hostname and fallback host over HTTPS after propagation. [GoHighLevel Domain Connection and SSL Setup](https://www.scaleghl.com/services/specialties/domain-and-ssl-setup/)
- Fetch selected legacy URLs and verify a single hop to the intended canonical destination. [GoHighLevel URL Redirect Mapping](https://www.scaleghl.com/services/specialties/redirect-mapping/)
- Publish the approved sample and verify its public URL and discoverability. [GoHighLevel HighLevel Blog Setup](https://www.scaleghl.com/services/specialties/highlevel-blog-setup/)
- Submit a test on WordPress and verify the HighLevel contact and owner once. [GoHighLevel WordPress and HighLevel Integration](https://www.scaleghl.com/services/specialties/wordpress-highlevel-integration/)

<a id="messaging"></a>
## Phone, email and conversations

[How to test sender setup and suppression before launching messaging](https://www.scaleghl.com/services/implementation-library/messaging/)

- Call during hours and after hours and verify the expected answer or voicemail. [GoHighLevel Phone System Setup](https://www.scaleghl.com/services/specialties/phone-system-setup/)
- After carrier approval, place an inbound and outbound controlled call. [GoHighLevel Phone Number Porting Assistance](https://www.scaleghl.com/services/specialties/phone-number-porting/)
- Verify the recorded opt-in path matches the consent explanation used in the registration. [GoHighLevel A2P 10DLC Setup Assistance](https://www.scaleghl.com/services/specialties/a2p-registration-setup/)
- Send to a controlled inbox and inspect the applicable authentication results. [GoHighLevel Email Domain Authentication](https://www.scaleghl.com/services/specialties/email-domain-authentication/)
- Compare a recent accepted message and a failed message to isolate a concrete difference. [GoHighLevel Email Deliverability Audit](https://www.scaleghl.com/services/specialties/email-deliverability-audit/)
- Send a sample inquiry and verify the correct team can see and respond without duplicate ownership. [GoHighLevel Conversations Inbox Setup](https://www.scaleghl.com/services/specialties/conversation-inbox-setup/)
- Call and let the menu time out, then confirm the named fallback works. [GoHighLevel Call Routing and IVR Setup](https://www.scaleghl.com/services/specialties/call-routing-ivr/)
- Opt out a controlled contact and rerun the exact entry event to verify suppression. [GoHighLevel Opt-Out and Suppression Setup](https://www.scaleghl.com/services/specialties/opt-out-and-suppression/)
- Send a controlled message with a missing first name and verify the greeting still reads well. [GoHighLevel Email Template Setup](https://www.scaleghl.com/services/specialties/email-template-system/)

<a id="ai"></a>
## Voice AI, Conversation AI and assisted workflows

[How to test a GoHighLevel AI receptionist before taking real calls](https://www.scaleghl.com/services/implementation-library/ai/)

- Ask an out-of-scope question and verify the approved transfer or callback path. [GoHighLevel Voice AI Receptionist Setup](https://www.scaleghl.com/services/specialties/voice-ai-receptionist/)
- Call after a synthetic closing window and confirm the correct handler takes over. [GoHighLevel After-Hours Voice AI Setup](https://www.scaleghl.com/services/specialties/voice-ai-after-hours/)
- Request a warm or supported handoff while the destination is unavailable and check the callback path. [GoHighLevel Voice AI Transfer and Escalation](https://www.scaleghl.com/services/specialties/voice-ai-transfer/)
- Ask for a full date and verify the agent offers valid alternatives or hands off. [GoHighLevel Conversation AI Appointment Booking](https://www.scaleghl.com/services/specialties/conversation-ai-booking/)
- Give conflicting answers and verify the lead takes the agreed review route. [GoHighLevel Conversation AI Qualification](https://www.scaleghl.com/services/specialties/conversation-ai-qualification/)
- Ask about a policy missing from the source material and check that the agent uses its defined fallback. [GoHighLevel AI Knowledge Base Setup](https://www.scaleghl.com/services/specialties/ai-knowledge-base/)
- Start on a mobile page, ask to speak to staff and verify the correct inbox receives the conversation. [GoHighLevel AI Chat Widget Setup](https://www.scaleghl.com/services/specialties/ai-widget-setup/)
- Test a valid request, ambiguous request and unsupported request and document each observed response. [GoHighLevel Voice and Chat AI Acceptance Testing](https://www.scaleghl.com/services/specialties/ai-call-testing/)
- Replay the failed intent and one adjacent valid intent after the correction. [GoHighLevel AI Conversation Troubleshooting](https://www.scaleghl.com/services/specialties/ai-conversation-repair/)

<a id="migration"></a>
## CRM migrations, imports and integrations

[How to rehearse a CRM migration into GoHighLevel](https://www.scaleghl.com/services/implementation-library/migration/)

- Compare deal counts and owners by stage for a controlled batch. [GoHighLevel HubSpot to GoHighLevel Migration](https://www.scaleghl.com/services/specialties/hubspot-to-highlevel/)
- Compare a synthetic account with several related records after the rehearsal. [GoHighLevel Salesforce to GoHighLevel Migration](https://www.scaleghl.com/services/specialties/salesforce-to-highlevel/)
- Reconcile open value and stage counts before turning on new automation. [GoHighLevel Pipedrive to GoHighLevel Migration](https://www.scaleghl.com/services/specialties/pipedrive-to-highlevel/)
- Import a suppressed sample and verify it stays ineligible for follow-up. [GoHighLevel Keap to GoHighLevel Migration](https://www.scaleghl.com/services/specialties/keap-to-highlevel/)
- Reconcile subscribed and suppressed samples before any production send. [GoHighLevel ActiveCampaign to GoHighLevel Migration](https://www.scaleghl.com/services/specialties/activecampaign-to-highlevel/)
- Submit a synthetic form via the new funnel and verify the old entry follows the planned redirect. [GoHighLevel ClickFunnels to GoHighLevel Migration](https://www.scaleghl.com/services/specialties/clickfunnels-to-highlevel/)
- Compare expected imports, skipped rows and conflicts with the rehearsal report. [GoHighLevel CSV Contact Import](https://www.scaleghl.com/services/specialties/csv-contact-import/)
- Replay a sample and confirm the planned duplicate outcome on both sides. [GoHighLevel Zapier or Make Integration](https://www.scaleghl.com/services/specialties/zapier-make-integration/)
- Force a safe validation error and confirm it surfaces without silently losing the event. [GoHighLevel HighLevel API Integration](https://www.scaleghl.com/services/specialties/highlevel-api-integration/)

<a id="saas"></a>
## SaaS Mode, agency operations and access

[How to test SaaS provisioning after a HighLevel checkout](https://www.scaleghl.com/services/implementation-library/saas/)

- Complete a supported test purchase and compare provisioning and permissions with the plan. [GoHighLevel SaaS Mode Configuration](https://www.scaleghl.com/services/specialties/saas-mode-configuration/)
- Provision one synthetic buyer and verify the resulting access and assets. [GoHighLevel SaaS Client Provisioning Setup](https://www.scaleghl.com/services/specialties/saas-client-provisioning/)
- Compare one supported test or reconciled sample with the pricing decision sheet. [GoHighLevel SaaS Billing and Usage Rebilling](https://www.scaleghl.com/services/specialties/saas-billing-rebilling/)
- Move a controlled account and check preserved assets, access and next billing expectation. [GoHighLevel SaaS Plan Migration](https://www.scaleghl.com/services/specialties/saas-plan-migration/)
- Import into a controlled location and replace one required custom value. [GoHighLevel Agency Snapshot Build](https://www.scaleghl.com/services/specialties/snapshot-build/)
- Replay a controlled enrollment before and after the rollout with expected outcomes documented. [GoHighLevel Live Snapshot Rollout](https://www.scaleghl.com/services/specialties/snapshot-rollout/)
- Open supported customer surfaces in a signed-out session and check the displayed brand. [GoHighLevel White-Label Branding Setup](https://www.scaleghl.com/services/specialties/white-label-branding/)
- Log in as a controlled limited role and verify both allowed and blocked tasks. [GoHighLevel User Roles and Permissions Setup](https://www.scaleghl.com/services/specialties/user-roles-permissions/)
- Walk a fictitious new account through intake, build and sign-off. [GoHighLevel Agency Onboarding SOP Build](https://www.scaleghl.com/services/specialties/agency-onboarding-sop/)

<a id="payments"></a>
## Payments, documents and commerce

[How to verify payment and fulfillment states in GoHighLevel](https://www.scaleghl.com/services/implementation-library/payments/)

- Use supported test mode to verify the correct destination and event. [GoHighLevel Stripe Connection Setup](https://www.scaleghl.com/services/specialties/stripe-connection/)
- Mark or pay a supported test invoice and verify future reminders exit. [GoHighLevel Invoice Automation](https://www.scaleghl.com/services/specialties/invoice-automation/)
- Open the link as a visitor and test the supported checkout outcome. [GoHighLevel Payment Link Setup](https://www.scaleghl.com/services/specialties/payment-links/)
- Simulate a supported failed renewal or cancellation event and verify the agreed access state. [GoHighLevel Subscription Lifecycle Automation](https://www.scaleghl.com/services/specialties/subscription-automation/)
- Send a controlled estimate and confirm acceptance updates the correct record. [GoHighLevel Estimate and Proposal Setup](https://www.scaleghl.com/services/specialties/estimates-and-proposals/)
- Complete a controlled signature and verify its approval or fulfillment event. [GoHighLevel Documents and E-Signature Workflow](https://www.scaleghl.com/services/specialties/documents-and-signatures/)
- Buy one controlled SKU in supported test mode and verify the correct amount and order record. [GoHighLevel HighLevel Online Store Setup](https://www.scaleghl.com/services/specialties/store-setup/)
- Replay the same controlled paid event and verify fulfillment runs only as agreed. [GoHighLevel Order Fulfillment Automation](https://www.scaleghl.com/services/specialties/order-fulfillment-automation/)
- Start two controlled checkouts and complete one before the reminder window. [GoHighLevel Abandoned Checkout Automation](https://www.scaleghl.com/services/specialties/abandoned-checkout/)

<a id="reputation"></a>
## Reputation, ads and local marketing

[How to trace a local lead from campaign to client handoff](https://www.scaleghl.com/services/implementation-library/reputation/)

- Use one controlled eligible record and one opted-out control and inspect the queue. [GoHighLevel Review Request Workflow](https://www.scaleghl.com/services/specialties/review-request-workflow/)
- Confirm the verified location and visible profile match before enabling workflows. [GoHighLevel Google Business Profile Connection](https://www.scaleghl.com/services/specialties/google-business-profile-connection/)
- Complete one controlled job per location and verify each request points to its own approved profile. [GoHighLevel Multi-Location Reputation Setup](https://www.scaleghl.com/services/specialties/multi-location-reputation/)
- Route a synthetic difficult review to the required staff owner. [GoHighLevel Review Response Workflow Setup](https://www.scaleghl.com/services/specialties/review-response-operations/)
- Schedule a controlled draft or test on an approved channel and confirm intended timing. [GoHighLevel Social Planner Setup](https://www.scaleghl.com/services/specialties/social-planner-setup/)
- Send a platform test lead and trace source, owner and workflow enrollment. [GoHighLevel Meta Lead Ads to HighLevel Setup](https://www.scaleghl.com/services/specialties/meta-lead-ads/)
- Trace a controlled event and verify duplicate handling at the reporting destination. [GoHighLevel Google Ads Conversion Tracking Setup](https://www.scaleghl.com/services/specialties/google-ads-conversion-tracking/)
- Land from a tagged URL and verify the expected fields on the final test record. [GoHighLevel Lead Source and UTM Attribution Setup](https://www.scaleghl.com/services/specialties/lead-attribution-setup/)
- Scan the proof artwork on two device types and verify destination and campaign parameters. [GoHighLevel QR Campaign Tracking Setup](https://www.scaleghl.com/services/specialties/qr-campaign-tracking/)

<a id="learning"></a>
## Client portals, courses and memberships

[How to verify portal access after a course purchase](https://www.scaleghl.com/services/implementation-library/learning/)

- Sign in as two controlled members and compare the content each may see. [GoHighLevel Client Portal Setup](https://www.scaleghl.com/services/specialties/client-portal-launch/)
- Cancel a controlled membership and verify the agreed retained or removed access. [GoHighLevel Membership Access Automation](https://www.scaleghl.com/services/specialties/membership-access-setup/)
- Check a new learner sees the intended first module and locked lessons behave as agreed. [GoHighLevel Course Structure Build](https://www.scaleghl.com/services/specialties/course-structure-build/)
- Compare key lessons and one sample learner experience before opening access. [GoHighLevel Course Migration](https://www.scaleghl.com/services/specialties/course-migration/)
- Enter as non-admin and confirm gated discussions are only available to the intended group. [GoHighLevel HighLevel Community Setup](https://www.scaleghl.com/services/specialties/community-setup/)
- Complete a controlled learner run and check the certificate fields and trigger. [GoHighLevel Course Certificate Setup](https://www.scaleghl.com/services/specialties/certificate-setup/)
- Apply one controlled affiliate link and verify the conversion record and review status. [GoHighLevel Affiliate Manager Setup](https://www.scaleghl.com/services/specialties/affiliate-manager-setup/)
- Register a sample attendee and confirm the reminder time and handoff logic. [GoHighLevel Webinar Registration and Follow-Up](https://www.scaleghl.com/services/specialties/webinar-registration-setup/)
- Use supported test payment and confirm the enrolled member sees the correct course. [GoHighLevel Paid Course Checkout Setup](https://www.scaleghl.com/services/specialties/paid-content-checkout/)

<a id="ops"></a>
## Reporting, testing and ongoing operations

[How to reconcile a GoHighLevel dashboard with underlying records](https://www.scaleghl.com/services/implementation-library/ops/)

- Compare the same date range and location with underlying records. [GoHighLevel Agency Reporting Dashboard Setup](https://www.scaleghl.com/services/specialties/agency-reporting-dashboard/)
- Compare hand-counted controlled opportunities with the reported total. [GoHighLevel Pipeline Reporting Setup](https://www.scaleghl.com/services/specialties/pipeline-reporting/)
- Check that a rescheduled controlled appointment follows the agreed counting rule. [GoHighLevel Appointment Reporting Setup](https://www.scaleghl.com/services/specialties/appointment-reporting/)
- Create one invalid controlled record and verify the exception gets surfaced. [GoHighLevel CRM Data Quality Checks](https://www.scaleghl.com/services/specialties/data-quality-monitoring/)
- Reproduce a controlled validation failure and verify it is found through the procedure. [GoHighLevel Workflow Monitoring Setup](https://www.scaleghl.com/services/specialties/workflow-monitoring/)
- Run one end-to-end case, one negative case and one replay with evidence for each. [GoHighLevel Implementation QA and Acceptance Testing](https://www.scaleghl.com/services/specialties/implementation-qa/)
- Have a learner complete one controlled task and explain what to do on failure. [GoHighLevel HighLevel Team Training](https://www.scaleghl.com/services/specialties/highlevel-training/)
- Have the recipient find a workflow and repeat one acceptance check independently. [GoHighLevel HighLevel Admin Handoff](https://www.scaleghl.com/services/specialties/admin-handoff/)
- Run one sample ticket from intake through acceptance and record the handoff. [GoHighLevel Ongoing GoHighLevel Technical Support](https://www.scaleghl.com/services/specialties/ongoing-technical-support/)

