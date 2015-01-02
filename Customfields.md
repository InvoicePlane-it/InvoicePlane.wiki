Custom fields can be created to store information which InvoicePlane doesn't provide fields for. Custom fields can be created for:

* Clients
* Invoices
* Quotes
* Payments
* Users

### Creating a Custom Field

Custom fields are configured by clicking the Settings icon and selecting the Custom Fields entry. When adding custom fields, it is recommended to only use alpha and numeric characters for the label name. Once a custom field has been added to an object, the custom field will display at the bottom of the form for that object (so a custom field created for the client object will appear on the client form).

For example, to add a custom field to the Client record to track Tax ID Number:

[Screenshot coming soon]  
The custom field form

[Screenshot coming soon]  
The custom field record once created

The custom Tax ID Number field will now display at the bottom of the client form and will also display at the bottom when viewing the client record.

[Screenshot coming soon]  
The client form with the new custom field

### Adding Custom Fields to Invoice Templates

The templates are located here: `/application/views/invoice_templates/{pdf, public}`

Simply creating the custom field won't place it on our invoice. We still need to modify the invoice template to do so.

To output this value to an invoice, take note of the Column value (in this case it's `client_custom_tax_id_number`). Edit an invoice template and add the following line where you'd like it to display:

Tax ID Number: 
```php
<?php echo $invoice->client_custom_tax_id_number; ?>
```

Now any time an invoice is generated using the template you modified, the custom field will display along with the value you entered for that client.

This same procedure is used for adding custom fields to any of the other available objects and for adding those fields to our invoices.