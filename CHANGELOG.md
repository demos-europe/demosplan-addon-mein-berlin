# CHANGELOG

## UNRELEASED
## v0.39 (2026-12-08)
- Document the character limits of the procedure fields in the README (BEAA2-48)

## v0.38 (2026-12-08)
- Add the help text for the public procedure description in the basic settings (`text.procedure.description.wizard.interface`), naming the 250 character limit on mein.berlin.de (BEAA2-48)

## v0.37 (2026-11-12)
- Fix the organisation dropdown in "Organisation verwalten" and the district select in the basic settings of a procedure showing another district than the saved one after a reload: the selects are built only when their data and the districts are loaded, and the selected value is passed to the select directly; every organisation select has its own id (BEAA2-47)

## v0.36 (2026-11-03)
- Add the table `addon_mein_berlin_district` with the mein.berlin.de organisation ID per Berlin district and a JSON:API resource `MeinBerlinAddonDistrict` for it (BEAA2-44)
- Build the organisation dropdown and the district select of a procedure, including the district preselection, from the district catalog instead of hard coded values; the organisation dropdown shows the mein.berlin.de organisation ID in front of the office name (e.g. "29 – Bezirksamt Lichtenberg"), the district select of a procedure keeps the district names (BEAA2-44)
- The mein.berlin.de organisation ID of a district is changed on the page "mein.berlin.de Organisations-IDs" only: all organisations that use the old ID get the new one, and procedures that were already communicated with the old ID are released (their bplanId is cleared and the old values are logged), so they are created again with the new ID. The user has to confirm a warning before. The organisation dropdown only offers the IDs of the districts and warns in the same way when an organisation gets another ID. An organisation ID must be a whole number without leading zeros now (BEAA2-44)
- Add the page "mein.berlin.de Organisations-IDs" (menu entry in the administration menu) where the Mandanten-Administration maintains the mein.berlin.de organisation ID of each district; an ID can belong to one district only. Requires the core support for addon menu entries and pages, and for addons cancelling the save of an organisation (BEAA2-44)

## v0.35 (2026-10-19)
- **feat BEAA2-32**: Send a mail to the agency main email address if a procedure, or a change of it, could not be transferred to mein.berlin.de (creating as well as updating, also on automatic phase switches). The mail names the reason and contains technical details (category, HTTP status, truncated response). Subject and body are built by the addon and sent via the generic core mail template `dm_schlussmitteilung`, no mail template has to be added. Optional environment variables: `MEIN_BERLIN_FAILURE_MAIL_SUPPORT_ADDRESS` (contact named in the mail) and `MEIN_BERLIN_FAILURE_MAIL_CC` (comma separated cc recipients). Not covered: failures when saving the district or the interface checkbox (the user sees the error on screen, no mail is sent). Requires a demosplan-addon release containing `MailServiceInterface`.
- `MeinBerlinCommunicationException` carries an error category, the HTTP status and the truncated response body

## v0.34 (2026-10-15)
- **feat BEAA2-42**: The RSS feed can be restricted to procedures in certain public phases (Verfahrensschritte) with the query parameter `VERFAHRENSSCHRITT`, e.g. `?VERFAHRENSSCHRITT=("Beteiligung Öffentlichkeit","Auswertung Öffentlichkeit")`. Single names, quoted names, lists and the array notation are supported. Without the parameter the feed is unchanged.

## v0.33 (2026-10-06)
- Limit procedure pictogram copyright to 120 and alt text to 80 characters (BEAA2-45)

## v0.32 (2026-07-03)
- **fix**: Pre-select existing mein.berlin organisation ID in org/procedure dropdowns — prevents TypeError crash when API returns `data: null` for relationship items belonging to other customers, which was silently aborting the mounted callback and triggering a create instead of an update

## v0.31 (2026-06-02)
- **fix DPLAN-17776**: Limit the procedure pictogram alt text input to 79 characters, since mein.berlin.de rejects alt text of 80 or more characters

