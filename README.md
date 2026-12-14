# AltaCourses 2.0.0 stable

The first stable component/module release follows successful live deployment reported by the owner on advenire.se, ugl.biz and uglkurser.se. Back up files/database; update the component first, then the five modules and Scheduled Tasks plugin. Do not uninstall. All seven update feeds now advertise stable releases. After updating, production minimum extension stability can be set to Stable. Joomla6.2/PHP8.4 remain required; business schema stays2.0.28.

## Component 2.0.5 — Contacts lists people

Contacts now shows one row per client ID using the latest signup, enquiry or rebooking permitted to the current account. Supplier access is applied before selection; filters apply to the selected latest item. Rebooking has its own label/filter. Latest-contact dates, people totals and pagination reflect the new list. View still opens the same client details and full permitted history. Separate records sharing an email are not merged; no business history, statistics or sending behavior is changed.

**Update the component only.** No schema/options/module/plugin change. Native preservation431, person-list/model/HTTP/detail55, client-edit87 and stable discovery/checksum9 checks passed locally. A synthetic1,000-client/10,000-request load fixture passed25 checks. [Setup and details (repository access required)](https://github.com/markusamanto/altacourse/blob/language-edits/docs/component-2.0.5-contacts.md).

## Component 2.0.4 — rebooking and incoming-business statistics

Attendance forms accept Did not participate/Deltog inte plus a destination as a normal rebooking, just like Unreported/Ej avstämt. Destination attendance remains unreported. Participated plus a destination gives a clear conflict message. Existing ownership, version/duplicate/transaction protections remain; no automatic emails or availability changes.

Dashboard signups/enquiries count each explicitly linked rebooking chain once by original date and original course type, excluding chains whose final request is cancelled. Recent/yearly counts, averages and forecasts use the same rule; separate genuine submissions still count separately. Historical figures may change. Missing legacy lineage is not guessed.

**Update the component only.** No schema/options/module/plugin change. Native preservation431, participation HTTP/concurrency81, chain statistics24, statistics regression73, legacy participation/commission47 and stable discovery/checksum9 checks passed locally. A synthetic10,000-request/1,000-move fixture passed5 checks. [Setup and details (repository access required)](https://github.com/markusamanto/altacourse/blob/language-edits/docs/component-2.0.4-rebooking-statistics.md).

## Component 2.0.3 — supplier email heading

New supplier signup/enquiry emails omit the generated request-ID heading (e.g. Anmälan #9425). Template introduction, localized receipt instructions, secure link and submitted details remain. Existing queued/sent payloads and delivery protections are unchanged. Message language remains a separate component option; select English for English generated labels on ugl.biz.

**Update the component only.** No module/plugin/schema change. Native preservation431, notification91 and stable discovery/checksum9 checks passed locally. [Details (repository access required)](https://github.com/markusamanto/altacourse/blob/language-edits/docs/component-2.0.3-supplier-heading.md).

## Component 2.0.2 — editable email templates

Signup/enquiry notifications now use published templates1/2/9/10, with exact course-type selection then global fallback, template sender/subject/body, snapshot placeholder expansion and secure supplier receipt links. Monthly CSV emails now use global Type7. Existing Type3/5 connections are verified. Manual read-receipt reminders use Type8; a lone matching Type12 converts without losing content, while existing Type8 records are preserved.

**Update the component only. Review/add the required published templates before testing delivery, especially on Advenire.** Missing/invalid notification templates hold email without discarding the signup/enquiry; private previews provide diagnostics and explicit repair. Existing queued/sent payloads are not regenerated or automatically resent, and sandbox/production approval protections remain. Schema2.0.29 adds nullable sender/template snapshots. [Full setup, placeholders and tests (repository access required)](https://github.com/markusamanto/altacourse/blob/language-edits/docs/component-2.0.2-mailtemplates.md).

## Component 2.0.1 — confirmation pages

Signup and enquiry thank-you pages can now use Joomla modules in `altacourses_signup_thanks` and `altacourses_enquiry_thanks`. Eligible non-empty module content replaces the default page content; without it the existing confirmation remains. Native Signup confirmation and Enquiry confirmation menu types provide browser titles, page classes and module assignments. Successful form redirects retain the selected course and matching menu context; confirmation pages still require the successful submission's session.

**Update the component only**, through Live Update (Stable) or the ZIP below. Create published, Public confirmation menu items in a hidden menu (or convert existing URL items), without a fixed course ID. Assign Custom modules to the matching position/menu. Module chrome is neutral; modules can include their own heading and styling. Direct visits without a successful submission deliberately return404. [Setup and test details (repository access required)](https://github.com/markusamanto/altacourse/blob/language-edits/docs/component-2.0.1-confirmations.md).

## Compact Courses 2.0.1

Read more/Läs mer now always opens the selected course's component information page, including id/coid. The location name keeps its location-article link. Joomla routing applies the site's information-page menu/SEF setup; no domain is hardcoded. Counts, prices, filters, settings and the bottom listing button are unchanged.

**Existing2.0.0 sites: update mod_altacourses only**, via Live Update (Stable) or its ZIP below. No component/plugin update is needed. Native upgrade58, compact HTTP/filter/link113 and local-mirror stable discovery/checksum9 checks passed. [Details (repository access required)](https://github.com/markusamanto/altacourse/blob/language-edits/docs/compact-2.0.1.md).

## 2.0.0 changes

- Save/Cancel course edits returns to the originating filters, supplier selection, page and menu context, including when another tab changes its list.
- Supplier listing removes the account column and adds accessible Published indicators. Admin profile editing adds a Yes/No publication selector, default Yes for new profiles. Existing unpublished/NULL states are preserved; supplier self-service cannot change publication.
- The Manage Courses supplier filter shows only state1 profiles. Other supplier lookup callers retain their existing scope.
- Legacy key-account billing removes its dashboard backlink. Unacknowledged contacts excludes both sides of rebooking and retains only original signups/enquiries.
- Single-course-type mode hides the statistics type selector and assumes All for every section.
- Separate location/facilitator photo-folder settings narrow image lists, include subfolders and preserve existing out-of-folder selections. Blank retains current behavior.
- Includes owner wording edits, stable metadata and the existing public500-course listing behavior. Sending safeguards and documented legacy migration protections remain.

[Release notes, validation and setup (repository access required)](https://github.com/markusamanto/altacourse/blob/language-edits/docs/stable-2.0.0.md).

| Package | Current stable download |
| --- | --- |
| Component | [2.0.5](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/com_altacourses-2.0.5.zip) |
| Compact Courses | [2.0.1](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altacourses-2.0.1.zip) |
| Related Courses | [2.0.0](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altarelatedcourses-2.0.0.zip) |
| Course Details | [2.0.0](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altacoursedetails-2.0.0.zip) |
| Editable Letter | [2.0.0](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altacoursesletter-2.0.0.zip) |
| Evaluations | [2.0.0](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altaevaluations-2.0.0.zip) |
| Scheduled Tasks | [2.0.1](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/plg_task_altacoursesmonthly-2.0.1.zip) |

The task plugin uses2.0.1 stable because its prior version was2.0.1-beta1. Its numbering is independent of the component. Native upgrade/repeat/fresh installation, all eight refinements and focused regressions passed locally. Native stable discovery was checked against exact local feed mirrors; all seven public HTTPS feeds, ZIPs and checksum files matched the tested bytes after publication. No hosted site was changed and no real email/API delivery was performed.

Fresh installations can use these packages. First adoption over an old component remains a guarded offline migration following the [Beta6 checklist](https://github.com/markusamanto/altacourse/blob/language-edits/docs/beta6-installation.md); normal updates on rebuilt sites use Live Update. Existing historical packages remain immutable below.

## Beta6.1 — public listing without pagination

The public component listing now shows up to500 matching course occasions on one page, keeping the existing date order, menu scope and search filters. Pagination links and page counter are removed. Stale paging URLs show the first matching courses and cannot bypass the500 cap. Admin/supplier20-row pagination and module limits remain unchanged. No settings/schema/language changes.

Native upgrade58, public/filter/cap117 (including501 matching courses), compact-module110, menu-scope72, help-position49 and local-mirror native discovery/checksum7 checks passed. Clear Joomla's page cache after updating and check the existing Dates and Prices page. Only the component needs updating.

## Beta6 — reviewed legacy adoption and regional compact listings

- Supports the reviewed uglkurser.se legacy inventory alongside the existing ugl.biz variant. Populated historical billing is retained without inventing request links; manager/rebooking originals remain archives. Retired log/reminders tables are ignored and left untouched. Unknown inventories and unreviewed billing links still fail preflight.
- Preserves the homepage article and hands over its compact list, retaining the existing regional teaser. Full-listing and information-page menus become native component routes. Original module IDs, positions and assignments are retained; front-page review links retain the full review article.
- Compact Courses now offers Region, default All regions. Its rows, count and listing button use the same region and course-type selection.
- Related Courses includes the owner's updated Swedish Information wording.
- Local native upgrade/repeat, region-filter HTTP integration, copied-data reconciliation, interrupted-stage recovery, module handover and role/guest checks passed. No hosted site was changed or real email/API call made.

**uglkurser.se installation:** the owner takes a complete backup and installs live directly; no hosted staging site is required. Keep offline, stop the four external cron jobs, upgrade through Joomla's supported path to6.2+ and PHP8.4+, take a second backup, manually install the component first, then the five replacement module ZIPs below. Do not uninstall. Delivery/API modes stay off until previews and controlled-recipient checks pass. Review every supplier/admin4SEF preferred duplicate, information-page destination and Dates and Prices merge, plus custom template/module assignments and the component's enabled update site. The fresh export supplied on2026-12-02 has now passed comparison and a repeat local migration/reconciliation with the released packages, including both reported course corrections. No revised package is needed; take a current complete backup at cutover.

[Complete Beta6 installation,4SEF and recovery checklist (repository access required)](https://github.com/markusamanto/altacourse/blob/language-edits/docs/beta6-installation.md). Restore a matching complete files/database backup for rollback; archives alone are not a site backup. After new bookings begin, reconcile them before restoring an older backup.

| Package | Current download |
|---|---|
| Component | [com_altacourses 2.0.0-beta6.1](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/com_altacourses-2.0.0-beta6.1.zip) |
| Compact courses | [mod_altacourses 2.0.0-beta6](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altacourses-2.0.0-beta6.zip) |
| Related courses | [mod_altarelatedcourses 2.0.0-beta6](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altarelatedcourses-2.0.0-beta6.zip) |
| Course details | [mod_altacoursedetails 2.0.0-beta5.3.2](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altacoursedetails-2.0.0-beta5.3.2.zip) |
| Scheduled tasks (unchanged) | [plg_task_altacoursesmonthly 2.0.1-beta1](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/plg_task_altacoursesmonthly-2.0.1-beta1.zip) |
| Editable letter | [mod_altacoursesletter 2.0.0-beta5.1](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altacoursesletter-2.0.0-beta5.1.zip) |
| Public evaluations | [mod_altaevaluations 2.0.0-beta5.1](https://raw.githubusercontent.com/markusamanto/altacourse-releases/main/packages/mod_altaevaluations-2.0.0-beta5.1.zip) |

## Beta5.3.5 — newsletter site name

Set component Options → Newsletter → **Newsletter site name** to UGL.biz, Advenire.se or the desired site label. Both public forms then show “Yes, I would like to receive the newsletter from [name].” or its Swedish equivalent. Blank retains the existing generic wording; this is independent of Joomla's site name.

The complete displayed caption is saved with consent, including when the option changes after a visitor opens the form. Existing snapshots and newsletter subscription behavior stay unchanged. Native upgrade58, public label/consent111 and mocked pipeline75 checks pass. Component update only.

## Beta5.3.4 — frontend action buttons

- Course Edit / Ändra and Contacts View / Visa links are primary buttons for both roles.
- Administrator Suppliers uses a primary Edit / Ändra button for existing profiles.
- Remove redundant Back to course area links from the requested admin lists.
- Resolve raw JEDIT labels through a component-owned English/Swedish Edit string, preserving destinations and permissions.
- Native component update58 and focused role/navigation85 checks pass. Component update only; modules and schema unchanged.

## Beta5.3.3 — public forms

- New component Options → Public forms → Show price on signup form defaults No, hiding the summary price and its variable-mode inclusion description. Set Yes to display them; booking calculations and terms acceptance remain unchanged.
- Signup and enquiry both honor Multiple course types for showing the course type in their summary.
- Both forms display a localized required-fields note before the first field, with class altacourses-required-fields-note for user.css, and omit Back to course.
- Includes the latest owner-edited component English wording. Native update58 and focused form309 checks pass. Only the component needs updating.

## Beta5.3.2 — currency label

In component Options → Price display, set **Currency label** to **SEK** or **kr**. The default and blank fallback are kr. It applies to public course listing/information/signup and Compact Courses, Course Details and Related Courses. Calculations, underlying SEK currency and email formatting are unchanged.

Update the component first, then the three modules. Native four-package upgrade76 and focused public currency231 checks passed. No schema change is required.

## Beta5.3.1 refinements

- Include the latest owner-edited English wording in the component, Compact Courses, Course Details and Related Courses.
- Related Courses: Information links now use btn btn-default button styling with the same destinations.
- Component information page: place and facilitator photos precede their names, preserving existing CSS classes and article links including coid.
- Native four-package upgrade76, photo/link/permission78 and related-course80 checks passed;269 PHP files pass syntax validation. Language keys and placeholders validated.

## Beta5.3 — public search help

Add a Joomla Custom module at position **altacourses_search_help** (type the position if not predefined by your template). It appears directly below the complete search panel on the component public course listing, before pricing and results, even when search is collapsed. Choose normal module publication/access/language/menu assignments. Its content is rendered without extra title/card chrome; style the content through your own classes and user.css. Empty/unpublished help leaves no position wrapper or gap.

Native component upgrade58 and public HTTP50 checks pass, including placement, menu/access/publication/order, filtering, no results and pagination. Only the component needs updating.

## Beta5.2 refinements

- Manage Courses: company names for suppliers, course leaders column, publication check/X icons with accessible status, no visible course-ID column, course-ID filter for administrators only, and only the Edit course action.
- Signup: hide personal postal address/postcode/city while retaining billing fields and existing data elsewhere; remove the redundant binding-booking sentence and visible terms-label asterisk; “Submit signup” / “Skicka anmälan”. Terms acceptance remains mandatory.
- uglkurser.se migration checklist: review4SEF duplicates and change the information-page destination from the old article to native component course information, preserving the current course ID.
- Native component update58, focused rendering/role/validation50 and company fallback18 local checks passed. No module, task-plugin or schema update is required for this increment.

## Beta5 changes and legacy installation

- Guarded offline adoption of the inspected ugl.biz legacy schema, retaining original IDs/history and source tables, with a recovery journal and backend report. Beta5 originally refused nonempty managers/rebooked/keyaccount histories; Beta6 adds the explicitly reviewed retained-history support described above.
- Converted working/public menus preserve frontend IDs/aliases/access and help-module assignments. Compatible related/detail/letter/evaluation module instances are handed over when replacements are installed. Old full-listing/page-layout/quick-statistics instances are deliberately held for component-based replacements and review.
- Ambiguous shared legacy evaluation credentials fail closed; unambiguous old credentials and public signup/enquiry GET entry routes retain compatibility.
- Remove New course from Manage Courses; translated native-calendar hints ÅÅÅÅ-MM-DD / YYYY-MM-DD; latest committed Swedish wording included.

**Historical Beta5 ugl.biz cutover (for current uglkurser.se installation use the Beta6 guide above):** do not upload this to Joomla5/PHP8.2. Keep the site offline; stop old external cron and disable legacy Finder plugins. Take a complete files/database backup, check the site's other extensions/template, switch to PHP8.4 and use Joomla's supported upgrade path to at least6.2. Keep the old module records/publication settings intact for migration; do not uninstall. Do not open old frontend working pages during the transition.

Take an additional upgraded-platform backup before replacing the component. Manually install the component Beta5 ZIP, inspect Components → Altacourses for the migration report, then install the four Beta5 module ZIPs. Review unmapped menus, public listing/information menu conversions, old full-listing and information-page module replacements, supplier access, original records, letter/image/links and the actual custom template before reopening. The inspected copy has menu220 (`mailtemplates_types`) and424 (`admin_courses`) needing manual review. The old full listing is not a drop-in compact-listing instance.

Delivery/API modes remain off. Configure/preview site-specific settings and the two existing active future signups before enabling replacement Joomla tasks. Never run old cron and new routines together. The original tables/journal are retained privately in the database; do not delete them as an installation workaround.

If installation stops, keep the site offline, correct a diagnosed permissions issue and retry the same package; the journal supports resuming the prepared database state. For full rollback, restore matching complete files/database and PHP version. Table archives alone do not roll back Joomla files/settings, and restoring an old backup after accepting new records requires reconciliation.

The owner plans a direct production installation after backup, without a hosted staging site. Local native migration/interruption/retry, data/metadata reconciliation and runtime checks used a private copy of the supplied export, with no real email/API delivery. The actual core upgrade and deployed vendor/template files were not rehearsed. The fresh Joomla5.4.11 export supplied on2026-11-26 has now passed the final local comparison and repeat migration rehearsal; no package changes were required. Take a current complete backup at cutover. [Detailed installation and rollback guide (repository access required)](https://github.com/markusamanto/altacourse/blob/beta5-migration/docs/beta5-installation.md).

## Beta4 changes

- Joomla calendar pickers with week numbers on course forms and listing filters. Date-only ISO storage and strict validation remain.
- Supplier dropdowns show company name, falling back to account name when missing. Ownership and permissions stay unchanged.
- Remove dashboard-return links on Manage Courses, Participation reconciliation and Contacts; remove the redundant public listing subheading.
- Include the owner's committed Swedish wording edits and matching menu-type labels.
- No schema change or new module/plugin update. The legacy-install guard stays in place; migration readiness for ugl.biz is planned separately for Beta5.

## Beta3.1 correction

If Beta3 is installed, update **only Related Courses**. Version2.0.0-beta3.1 splits its text in both leader/place modes: VAT plus the relevant linked-name instruction first, then T inclusion or separate V Internat/Externat paragraphs. That module correction did not change component data/settings. CSS hooks: `.altarelatedcourses-price-notice`, `-total`, `-internat`, `-externat`.

## Beta3 changes and setup

- Public table caption is visually hidden. VAT/instructions come first, followed by separate inclusion paragraphs with stable CSS classes. Compact pricing paragraphs follow the listing button, VAT first.
- Variable-price numbered markers now explain themselves on hover/focus/tap. Tooltips support Escape/outside dismissal, one open at a time, viewport positioning, dynamic listings and multiple instances; visible explanations remain without JavaScript. Price arithmetic/residential numbering stay unchanged.
- Native menu types now cover administrator/supplier working pages with translated labels and record selectors where needed. Change existing **System Links → URL** items to the matching **Altacourses** type while preserving their alias/ID and access level. Login/Custom help modules can then use **Only on the pages selected**. No menu conversion or module reassignment happens automatically; existing page permissions still apply.
- Supplier welcome component output is only **Välkommen / Welcome** in H1. Use your Custom module for the remaining text. Administrator welcome/statistics remain unchanged.

Native reference forms offer Add new; contextual pages require the appropriate record. Supplier profile defaults to the logged-in supplier; administrators select a supplier. Key-account billing uses R# current requests or L# legacy records with the matching data-source selector. Public token/receipt/submission screens and obsolete redirect aliases are not admin menu destinations.

Component pricing CSS hooks: `.altacourses-price-notice`, `-total`, `-internat`, `-externat`. Compact equivalents: `.altacourses-compact-price-notice`, `-total`, `-internat`, `-externat`. Tooltip hooks: `.altacourses-price-marker`, `.altacourses-price-trigger`, `.altacourses-price-tooltip`, with `--altacourses-tooltip-background`, `--altacourses-tooltip-color`, `--altacourses-tooltip-border` variables for user.css.

Local Chromium checks cover hover/keyboard/Escape, movement into the tooltip, touch emulation/outside taps, viewport bounds, multiple instances, dynamic IDs/removal, duplicate-handler prevention, no form submission/navigation and JavaScript-disabled explanations. Real iPhone Safari and branded desktop Chrome/Edge remain manual checks, particularly orientation/zoom and interaction with the site's own CSS. Chromium touch emulation is not Safari verification.

## Public course-listing menu

**Menus → your menu → New → Altacourses → Public course listing / Publik kurslista** provides All or selected course types. All includes future types. Visitors can narrow but cannot broaden that menu's selection; searches/pagination retain its Itemid. Standard browser page title, heading/visibility and metadata are honoured. Direct/module listing links retain their existing behaviour.

## Fresh-install essentials

Compatible with the verified Joomla6.2 / PHP8.4 / MySQL8.4 baseline. Install the component first, then only the addons the site needs. Set module positions/menu assignments and publish them deliberately. Keep synthetic sample loading disabled on real sites. No legacy database import is part of this installer; legacy migration retains its separate guarded procedure.

Frontend welcome: `index.php?option=com_altacourses&view=dashboard`. Public courses: `index.php?option=com_altacourses&view=courses`. Super Users can administer the frontend; ordinary suppliers need the component's **Frontend supplier access** permission and a linked supplier profile with booking terms.

Before creating courses, initialise/publish availability status codes in Platsindikeringar: **1=3+**, **2=Fullbokat**, **3=Få**, **4=Inställd**. These are status codes, not record IDs. Create course types, regions, places, leaders, suppliers and terms, then course occasions/sessions/prices. Set multiple-types display appropriately. Total price mode T remains default; choose V for mixed Internat/Externat courses and mark the non-residential occasions explicitly (all existing/new courses initially default Internat).

Review site branding, articles/category/image references and mail templates. Configure reCAPTCHA v2 keys for the site's domain and explicitly enable protection (recaptcha.net). Configure evaluation public URL/thank-you Custom module if used. Numeric Joomla IDs from another site do not identify the same content here.

Fresh email and marketing modes default Disabled. Configure authenticated encrypted SMTP and explicitly choose Sandbox/Production per feature only when ready; old Disabled/Sandbox messages do not automatically become production-eligible. Keep the UGL-only Mailchimp series off for UL sites; configure an appropriate Zenler funnel or leave newsletter delivery off. Create/enable scheduled routines only when configured; CPanel cron invokes Joomla Scheduler. Installation does not create live schedules. Updating retains existing settings.

After real bookings begin, preserve/reconcile new records before restoring an older backup. Publication does not install anything on hosting or change live mail/API settings.

Each package has its own native update feed and SHA-256 file. Earlier immutable ZIPs remain in packages/. Installation ZIPs include readable new PHP source; private history, legacy reference and database exports are excluded.
