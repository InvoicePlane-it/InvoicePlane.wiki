## Predisposizione campi personalizzati
Prima di procedere, è necessario aggiungere alcuni [campi personalizzati](https://wiki.invoiceplane.com/en/1.5/settings/custom-fields), corrispondenti ad alcuni campi richiesti nel formato XML FatturaPA.

Ad oggi non è possibile impostare una stringa "chiave" per identificare un campo aggiuntivo ([richiesta feature](https://community.invoiceplane.com/t/topic/7501)). Per ovviare a ciò, ogni ID di campo aggiuntivo deve essere mappato sulla rispettiva costante nel file `ipconfig.php`. (Nota: l'Id del campo aggiuntivo si trova nella barra degli indirizzi aprendolo in modifica - è il numero alla fine dell'URL)

Elenco campi da aggiungere:
<table>
<thead>
<tr>
<td>
<strong>Tabella</strong>
</td>
<td>
<strong>Etichetta</strong> (consigliato)
</td>
<td>
<strong>Tipo</strong>
</td>
<td>
<strong>Posizione</strong> (consigliato)
</td>
<td>
<strong>Costante in ipconfig.php
</td>
</tr>
</thead>
<tbody>

<tr>
<td>
Utente
</td>
<td>
<a href="https://github.com/s2software/fatturapa/wiki/Costanti#regime-fiscale">
Codice regime fiscale FatturaPA
</a>
</td>
<td>
Testo
</td>
<td>
Informazioni fiscali
</td>
<td>
IT_UTENTE_REGIMEFISC_ID
</td>
</tr>

<tr>
<td>
Utente
</td>
<td>
<a href="https://github.com/s2software/fatturapa/wiki/Costanti#natura-motivo-iva-non-indicata">
Natura motivo IVA non indicata
</a>
</td>
<td>
Testo
</td>
<td>
Informazioni fiscali
</td>
<td>
IT_UTENTE_NATURA_IVA0_ID
</td>
</tr>

<tr>
<td>
Utente
</td>
<td>
Progressivio prossimo XML
</td>
<td>
Testo
</td>
<td>
Informazioni fiscali
</td>
<td>
IT_UTENTE_PROGR_XML_ID
</td>
</tr>

<tr>
<td>
Cliente
</td>
<td>
<a href="https://github.com/s2software/fatturapa/wiki/Costanti#formato-trasmissione">
Codice formato FatturaPA
</a>
</td>
<td>
Testo
</td>
<td>
Informazioni fiscali
</td>
<td>
IT_CLIENTE_FORMATO_XML_ID
</td>
</tr>

<tr>
<td>
Cliente
</td>
<td>
Codice destinatario SdI
</td>
<td>
Testo
</td>
<td>
Informazioni fiscali
</td>
<td>
IT_CLIENTE_SDI_CODICE_ID
</td>
</tr>

<tr>
<td>
Cliente
</td>
<td>
PEC destinatario SdI
</td>
<td>
Testo
</td>
<td>
Informazioni fiscali
</td>
<td>
IT_CLIENTE_SDI_PEC_ID
</td>
</tr>

</tbody>
</table>

## Impostazioni aggiuntive ipconfig.php
Nella versione originale di InvoicePlane non esiste la possibilità di definire campi personalizzati per i metodi di pagamento. Ecco come abbiamo risolto:
Definire Codice da scrivere nell'XML associato al metodo di pagamento (quello selezionato in fattura) in questo modo:

`IT_METODO_PAGAMENTO_ID_<ID>_CODICE=MP05`


(Sostituire `<ID>` con l'ID del metodo di pagamento (Nota: l'Id del metodo di pagamento si trova nella barra degli indirizzi aprendolo in modifica - è il numero alla fine dell'URL)

[Vedi codici modalità di pagamento](https://github.com/s2software/fatturapa/wiki/Costanti#modalit%C3%A0-pagamento)

## Esempio costanti ipconfig.php
Vedi il file `ipconfig.php.example` disponibile nell'edizione italiana di InvoicePlane (dalla v. 1.5.9_it).

## Generazione XML
La generazione avviene dal menu fattura (in elenco o aprendo una fattura), selezionando la voce **_Genera XML_**

## Fattura elettronica dalla versione internazionale
Se non stai utilizzando l'edizione italiana, per esportare gli XML dalla versione internazionale, è necessario copiare dall'edizione italiana e sovrascrivere i seguenti file/cartelle:
- `application/language/italian/custom_lang.php`
- `application/libraries/fatturapa`
- `application/modules/invoices/controller/Invoices.php`
- `application/modules/invoices/views/partial_invoice_table.php`
- `application/modules/invoices/views/view.php`
- `ipconfig.php.examle`