## v0.30 (2026-05-26)
**Integrate ProcedurePhaseDefinition into MeinBerlin communication (DPLAN-16766)**
- Replace `getExternalPhaseKeys()`/`getPublicParticipationPhase()` with `getPublicParticipationPhasePermissionset()` in `MeinBerlinAddonRelationService`
- Replace `getPhaseNameWithPriorityExternal()` with `getPhaseDefinition()->getName()` for phase name resolution
- `RelevelantProcedurePhasePropertiesForMeinBerlinCommunication` now uses `phaseDefinition` instead of `name`
- `MeinBerlinUpdateProcedureService` resolves a `ProcedurePhaseDefinitionInterface` instance in the public-phase change set to its name before sending the update to MeinBerlin
- Remove `GlobalConfigInterface` dependency from `RssFeedController`

## v0.29 (2026-05-20)
- **chore DPLAN-17129**: Align composer dependencies with core's Doctrine ORM v3 upgrade
    - Widen `demos-europe/demosplan-addon` constraint from `~v0.67` to `^0.71`
    - Add explicit pins: `doctrine/orm: ^3.3`, `doctrine/dbal: ^3`, `doctrine/persistence: ^2.0 || ^3.0`
    - `doctrine/orm` pin is required because none of the transitive constraints demand v3 — without it, Composer resolves orm to v2.10, producing a mixed-major vendor tree that crashes at install with "The $reportFieldsWhereDeclared argument is no longer supported"
    - `doctrine/dbal: ^3` blocks a transitive escalation to DBAL v4 triggered by carbon-doctrine-types 3.2.0; forces a downgrade of carbon-doctrine-types to 2.1.0
    - Resolved versions now match core: orm 3.6.5, dbal 3.10.5, persistence 3.4.4, edt-* 0.28.0
    - No addon code changes needed — entities were already PHP 8 attribute-mapped and repos already use `getEntityManager()` / `generateId()`

## v0.29-rc1 (2026-04-29)
**Replace legacy phase string APIs with ProcedurePhaseDefinition (DPLAN-16766)**
- Replace `getExternalPhaseKeys()`/`getPublicParticipationPhase()` with `getPublicParticipationPhasePermissionset()` in `MeinBerlinAddonRelationService`
- Replace `getPhaseNameWithPriorityExternal()` with `getPhaseDefinition()->getName()` for phase name resolution
- Update `RelevelantProcedurePhasePropertiesForMeinBerlinCommunication` to use `phaseDefinition` instead of `name`
- Remove `GlobalConfigInterface` dependency from `RssFeedController`

## v0.28 (2026-04-13)
- **fix BEAA2-39**: Support multiple orgs sharing the same meinBerlin organisation ID in RSS feed

## v0.27 (2026-02-27)
- save meinBerlin response in log prior to payload to avoid stripping the response
- **BEAA2-40**: Truncate tile_image base64 in error logs to reduce log size
- **BEAA2-40**: Skip mein-berlin create and show error message to user when no coordinate (point) is set on the procedure

## v0.26 (2026-02-24)
- **BEAA2-39**: Remove prefix in rss feed

## v0.25 (2026-02-20)
- bump demosplan-addon version from v0.66 to v0.67

## v0.24 (2026-02-20)
- bump demosplan-addon version from v0.64 to v0.66

## v0.23 (2026-01-27)
- **fix BEAA2-33**: Revert tile_image optional fix - allow empty tile_image in API requests
  - MeinBerlin API will be updated to accept empty tile_image values
  - tile_image field is now always sent, even if empty (reverts previous fix)
  - Affects both CREATE (POST) and UPDATE (PATCH) requests to mein.berlin API

## v0.22 (2026-01-23)
- bump demosplan-addon version from v0.64 to v0.65

## v0.21 (2026-01-16)
- fix: Typo in translation key for district label (Kierzadar --> Kiezradar)
- **feat BEAA2-37**: Activate interface through warning modal
    - Click on 'activate interface'-button in the modal checks the interface checkbox
    - Success notification
- **fix BEAA2-33**: Make tile_image parameter optional in MeinBerlin API requests
  - Only send tile_image when a pictogram is actually uploaded
  - Remove tile_image from payload if empty to prevent "tile_image darf nicht leer sein" error
  - Affects both CREATE (POST) and UPDATE (PATCH) requests to mein.berlin API

## v0.20 (2026-01-08)
- **fix BEAA2-33**: Rename district parameter to administrative_district in MeinBerlin API
  - Update MEIN_BERLIN_DISTRICT constant from 'district' to 'administrative_district'
  - Affects both CREATE (POST) and UPDATE (PATCH) requests to mein.berlin API

