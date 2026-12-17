# Changelog

## 0.11.0 (2026-12-17)

Full Changelog: [v0.10.0...v0.11.0](https://github.com/moderation-api/cli/compare/v0.10.0...v0.11.0)

### API changes

- `GET /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `GET /webhooks`: added the new `CONTENT_REJECTED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- webhook `content.allowed` added
- webhook `content.rejected` added
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`

## 0.10.0 (2026-12-14)

Full Changelog: [v0.9.0...v0.10.0](https://github.com/moderation-api/cli/compare/v0.9.0...v0.10.0)

### API changes

- webhook `queue_item.new` added
- `POST webhook:author.action`: added the new required request property `data/object/moderator`
- `POST webhook:author.blocked`: added the new required request property `data/object/moderator`
- `POST webhook:author.suspended`: added the new required request property `data/object/moderator`
- `POST webhook:author.unblocked`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.action`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.action`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new optional request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new required request property `data/object/item/severity`

## 0.9.0 (2026-12-02)

Full Changelog: [v0.8.0...v0.9.0](https://github.com/moderation-api/cli/compare/v0.8.0...v0.9.0)

### ⚠ Breaking changes

- `POST webhook:campaign.new_brand_name`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.new_website`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.paused`: added the new required request property `data/object/useCases`
- `POST webhook:campaign.resumed`: added the new required request property `data/object/useCases`
- `POST webhook:campaign_cluster.allowed`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.new`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.rejected`: added the new required request property `data/object/campaign/useCases`

### API changes

- `POST webhook:campaign.new_brand_name`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.new_website`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.paused`: removed the request property `data/object/useCase`
- `POST webhook:campaign.resumed`: removed the request property `data/object/useCase`
- `POST webhook:campaign_cluster.allowed`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.new`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.rejected`: removed the request property `data/object/campaign/useCase`
- a breaking change was detected but the version is still `1.1.0`
- `GET /brands`: endpoint added
- `POST /brands`: endpoint added
- `DELETE /brands/{id}`: endpoint added
- `GET /brands/{id}`: endpoint added
- `PUT /brands/{id}`: endpoint added
- `GET /campaigns`: endpoint added
- `POST /campaigns`: endpoint added
- `DELETE /campaigns/{id}`: endpoint added
- `GET /campaigns/{id}`: endpoint added
- `PUT /campaigns/{id}`: endpoint added

## 0.8.0 (2026-11-30)

Full Changelog: [v0.7.0...v0.8.0](https://github.com/moderation-api/cli/compare/v0.7.0...v0.8.0)

### API changes

- `GET /webhooks`: added the new `BRAND_BLOCKED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `BRAND_ENABLED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- a breaking change was detected but the version is still `1.1.0`
- webhook `brand.blocked` added
- webhook `brand.enabled` added
- webhook `campaign.new_brand_name` added
- webhook `campaign.new_website` added
- webhook `campaign.paused` added
- webhook `campaign.resumed` added
- webhook `campaign_cluster.allowed` added
- webhook `campaign_cluster.new` added
- webhook `campaign_cluster.rejected` added
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`

## 0.7.0 (2026-11-30)

Full Changelog: [v0.6.1...v0.7.0](https://github.com/moderation-api/cli/compare/v0.6.1...v0.7.0)

### API changes

- `GET /actions`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/automation`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/automation`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/policies`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/policies`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/summary`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/summary`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/volumes`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/volumes`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/block`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/suspend`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/unblock`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /channels/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/allow`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/reject`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /feedback`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate`: added the new `brand_block` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_drift` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_paused` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/image`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/text`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /projects/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/api-keys`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/api-keys`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{projectId}/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/items`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /queue/{id}/items/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/stats`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /webhooks`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- a breaking change was detected but the version is still `1.1.0`
- `GET /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `GET /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the new optional request property `casebookRuleEnabled`
- `PUT /channels/{id}`: added the new optional request property `casebookRulePosition`
- `PUT /channels/{id}`: added the new optional request property `ruleDefaultAction`
- `PUT /channels/{id}`: added the new optional request property `ruleEvaluationMode`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdBlock`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdReview`
- `PUT /channels/{id}`: added the new optional request property `severityTriageEnabled`
- `PUT /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /channels/{id}/guidelines`: endpoint added
- `PATCH /channels/{id}/guidelines`: endpoint added
- `GET /channels/{id}/policies`: endpoint added
- `PATCH /channels/{id}/policies`: endpoint added
- `POST /channels/{id}/policies/{policyId}/upgrade`: endpoint added
- `GET /channels/{id}/rules`: endpoint added
- `POST /channels/{id}/rules`: endpoint added
- `GET /channels/{id}/rules/fields`: endpoint added
- `POST /channels/{id}/rules/simulate`: endpoint added
- `GET /channels/{id}/wordlists`: endpoint added
- `PATCH /channels/{id}/wordlists`: endpoint added
- `POST /moderate`: added the new optional request property `campaign`
- `POST /moderate`: added the optional property `campaign` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRuleEnabled` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRulePosition` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleDefaultAction` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleEvaluationMode` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdBlock` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdReview` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityTriageEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /queue/{id}/items`: added the new enum value `ROBOCALL_DESC` to the `query` request parameter `sort`
- `DELETE /rules/{id}`: endpoint added
- `GET /rules/{id}`: endpoint added
- `PUT /rules/{id}`: endpoint added

## 0.6.1 (2026-11-09)

Full Changelog: [v0.6.0...v0.6.1](https://github.com/moderation-api/cli/compare/v0.6.0...v0.6.1)

### API changes

- `POST /moderate`: added the new `hidden_lookalike` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `POST /moderate`: added the new `leetspeak` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `DELETE /wordlist/{id}`: endpoint added

## 0.6.0 (2026-10-28)

Full Changelog: [v0.5.0...v0.6.0](https://github.com/moderation-api/cli/compare/v0.5.0...v0.6.0)

### API changes

- `POST /actions/execute`: added the new optional request property `createCasebookCase`
- `POST /actions/execute`: added the new optional request property `moderator`
- `POST /authors/{id}/block`: endpoint added
- `POST /authors/{id}/suspend`: endpoint added
- `POST /authors/{id}/unblock`: endpoint added
- `POST /content/{id}/allow`: endpoint added
- `POST /content/{id}/reject`: endpoint added

## 0.5.0 (2026-10-26)

Full Changelog: [v0.4.0...v0.5.0](https://github.com/moderation-api/cli/compare/v0.4.0...v0.5.0)

### ⚠ Breaking changes

- `GET /authors`: removed the enum value `reportCount` from the `query` request parameter `sortBy`
- `GET /queue/{id}`: the response property `queue/description` became nullable for the status `200`
- `GET /queue/{id}`: removed the required property `queue/filter` from the response with the `200` status
- `GET /queue/{id}/items`: added `subschema #1, subschema #2` to the `data/items/content` response property `anyOf` list for the response status `200`
- `GET /queue/{id}/items`: the response property `data/items/authorId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/labels/items/flagged` became optional for the status `200`
- `GET /queue/{id}/items`: the `data/items/content` response's property `type` changed from `string` to `any` for status `200`
- `POST /queue/{id}/items/{itemId}/resolve`: removed the request body
- `POST /queue/{id}/items/{itemId}/unresolve`: removed the request body
- `GET /queue/{id}/stats`: the response property `topReviewers/items/name` became nullable for the status `200`
- `GET /queue/{id}/stats`: the response property `topReviewers/items/userId` became nullable for the status `200`
- `GET /queue/{id}/stats`: removed the required property `actionStats` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `reviewStats/averageTimeToReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/averageTimePerReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/topActions` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `trends/flaggedContentTrends` from the response with the `200` status

### API changes

- `GET /actions`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: deleted the `query` request parameter `contentTypes`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortDirection`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortField`
- a breaking change was detected but the version is still `1.1.0`
- `GET /analytics/authors`: endpoint added
- `GET /analytics/automation`: endpoint added
- `GET /analytics/channels`: endpoint added
- `GET /analytics/policies`: endpoint added
- `GET /analytics/summary`: endpoint added
- `GET /analytics/volumes`: endpoint added
- `POST /feedback`: endpoint added
- `GET /queue`: endpoint added
- `GET /queue/{id}`: the `queue/resolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/totalItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/unresolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: added the required property `queue/isDefault` to the response with the `200` status
- `GET /queue/{id}/items`: added the new optional `query` request parameter `sort`
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/manual` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/matches` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/shadow_flagged` to the response with the `200` status
- `GET /queue/{id}/items`: removed the optional property `data/items/actions` from the response with the `200` status
- `GET /queue/{id}/items`: the response property `data/items/authorId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became required for the status `200`
- `GET /queue/{id}/items`: added the required property `data/items/contentId` to the response with the `200` status
- `GET /queue/{id}/items`: added the required property `data/items/severity` to the response with the `200` status
- `POST /queue/{id}/items/resolve`: endpoint added
- `POST /queue/{id}/items/{itemId}/resolve`: removed the optional property `comment` from the response with the `200` status
- `POST /queue/{id}/items/{itemId}/unresolve`: the `status` response property for the response status `200` was restricted to a list of enum values
- `GET /queue/{id}/stats`: removed the optional property `topReviewers/items/accuracyScore` from the response with the `200` status
- `GET /queue/{id}/stats`: the `reviewStats/totalPending` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `reviewStats/totalReviewed` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `topReviewers/items/reviewCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `trends/dailyReviewCounts/items/count` response's property `type` was narrowed from `number` to `integer` for status `200`
- `POST /wordlist`: endpoint added

## 0.4.0 (2026-10-23)

Full Changelog: [v0.3.3...v0.4.0](https://github.com/moderation-api/cli/compare/v0.3.3...v0.4.0)

### API changes

- `POST /projects/{id}/api-keys`: endpoint added

## 0.3.3 (2026-10-23)

Full Changelog: [v0.3.2...v0.3.3](https://github.com/moderation-api/cli/compare/v0.3.2...v0.3.3)

### Chores

- Update the generated code.

## 0.3.2 (2026-10-23)

Full Changelog: [v0.3.1...v0.3.2](https://github.com/moderation-api/cli/compare/v0.3.1...v0.3.2)

### Chores

- Update the generated code.

## 0.3.1 (2026-10-23)

Full Changelog: [v0.3.0...v0.3.1](https://github.com/moderation-api/cli/compare/v0.3.0...v0.3.1)

### Chores

- Update the generated code.

## 0.3.0 (2026-10-22)

Full Changelog: [v0.2.1...v0.3.0](https://github.com/moderation-api/cli/compare/v0.2.1...v0.3.0)

### ⚠ Breaking changes

- `GET /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /webhooks`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`

### API changes

- a breaking change was detected but the version is still `1.1.0`

## 0.2.1 (2026-10-22)

Full Changelog: [v0.2.0...v0.2.1](https://github.com/moderation-api/cli/compare/v0.2.0...v0.2.1)

### Chores

- Update the generated code.

## 0.2.0 (2026-10-22)

Full Changelog: [v0.1.0...v0.2.0](https://github.com/moderation-api/cli/compare/v0.1.0...v0.2.0)

### API changes

- Update to the latest API spec.

## 0.1.0 (2026-10-22)

The first release of `modapi`, the Moderation API command-line interface.

```bash
curl -fsSL https://raw.githubusercontent.com/moderation-api/cli/main/scripts/install.sh | bash
```

- Every API endpoint as a command, for example `modapi content submit` and `modapi authors list`.
- Reads your key from `MODAPI_SECRET_KEY`, the OS keychain (`modapi configure`) or `--secret-key`.
- JSON output and `--jq` filters for scripts, `--all` to fetch every page, and `--dry-run` to see a request without sending it.
- Built for AI coding agents: `--usage` and `--schema` describe every command and request body.
