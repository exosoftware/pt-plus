====================
Portugal - Invoicing
====================

This module adds the fields and views that are needed for the base portuguese localization.
The ultimate goal is to allow an organization to change Odoo provider with minimum
impact. Added features/fields include (with no particular order):

* Support for debit notes and simplified invoices (invoice-like document types)
* Support for delivery notes and similar documents
* Pre-defined legally accepted reasons for issuing credit notes, as required for fields 40/41 of the VAT statement (Portaria nº 255/2013).
* Fields required for document signing certification: Hash, HashControl, SystemEntryDate, SourceID, etc...
* Tax related fields:
    Genre (VAT, Stamp duty, etc...)
    VAT type (normal, intermediate, reduced, exempt)
    Country region (Continental Portugal, Azores, Madeira, EC, Outside EC)
    VAT exemption reason (legally accepted reason for issuing VAT exempt invoice lines)
* Account Taxonomies (Portaria nº 302/2016)
* Support for series registration webservices

Change the standard graphical layout and print behaviour of documents that are
controlled by the Portuguese Tax Authorities, namely:


- Add simplified invoices and debit notes
- Credit note accounting is mapped to user-defined refund accounts
- Credit and Debit notes include VAT Adjustment Norms and related info

**Table of contents**

.. contents::
   :local:

Installation
============

Install the module with required dependencies:

* pip install xmlschema zeep
* add the module to an addons folder, restart Odoo, update the addons list and activate
  it.

Usage
=====

Available soon.

Known issues / Roadmap
======================

Available soon.

Changelog
=========

5.5.4 (2026-12-22)
~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Exporting the statements and tax returns to PDF, and printing documents with
  the draft or training watermark, no longer fail on servers with Python 3.13
  or later. PT+ now uses the same PDF library as Odoo, and PyPDF2 no longer has
  to be installed separately.

5.5.3 (2026-12-22)
~~~~~~~~~~~~~~~~~~

**Improvement**

- When invoices are used as delivery documents, confirming an invoice with no
  unloading address now uses its delivery address as the unloading address,
  so the invoice PDF and the SAF-T show the actual delivery place instead of
  the customer's address. An unloading address filled in by the user is kept.

5.5.2 (2026-12-10)
~~~~~~~~~~~~~~~~~~

**Improvement**

- In the "Extracomunitário" fiscal position, the purchase tax "IVA 23% AQ.
  (OS)" is now also replaced by "IVA 23% AQ. EXTRAC. (OS) ALDP", for the
  acquisition of services from outside the European Union with VAT self-assessed
  by the buyer. The tax "IVA 23% AQ. EXTRAC. (OS) ALDP" is now active and
  belongs only to the "Extracomunitário" fiscal position.

5.5.1 (2026-12-09)
~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The QR code of a document with several taxes of the same VAT rate (for
  example goods and services, both at 23%) now has one taxable base and one
  VAT amount for that rate, with the accumulated totals, as the technical
  specification of the tax authority requires. Before, the QR code repeated
  the base and the VAT amount for each tax.

5.4.1 (2026-11-26)
~~~~~~~~~~~~~~~~~~

**Improvement**

- The subscription check now also reports the installed apps of the Odoo
  Community Association (OCA), so that support sees every app Exo maintains
  in the database

5.5.0 (2026-11-26)
~~~~~~~~~~~~~~~~~~

**Improvement**

- The ESNL chart of accounts follows the code of accounts for non-profit
  entities: funds instead of share capital, technical surpluses, clients and
  users, founders and donors, public domain and historical heritage assets,
  biological assets, and the accounts that only exist for companies (such as
  share premiums or anticipated dividends) are no longer created. Withholding
  taxes go to account 242 and the Point of Sale uses customer account 2111.
  It applies to companies that load the ESNL chart from now on.

5.4.0 (2026-11-25)
~~~~~~~~~~~~~~~~~~

**Features**

- The PT+ subscription check now also reports the Light users of the companies
  with Portuguese invoicing, apart from the total number of users. Exo can then
  license Light users separately from the other users of the PT+ plan.

5.3.1 (2026-11-23)
~~~~~~~~~~~~~~~~~~

**Bugfixes**

- In a database with several companies, a quotation, invoice or other document
  of a company without Portuguese invoicing, created while a Portuguese company
  is the active one, is no longer handled as a Portuguese fiscal document. Before,
  it could get the document series of the Portuguese company, and printing or
  confirming it gave an error.

5.3.0 (2026-11-19)
~~~~~~~~~~~~~~~~~~

**Features**

- A cancelled invoice can now be replaced when it was cancelled because of a
  formal error that changes neither the taxable amount nor the VAT, such as a
  wrong tax number, address, identification of the customer or supplier, or
  description (Ofício-Circulado n.º 25120/2026). Customer invoices and vendor
  bills that are cancelled show the new "Issue Replacement Invoice" button,
  which creates a copy of the invoice linked to the one it replaces. Correct
  the wrong details and confirm it. The replacement of an invoice issued from a
  sales or purchase order stays linked to the order, which remains invoiced.