## v0.19 (2025-12-17)
- **feat BEAA2-28**: Add district mapping migration for molkenmarkt procedure
  - Map molkenmarkt procedure (Bebauungsplan 1-14-1) to Mitte district (mi)
  - Add migration Version20251216175007 with up/down methods

## v0.18 (2025-12-09)
- **feat BEAA2-28**: Add district mapping migration for alte-gaertnerei procedure
  - Map alte-gaertnerei procedure to Pankow district (pa)
  - Add migration Version20251209123738 with up/down methods

## v0.17 (2025-12-05)
- **feat BEAA2-29**: Validation for the mein.berlin pictogram upload feature
  - Validate dimensions and format: only PNG, JPEG, and GIF files are accepted, min. 500x300px
  - Validate in real-time: Checks happen immediately after upload via @upload-success event
  - Load Image: Uses new Image() API to validate actual image dimensions from the server
  - Remove invalid file, add error and warning notifications
  - Prevent uploading pictogram, copyright- and alt text if Berlin oragId missing, add error notification

- **feat BEAA2-28**: Replace B-Plan number field with district dropdown
  - Replace `procedureShortName` (VARCHAR 255) with `district` (VARCHAR 2) field
  - Add migration to rename column and populate district from organisation mapping
  - Map 12 Berlin districts + 1 city-wide option using organisation IDs
  - Add special migration for 3 production procedures requiring manual district mapping
  - Rename `dplanId` to `bplanId` for API consistency with mein.berlin URL parameter
  - Update Vue component to use district field instead of procedureShortName
  - Remove obsolete translation keys and update to district-based translations
  - Fix test suite bootstrap configuration and update tests for new field names
  - Block district selection in onChange() when !hasBerlinOrgaIdand reset dropdown to placeholder after
    invalid selection attempt

- **feat BEAA2-27**: Add explicit interface activation control for mein.berlin.de data transmission
  - Add `isInterfaceActivated` boolean field to `MeinBerlinAddonEntity` to control data transmission
  - Replace pictogram requirement with explicit activation flag
  - Migration automatically activates interface for already transmitted procedures (with dplan_id)
  - Group mein-berlin fields together in the 'Verfahrensschritt Öffentlichkeit' section
  - Add UI checkbox with German translations for activation control
  - Disable checkbox if procedure has already been transmitted, add notification 
  - Disable checkbox if Berlin OrgaId is missing, add notification 
  - Add pictogram-Vue component (not a required field anymore)
  - Rename the addon.additional.field hook to interface.fields.to.transmit
  - Rename MeinBerlinAdditionalField to MeinBerlinAdditionalFields (there are more than 1 field now)

- **chore**: Add release.sh script to automate version releases
  - Updates CHANGELOG.md, composer.json, and package.json with new version
  - Creates git tag and pushes to remote

- added/merged minor version content of v0.15.1

## v0.16 (2025-10-15)
- update demos-europe/demosplan-addon to v0.64

## v0.15.1 (2025-11-07)
- change public participation start and end dates to include the time. (Y-m-d\TH:i ISO 8601 without seconds)
  The endDate time is per default (ProcedureRepository::generateObjectValues) at 23:59
- The startDate time is per default (CoreRepository::convertUserInputDate) at 02:00

## v0.15 (2025-09-03)
- update demos-europe/demosplan-addon to v0.60

## v0.14 (2025-08-04)
- update demos-europe/demosplan-addon to v0.59

## v0.13.1 (2025-08-07)
- fix: public participation phase in rss feed

## v0.13 (2025-05-21)
- fix: save meinBerlin organisationId at the orga 

## v0.12 (2025-05-20)
- Make Addon work with Tailwind 4

## v0.11 (2025-05-14)
- add missing test namespaces
- update to symfony 6
- do not duplicate link to procedure

## v0.10 (2025-04-01)
- dynamically set real project url
- do not fail request when procedure is already saved in database

## v0.9 (2025-03-29)
- do not send anything if no relevant changes have been found
- add logger calls
- fix tests

## v0.8 (2025-02-12)
 - migration to add missing access control permission for pictogram restrictions
   for already established meinBerlin orgaRelations.

