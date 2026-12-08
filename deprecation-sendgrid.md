---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-08"

keywords:


subcollection: email-delivery

---

{{site.data.keyword.attribute-definition-list}}

# Deprecation of SendGrid for Email Delivery

SendGrid for Email Delivery is deprecated. As of 05 December 2026, SendGrid is no longer available for purchase. As of 05 November 2027, SendGrid is no longer supported. Existing SendGrid instances continue to operate and remain usable until 05 November 2027.
{: shortdesc}

## Important dates
{: #deprecation-timeline}

The following table describes the details of the deprecation.

| Date | Stage | Description |
| --- | --- | --- |
| 05 December 2026 | End of Marketing (EOM) | End of marketing. After this date, SendGrid is no longer available for purchase. For more information, see [Deprecation details](/docs/ssl-certificates?topic=ssl-certificates-deprecation#deprecation-details). |
| Ongoing | Reminders | Periodic reminders are sent to remaining SSL Certificate users that the end of support date is coming.|
| 05 November 2027 | End of Support (EOS) | SendGrid end of support. For more information, see [Deprecation details](). |
{: caption="Deprecation timeline" caption-side="bottom"}

## Next steps for current users
{: #deprecation-next-steps}

Current SendGrid users need to begin planning their migration strategy to avoid disruption to email delivery workloads after the EOS date.

## Migration options
{: #deprecation-migration-options}

To avoid disruptions to your email delivery workloads, make sure that you evaluate and adopt an alternative email delivery solution before the EOS date. The following replacement options are available.

See the following migration options.

### IBM Cloud Event Notifications (recommended)
{: #deprecation-migration-event-notifications}

IBM Cloud Event Notifications (recommended).

IBM Cloud Event Notifications is the recommended migration path for most clients. Event Notifications provides email delivery capabilities that integrate across IBM Cloud services with notification workflows within your IBM Cloud environment. For more information about IBM Cloud Event Notifications, see [What is Event Notifications?](/docs/event-notifications?topic=event-notifications-en-about). For more information about migrating to Event Notifications, see the [SendGrid migration tutorial](/docs/event-notifications?topic=event-notifications-sendgrid-migration-tutorial).

### Twilio SendGrid
{: #deprecation-migration-twilio}

Direct migration to Twilio SendGrid.

You can also migrate directly to Twilio SendGrid by creating and managing a SendGrid account independently outside of IBM Cloud. This option allows continued use of SendGrid capabilities.

## Plan your migration
{: #deprecation-plan-migration}

Take the following actions to help make sure that you have a successful migration.

* Inventory all applications, services, and workflows that depend on SendGrid Email Delivery.
* Identify replacement services and validate compatibility with existing application integrations.
* Test email delivery functions in the target solution before the production cutover.
* Complete migration activities before the EOS date to minimize operational risk.
* Retain appropriate application and configuration backups throughout the migration process.

## Customer support
{: #deprecation-support}

If you need more help with your SendGrid migration, open a [support case](https://cloud.ibm.com/unifiedsupport/supportcenter){: external} or contact your IBM Cloud representative or Cloud Business Partner.
