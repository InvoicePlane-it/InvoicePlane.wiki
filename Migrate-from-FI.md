If you used FusionInvoice v.1x to manage your invoices you can migrate to InvoicePlane as the development continues.  
Follow these steps to migrate your installation.

### Make a full backup

Actually you don't have to make a full backup of your FusionInvoice setup but we advise to do so. We can not guarantee that the [Migrationtool](https://github.com/InvoicePlane/Migrationtool) is working without problems.
1. Make a complete copy of the folder that holds your installation.

### Use the Migrationtool
[Download the Migrationtool](https://github.com/InvoicePlane/Migrationtool/archive/master.zip) and unzip it to any directory on your webserver or your local machine.   

<!-- ---it---originale- If you want to run the tool in a subdirectory please set the directory in the `config.php` file. --> 
<!-- ---it---inizio -->
If you want you can run the tool in a subdirectory.
<!-- ---it---fine -->
Please do **not** use multiple directories like `yourdomain.com/tools/migration/migrationtool` as the tool only supports one directory at the moment.

Make sure you can access the tool from your browser and follow the instructions of the tool.  
The tool will convert the database so it can be used by InvoicePlane.

---

#### Support

If you have any problems or you need help please visit the [official forums](https://forums.invoiceplane.com/).