- The replacement of a customer invoice keeps the date the goods or services
  were made available to the customer, which is printed on the invoice. When
  the option to show this date is off in the Settings, it is switched on.
- A replacement invoice can only be confirmed with the same products, amounts
  and taxes as the invoice it replaces: only the descriptions of the lines can
  change. To change them, use a credit or debit note.
- The replacement invoice is recorded on its own date. When the invoice it
  replaces is from an earlier month, the "Issue Replacement Invoice" button
  first asks accountants whether its income or expense should be recognised on
  the date of the replaced invoice, and on which accrual account and journal.
  If so, the accrual entries are created when the replacement invoice is
  confirmed. Otherwise, the "Recognise on Replaced Invoice Date" button on the
  confirmed invoice still creates them later. The VAT of the replacement
  invoice is always declared in the period of the invoice it replaces.

5.2.10 (2026-11-19)
~~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The Original, Copy, Duplicate and Triplicate marks of multi-way documents
  generated in the background, such as invoices sent by e-mail in batch, are now
  translated. Before, they printed in English.

5.2.9 (2026-11-18)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Printing the multi-way invoice or payment receipt for documents that were never
  issued, such as a vendor bill or a draft, now shows a clear message. Before, it
  failed with a technical error.

5.2.8 (2026-11-17)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The QR code and the ATCUD of a receipt now always print right after the table
  of paid invoices. Before, with the QR code at the end of the last page and the
  withholding on payment module installed before Portuguese invoicing or with it,
  receipts without a withholding printed with no QR code and no ATCUD.

**Improvement**

- New companies print the QR code at the end of the last page by default.
  Existing companies keep the position set in the settings, where it is now
  required while Portuguese invoicing is active.

5.2.7 (2026-11-02)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- In a database with several companies, Portuguese invoicing now follows the
  company the document belongs to, not the active company. Before, a credit
  note or invoice of a company without Portuguese invoicing, created while a
  Portuguese company was the active one, was marked as a Portuguese fiscal
  document, and that mark blocked its confirmation with the error "A document
  type is required". The opposite case is also fixed: a document of the
  Portuguese company created while another company is the active one is now
  always marked as a Portuguese fiscal document.

5.2.6 (2026-11-02)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The printed invoice shows again the line that deducts a down payment already
  invoiced to the customer. Before, the line was missing from the printout,
  although the invoice totals included it.

5.2.5 (2026-10-30)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- An invoice with a combo product on one of its lines can no longer be
  confirmed. Before, confirming it gave a technical error. The law requires the
  invoice to name the goods and services sold, so a combo must be invoiced
  through its products: from a sales order or the point of sale, which already
  list each product of the combo, or with one line per product.

5.2.4 (2026-10-22)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The printout of a cancelled receipt shows again the "Canceled" mark next
  to the document name, as cancelled invoices already do.

5.2.3 (2026-10-21)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- New sales tax "IVA 0% EXTRAC. (OBS) (M40)" in the Portuguese chart of
  accounts, for extra-community sales of other goods and services under
  reverse charge (exemption reason M40). It reports to field 8 of the
  Periodic VAT Return and line 44 of Annex L of the IES.

5.2.2 (2026-10-09)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Documents collected from another software (series with Source Method
  "Integration") are now reported to the SAF-T, the QR code and the printed
  copy with the document type of the series in front of the number entered
  in "Integrated Document Number", as the Tax Authority requires (for
  instance "A/0000339" is reported as "FT A/0000339"). Numbers that were
  already entered with the type keep working unchanged. The number is now
  checked when the document is validated: it must be the series and the
  sequential number of the original document separated by a single "/",
  without spaces, e.g. "A/00001".

5.2.1 (2026-10-06)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The VAT and stamp duty exemption mentions printed on invoices, credit notes,
  quotations and POS receipts, and exported to the SAF-T, are now always the
  current text of the Tax Authority table. Databases that kept an outdated
  wording for a code (for instance "M16 - Isento Artigo 14.º do RITI (ou
  similar)") went on printing it after the table was updated.
- Stamp duty exemption reasons whose own wording contains a hyphen, such as
  "2 - Instituições de segurança social - CIS Artº 6º b)", were cut at that
  hyphen when reported on POS and sales documents; the full wording is now
  used.

5.2.0 (2026-09-04)
~~~~~~~~~~~~~~~~~~~

**Features**

- The Tax Authority certificates can now be replaced from the Portuguese
  Invoicing settings. A company with its own certificate registered with the
  Tax Authority uploads the file its software provider supplies, and from then
  on that one is used instead of the one that comes installed, until it is
  removed. On upload, a notice reports until when the certificates are valid,
  and stands out when they have expired or are about to. For companies that
  keep the certificates that come installed, nothing changes.

5.1.20 (2026-09-28)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Receipts registered as integration documents (issued by another software)
  now report their original number, the one printed on the receipt, instead
  of the internal number Odoo gives them. Invoices already behaved this way.
- Integration documents may carry lines without a product, as the software
  that issued them allowed (down payments, amounts posted straight to an
  account); such lines no longer block their registration. Documents issued
  in Odoo still require a product on every line.

