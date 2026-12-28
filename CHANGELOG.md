## Changelog

6.0.12 - 2026-12-28
- Updated translations
- Updated dependencies

6.0.11 - 2026-12-21
- Updated translations

6.0.10 - 2026-12-14
- Updated translations
- Updated dependencies

6.0.9 - 2026-12-07
- Updated translations
- Updated dependencies

6.0.8 - 2026-11-30
- Updated translations
- Updated dependencies

6.0.7 - 2026-11-16
- OpenAPI spec requests for an unknown plugin, or one whose spec has not been generated yet, now return HTTP 404, and ones with a malformed plugin name or unsupported format HTTP 400
- Updated dependencies

6.0.6 - 2026-11-09
- Updated dependencies

6.0.5 - 2026-11-02
- Updated dependencies

6.0.4 - 2026-10-26
- Updated dependencies
- Response values that can be of several types, such as decimal metrics, are no longer documented as possibly being arrays, which the updated dependencies would otherwise log warnings for during the daily API specification task

6.0.3 - 2026-10-12
- Fixed API requests with `format=yaml` failing with an error on production builds

6.0.2 - 2026-10-05
- Fixed the daily API specification task logging errors, and so failing scheduled archiving, for XML responses that list values keyed by ID, such as FormAnalytics.getAllGoals
- Fixed the XML response schema for rows that combine attributes with nested elements, which lost the attributes, repeated the elements or made the daily task log an error
- Fixed the XML response schema leaving out nested attributes and elements that only some rows have, such as the sub-widgets of API.getReportPagesMetadata
- Fixed the plugin cards on the API Reference page picking up the Marketplace's card style, and the API method panels staying light in dark mode

6.0.1 - 2026-08-31
- Hardened OpenAPI example generation so that it only ever queries read-only endpoints, and only anonymously
- Hardened generation of the API annotations file so untrusted characters in example responses cannot alter its structure
- Removed the deprecated `ApiReference.shouldAllowLocalRequests` event, which no longer affected generation

6.0.0 - 2026-08-10
- Compatibility with Matomo 6

5.0.5 - 2027-07-06
- Updated symfony/yaml to v7.4.14

5.0.4 - 2026-06-29
- Removed eager fetching of Matomo URL 

5.0.3 - 08/06/2026
- Improved wording of authorization buttons and help text
- Cleaned up styling on input fields

5.0.2 - 25/05/2026
- Updated FAQ

5.0.1 - 25/05/2026
- Added fix for endpoints that don't return valid API responses

5.0.0
- Initial release of ApiReference plugin
