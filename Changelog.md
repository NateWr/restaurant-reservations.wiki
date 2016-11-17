### 1.6.3 (2016-10-31)
* Fix: Exporting bookings by location (addon). Location query args are now support for rtbQuery objects.
* Add: Option to select start of the week for the datepicker

### 1.6.2 (2016-08-20)
* Fix: Broken time picker introduced in 1.6.1

### 1.6.1 (2016-08-19)
* Fix: Support location post ids in booking form shortcode
* Fix: JavaScript error if the time field is hidden
* Fix: Fix booking detail popup issue when used with custom fields addon
* Add: Notification template tag for location: {location}
* Add: Russian language translation. h/t Alexandra Kuksa
* Update: Spanish language translation. h/t Matias Rodriguez

### 1.6 (2016-06-20)
* Fix: Currently visible notice in bookings list on mobile devices
* Fix: Conflict with WooCommerce that prevented booking managers from viewing bookings
* Add: Support multi-location bookings
* Add: Add reservation schema.org markup when Business Profile used
* Add: Allow custom first day of the week for date picker

### 1.5.3 (2016-03-25)
* Fix: no bookings found when searching by start and end dates that are the same
* Add: clarify that early/late bookings restrictions don't apply to admins
* Add: Brazilian and Norwegian translations
* Update: Dutch translation
* Update: link to new online documentation
* Other: Tested for compatibility with WP 4.5

### 1.5.2 (2016-02-29)
* Fix: booking managers can not confirm/reject bookings

### 1.5.1 (2016-02-19)
* Fix: increase security of the quicklink feature for confirming/rejecting bookings
* Fix: Improve wp-cli compatibility

### 1.5 (2015-12-17)
* Fix: pickadate iOS bug
* Fix: Bookings table's Today view didn't respect WordPress timezone setting
* Add: Allow bookings table columns to be toggled on/off
* Update: Convert message column/row drop-down to a details modal for all hidden columns
* Update: Put focus into message field when expanded in booking form

### 1.4.10 (2015-10-29)
* Fix: Allow settings page required capability to be filtered later
* Fix: Compatibility issue with old versions of jQuery
* Add: Spanish translation from Rafa dMC

### 1.4.9 (2015-10-06)
* Fix: iOS 8 bug with date and time pickers
* Add: newsletter signup prompt to addons page

### 1.4.8 (2015-08-20)
* Add: WPML config file for improved multi-lingual compatibility
* Add: Danish translation by Yusef Mubeen
* Fix: Allow bookings managers to bypass early/late bookings restrictions
* Fix: No times available when latest time falls between last interval and midnight
* Updated: Improve bookings message view on small screens (adapt to 4.3 style)
* Updated: Simple Admin Pages lib to v2.0.a.10
* Updated: Dutch translation h/t Roy van den Houten and Clements Tolboom

### 1.4.7 (2015-07-02)
* Add: Spanish translation from Joaqin Sanz Boixader
* Fix: Sorting of bookings by date and name in list table broken
* Fix: Custom late bookings values more than one day aren't reflected in date picker
* Fix: Norwegian doesn't include time picker translation for some strings
* Updated: German translation from Roland Stumpp
* Updated: pickadate.js language translations

### 1.4.6 (2015-06-20)
* Add: Remove old schedule exceptions and sort exceptions by date
* Add: CSS class indicating type of booking form field
* Fix: Extended Latin can cause Reply-To email headers to fail in some clients
* Fix: PHP Warning when performing bulk or quick action in bookings panel
* Fix: Message row lingers after booking trashed in admin panel
* Updated .pot file

### 1.4.5 (2015-04-23)
* Fix: Loading spinner not visible due to 4.2 changes
* Add: new addon Export Bookings released

### 1.4.4 (2015-04-20)
* Fix: low-risk XSS security vulnerability with escaped URLs on admin bookings page

