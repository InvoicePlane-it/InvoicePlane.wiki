## v1.2.0
_released 02/22/2015_

**New Features**
* Items are replaced by products with full category (family) and purchase price support
* Support for credit invoices added
* Invoices can now only be deleted under certain circumstances 
* Ability to set a period for quote / invoice overviews on dashboard
* Ability to choose a default country for clients
* Sidebar is now disabled by default, you can enable it in the settings
* Ability to choose an own title for the browser window
* InvoicePlane sends a mail to the administrator if a quote was rejected / approved
* Client payments are now shown in the client details
* Amounts can now be displayed in a monospace font
* The update check was improved and InvoicePlane news will be displayed on the settings page
* Ability to set a custom footer for invoice pdf files with support for HTML and CSS

**Enhancements**
* Invoices are sorted by their ID
* InvoicePlane now uses the Noto font
* Assets were updated
* URL keys are now 15 characters long (before: 32)
 
**Bugs**
* Sidebar width and height fixed
* Fixed responsive tables on mobile devices
* Fix for wrong working cancel button
* Various language fixes
* Various other small UI and design fixes

## v1.1.2
_released 01/27/2015_

**Enhancements**
* jQuery, Bootstrap, Modernizer were updated
* Invoices are now sorted by their ID
* Settings page tabs are now displayed on top of the page
* UI improvements for invoice and quote tables
* Updatechecks will now use https
* Empty custom fields are now removed from the client details
* Sidebar with fixed height and UI
* Favicon added
* amounts are now displayed correctly
* Other various smaller UI improvements
 
**Bugs**
* Fixed cancel send email button
* Fixed timezone errors

## v1.1.1
_released 12/21/2014_

**Enhancements**
* Some smaller UI changes
* Set default value for type of template
 
**Bugs**
* Fixed wrong VAT and tax ID in quote templates
* Fixed problems with PHP short tags

## v1.1.0
_released 11/09/2014_

**New Features**
* Check for new updates added to the system settings
* You can set a default subject for email templates now
* VAT ID / tax code functionality added
* Password reset from login screen
* IP will remember your login for a longer time now
* Custom.css added for your own styles

**Enhancements**
* Invoice / quote amounts can now be higher (eg. 1.000.000.000)
* .gitignore for better development added
* Dashboard invoice / quote overview layout changed
* PDF engine updated to latest version
* Some smaller UI changes
 
**Bugs**
* Alert messages on login screen fixed
* Layout issues on pdf templates fixed
* Invoice save bug fixed
* Add quote tax button fixed

## v1.0.2
_released 08/28/2014_

* Hotfix release for issues with tax rates and sum in quotes and invoices.

## v1.0.1
_released 08/23/2014_

**General**
* Ping question after the setup removed

**Enhancements**
* #7 - Adjust the alert box margins
* #8 - Padding of panels with tables should be removed
* #16 - Guest link shows blank page
* #36 - Show date picker on Invoice/Quotes page
* #43 - Incorrect table row alignment
* #44 - Datepicker icon is misaligned
* #45 - Fix Datepicker dropdown padding
* and some smaller UI improvements

**Bugs**
* #37 - Table on the Clients page is not responsive + 'Options' menu is cut off
* #39 - Make 'Login Logo' responsive when img is wider than panel
* #17 - Function json_errors() from Quotes
* #27 - Form error handling not working properly
* #14 - SQL errors while adding custom fields

## v1.0.0
_Initial version, released 07/12/2014_