5.1.19 (2026-09-22)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- Invoices, receipts, quotations and delivery slips issued by a company that
  is still using the "Testes" certification backend now carry
  the text "Documento emitido para fins de Formação" printed in large letters
  along the diagonal of every page, so that they cannot be mistaken for valid
  documents. The stamp cannot be removed or customised

5.1.18 (2026-09-09)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The QR code, the ATCUD and the certification text are now printed only by
  the reports that reproduce the fiscal document itself. Other printouts of
  the same record, such as the journal entry of an invoice, no longer carry
  them

5.1.16 (2026-08-31)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- The subscription check now reports the Odoo version and edition the database
  is running, so that support no longer has to keep them up to date by hand

5.1.15 (2026-08-27)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Invoices posted automatically, such as the ones issued after an online
  payment, are now signed and numbered under the company that issues them.
  When that company was not the one the automatic process was running under,
  posting stopped with the error "the document is not a fiscal document".
5.1.14 (2026-08-27)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- The subscription check now reports every app authored by Exo Software that is
  installed in the database, and not only the PT+ family, so that support sees
  the whole picture of what is running

5.1.13 (2026-08-24)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Communications with the Tax Authority now give up after 30 seconds. Until
  now, whenever the Tax Authority accepted the connection and then stopped
  answering, the request stayed waiting indefinitely and kept the server
  occupied: a few documents being validated at the same time were enough to
  leave the whole installation without capacity to answer anything, until it
  was restarted by hand. The communication now fails with the usual connection
  timeout message and can be tried again.

5.1.12 (2026-08-20)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- The country ISO codes (three-letter and numeric) are now available on every
  PT+ installation, instead of only on the ones with accounting. The Modelo 30
  needs the numeric code to identify the beneficiary's country.

5.1.11 (2026-08-20)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Documents other than invoices (for example payment receipts) can now
  report withheld amounts in their QR code (field P). Until now these
  documents always showed a zero withholding in the QR code.

5.1.10 (2026-08-18)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Invoices containing a subsection line can now be confirmed. Subsection
  lines are treated like section and note lines: they are no longer
  required to have a product or taxes.

5.1.9 (2026-08-17)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- When the Tax Authority refuses a communication, the failure window now shows
  the whole reason it gave, and not only its first line. Refused credentials, in
  particular, used to show just "An error occurred authenticating the taxpayer",
  while the Tax Authority was also saying whether the password was wrong or the
  access had been blocked, and how many attempts were left

5.1.8 (2026-08-14)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- When a document cannot be communicated to the Tax Authority, the failure
  window now shows the reason the Tax Authority gave, such as its
  authentication service being unavailable. Until now it showed only the text
  "Unknown error when sanitizing", with no clue about what had failed, which
  made these situations impossible to tell apart
- Failures caused by the network or by the Tax Authority being unreachable now
  also explain themselves in the failure window, where before the detail was
  left blank

5.1.7 (2026-08-12)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The Tax Authority password is now protected also when it is filled in while
  the user is being created. Until now it was only protected when it was typed
  on an already existing user, and a password saved on the creation screen was
  kept readable and made the communications with the Tax Authority fail
- When the stored Tax Authority password cannot be read (for instance because
  it was loaded by an import), the user now gets a message asking to type the
  password again on the user form, instead of a technical error

5.1.6 (2026-07-31)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- Issuing fiscal documents (invoices, receipts) is faster, especially on
  databases holding years of documents: finding the previously issued
  document of each series no longer slows down as the history grows

5.1.5 (2026-07-28)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- The "IVA 6% AQ. (OB)" purchase tax is no longer archived, so the reduced rate
  is selectable on vendor bills and usable as an E-Fatura tax mapping default

5.1.4 (2026-07-14)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The Payment (multi-way) report no longer registers its printed PDF as a
  chatter attachment

5.1.3 (2026-07-13)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- The Invoice/Payment (multi-way) reports only show up in the print menu when
  the document has a source billing set

5.0.7 (2025-10-26)
~~~~~~~~~~~~~~~~~~~
**FIX**

- Ensure consistent behaviour for Integration source billing on payments


4.3.2 (2024-02-02)
~~~~~~~~~~~~~~~~~~~

**Features**

- Added a new permission to enable PT Experimental Features

4.3.1 (2024-01-24)
~~~~~~~~~~~~~~~~~~~

**Features**

- Enhance l10n_pt_cert_service_backend for multicompany support

4.3.0 (2023-11-16)
~~~~~~~~~~~~~~~~~~~

**Features**

- Initial changelog

Credits
=======

Authors
~~~~~~~

* Exo Software, Lda.

Contributors
~~~~~~~~~~~~

* `Exo Software <https://exosoftware.pt>`_:

  * Pedro Castro Silva
  * André Leite
  * João Costa

* `Growfactor <https://www.growfactor.pt>`_:

  * Álvaro Ribeiro
  * Luís Homem

Maintainers
~~~~~~~~~~~

This module is maintained by Exo Software, Lda.

.. image:: https://exosoftware.pt/logo.png
   :alt: Exo Software
   :target: https://exosoftware.pt
   :width: 100px