### 1.4.3 (2015-04-20)
* Add: Datepickers for start/end date filters in admin bookings list
* Fix: Disabled weekdays get offset when editing bookings
* Fix: Start/end date filters in admin bookings list
* Fix: Booking form shouldn't appear on password-protected posts
* Fix: Dutch translation
* Updated: Dutch and German translations
* Updated: pickadate.js lib now at v3.5.6

### 1.4.2 (2015-03-31)
* Fix: Speed issue if licensed addon active

### 1.4.1 (2015-03-31)
* Add: rtbQuery class for fetching bookings
* Add: Centralized system for handling extension licenses
* Add: Several filters for the bookings admin list table
* Add: French translation h/t I-Visio
* Add: Italian translation h/t Pierfilippo Trevisan
* Updated: German translation h/t Roland Stumpp
* Fix: Button label in send email modal

### 1.4 (2015-02-24)
* Add: Send a custom email from the bookings list
* Add: Hebrew translation. h/t Ahrale
* Add: Default template functions for checkbox, radio and confirmation fields
* Fix: Replace dialect with more common German in translation file. h/t Roland Stumpp

### 1.3 (2015-02-03)
* Add and edit bookings from the admin area
* Fix: date and time pickers broken on iOS 8 devices
* Add complete German translation from scolast34
* Add partial Dutch and Chilean translations
* Change Party text field to a dropdown selection
* Bookings admin panel shows upcoming bookings by default
* Use new HTML5 input types for email and phone
* Change textdomain to comply with upcoming translation standards
* Improve WPML compatibility
* New support for assigning custom classes to fields, fieldsets and legends. h/t Primoz Cigler
* New filters for email notifications
* Fix: some bookings menu pages don't load when screen names are translated
* Fix: addons list won't load if allow_url_fopen is disabled


### 1.2.3 (2014-11-04)
* Add a {user_email} notification template tag
* Add filter to notification template tag descriptions for extensions
* Add Reply-To mail headers and use a more reliable From header
* Add filter to the datepicker rules for disabled dates
* Fix: missing "Clear" button translation in time picker for many languages
* Fix: open time picker in body container to mitigate rare positioning bugs
* Fix: don't auto-select today's date if it's not a valid date or errors are attached to the date field

### 1.2.2 (2014-08-24)
* Fix: custom date formats can break date validation for new bookings
* Add new booking form generation hooks for easier customization
* Add support for upcoming MailChimp addon
* Add new addons page
* Update Simple Admin Pages library to v2.0.a.7

### 1.2.1 (2014-08-01)
* Fix: bulk actions below the bookings table don't work
* Fix: PHP Notice generated during validation

### 1.2 (2014-07-17)
* Add notification template tags for phone number and message
* Add automatic selection of date when page is loaded (option to disable this feature)
* Add option to set time interval of time picker
* Fix auto-detection of pickadate language from WordPress site language
* Fix duplicate entry in .pot file that caused PoEdit error

### 1.1.4 (2014-07-03)
* Add a .pot file for easier translations
* Fix notifications that showed MySQL date format instead of user-selected format
* Fix Arabic translation of pickadate component
* Add support for the correct start of the week depending on language

### 1.1.3 (2014-05-22)
* Fix an error where the wrong date would be selected when a form was reloaded with validation errors

### 1.1.2 (2014-05-14)
* Update Simple Admin Pages library to fix an uncommon error when saving Textarea components

### 1.1.1 (2014-05-14)
* Update Simple Admin Pages library to fix broken Scheduler in Firefox

### 1.1 (2014-05-12)
* Attempt to load the correct language for the datepicker from the WordPress settings
* Add support for choosing a language for the datepicker if different from WordPress settings
* Allow late bookings to be blocked 4 hours and 1 day in advance
* Fix: don't show settings under WordPress's core General settings page

### 1.0.2 (2014-05-08)
* Remove development tool from codebase

### 1.0.1 (2014-05-08)
* Replace dashicons caret with CSS-only caret in booking form

### 1.0 (2014-05-07)
* Initial release