## v0.7 (2025-02-11)
- Enable core permission 'field_procedure_pictogram_resolution_restriction' dynamically to be
  able to check for pictogram related restrictions regarding this addon within the core.
  Restrictions are 300x500px and 5MB max size.
  [MeinBerlinAddonOrganisationResourceType::addAccessControlPictogramPermission](./src/ResourceType/MeinBerlinAddonOrganisationResourceType.php)

## v0.6 (2025-02-06)
- fix: avoid unnecessary requests to fetch dropdown options

## v0.5 (2025-01-29)
- always enable addon when called via cli as subdomain is never set

## v0.4 (2025-01-28)
- add entry link and encoding

## v0.3 (2025-01-17)
- remove unused params
- enable addon only for specific customer, defined by param `mein_berlin_subdomain`

## v0.2 (2025-01-06)
- add the pictogram to the list of mandatory fields for a meinBerlin communication.
  procedures will now only be created at meinBerlin if a pictogram has also been set.
  documentation of v0.1 has been updated accordingly.
- fix getting procedureShortName from procedure
  the property had to be set at the [MeinBerlinAddonEntity::procedureShortName](./src/Entity/MeinBerlinAddonEntity.php)
  before the getter can be used.
- fix strict type hint to null or string in [MeinBerlinProcedurePictogramFileHandler::checkForPictogramAndGetBase64FileString](./src/Logic/MeinBerlinProcedurePictogramFileHandler.php)
- Add coordinate transfor helper class and implemented its usage for updates and create messages
  [MeinBerlinCoordinateTransformer::getCoordinateAsGeoJSON](./src/Logic/MeinBerlinProcedureSettingsCoordinateHandler.php)

## v0.1 (2024-12-20)
Basic Feature Implementation:
Ticket: https://demoseurope.youtrack.cloud/issue/BEAA2-10/AP-1-Schnittstellenumsetzung-zwischen-DiPlanBeteiligung-und-mein.berlin.de

procedures will be communicated to meinBerlin if:
- An organisationId for mein Berlin has been assigned to an orga by the customer-administration
  [MeinBerlinAddonOrgaRelation::meinBerlinOrganisationId](./src/Entity/MeinBerlinAddonOrgaRelation.php)
- A procedureShortName aka 'Bebauungsplannummer' has been set for a procedure of an orga 
  with meinBerlin organisationId by an FP-A
  [MeinBerlinAddonEntity::procedureShortName](./src/Entity/MeinBerlinAddonEntity.php)
- The procedure is in a public visible phase (premissionset read/write)
  [MeinBerlinCommunicationHelper::checkProcedurePublicPhasePermissionsetNotHidden](./src/Logic/MeinBerlinCommunicationHelper.php)
- The procedure has a pictogram set

When sending a create POST we should get a dplanId in response which:
- signals this procedure has been communicated to meinBerlin
- is required to send updates regarding this procedrue at meinBerlin
  [MeinBerlinAddonEntity::dplanId](./src/Entity/MeinBerlinAddonEntity.php)

after the initial create POST to meinBerlin - an update will be sent for every relevant field that changed.

The procedureShortName aka 'Bebauungsplannummer' will be updated at meinBerlin when
updating the property via resourceType. This update for meinBerlin only contains this field.
[MeinBerlinUpdateProcedureService::updateProcedureShortNameByResourceType](./src/Logic/MeinBerlinUpdateProcedureService.php)
All other relevant fields will be handled by the PostProcedureUpdatedEvent which may update
multiple relevant fields for meinBerlin at once.
[MeinBerlinUpdateProcedureService::updateMeinBerlinProcedureEntry](./src/Logic/MeinBerlinUpdateProcedureService.php)

The organisationId shall be updatable only if the id is not in use.
Meaning no procedures of that orga are communicated to meinBerlin yet. 
(reason the id is used by update-url-requests)
[MeinBerlinAddonOrgaRelationRepository::getProceduresOfOrgaWithExistingDplanId](./src/Repository/MeinBerlinAddonOrgaRelationRepository.php)

The procedureShortName aka 'Bebauungsplannummer' can be updated freely but can not be deleted
as it is a required field for meinBerlin.

**There is no delete method support at myBerlin - so deleting a procedure is not handled  yet !!!**
We can only hide the procedrue publicly at meinBerlin by updating the procedure with is_draft -> false

## v0.1 (2024-11-21)

Technical start of the changelog
