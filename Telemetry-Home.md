This service gets device telemetry, rules, and alarms from storage for the UI to display via a RESTful endpoint. This service also allows clients to modify alarms, and create/modify/delete rules.

### Features
1. Gets a list of telemetry messages for specific parameters
1. Gets a list of alarms for specific parameters
1. Gets a single alarm
1. Modifies alarm status
1. Creates Rules
1. Gets a list of rules for specific parameters
1. Gets a single rule
1. Updates Rules
1. Deletes rules

### Components
1. Web Service: API for the UI to retrieve a list of tables and request data from specific tables

### Dependencies
1. DocumentDB Storage
1. Key Value Storage Service
