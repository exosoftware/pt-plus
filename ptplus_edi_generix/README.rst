
Portugal - Generix EDI
======================

Allows Odoo to electronically transmit CIUS-PT enabled invoices to the
Generix EDI platform in order to have them delivered to your customer.


Installation
============

Just install.

Configuration
=============

Before setting up this module, you'll need to install its base module:
Portugal - E-invoicing CIUS-PT.

After this module installation you'll see a new option on every sales journal
that belongs to a Portuguese company. It's called CIUS-PT (Generix) and is
available on the Electronic Data Interchange section. Set it if you wish to
deliver the CIUS-PT XML file to your customers through the Generix brokerage
services. Keep in mind that only one CIUS-PT related option is allowed to be
selected.

You must insert your Generix platform credentials on the Generix EDI zone of
the Portugal section on the Invoicing/Accounting settings. For testing purposes,
you can use these credentials:



Usage
=====

Select a Generix enabled journal on every invoice you want to transmit to the
Generix broker. After that, just post the invoice as you normally do. Posted
invoices will display a note saying they're set to be transmitted to Generix.

An asynchronous multi-step process is then performed automatically by Odoo:

* **Request a document submission**: Odoo sends the XML to Generix and receives
  a Request Id. Generix will then queue the request and have the document
  validated to determine if the submission request can be accepted.
* **Check for request submission status**: Odoo keeps checking the submission
  status until it's Finished. A Document Id will than be received.
* **Check for document integration status**: Odoo keeps checking the
  integration status until it's Received or Paid (by the customer).

Odoo maintains a common cron job for all e-invoicing interactions and these
processes are no exception. Each interaction is executed on a cron task. This
means that the full workflow can take a few hours to complete, depending on the
cron periodicity. If you are in a hurry, you can go to invoice page on the
backend and keep clicking on the Send Now link (on the top of page), until the
workflow is completed. In either case, you can follow up on the workflow on the
EDI Documents separator of the invoice (in developer mode). To see all the
details please enable all the Generix related columns.

In complex electronic invoicing scenarios you may wish to set a default broker
for each customer. To do that, you can select a Default EDI Format on the
Invoicing tab of the partner form. After that, the default journal for the
partner invoices will be based on that choice.


Changelog
=========

5.3.2 (2026-11-23)
------------------

**Bugfixes**

- When Generix answered the status of one sent invoice with an error, the
  scheduled status update stopped at that invoice, and no other invoice got its
  status updated. That invoice is now skipped until the next run, and the
  others are updated.

5.3.1 (2026-11-23)
------------------

**Bugfixes**

- An invoice scheduled to be sent to Generix whose CIUS-PT XML was missing kept
  failing on every run of the scheduled sending with an unclear error. The XML
  is now generated again before the invoice is sent; when it cannot be
  generated, the reason is written on the invoice and the sending is retried on
  the next run.

5.3.0 (2026-11-20)
------------------

**Features**

- New Net Prices in E-invoices option on the customer (Invoicing tab, in the
  Customer Invoices section, shown when the e-invoice format is CIUS-PT). When
  it is ticked, the lines of the e-invoice carry the unit price with the
  discount already deducted and no line discount, for customers whose platform
  does not accept discounts. The line and invoice totals stay the same.

5.2.0 (2026-11-11)
------------------

**Features**

- When the customer address of the invoice has a GLN, the e-invoice identifies
  the buyer by that GLN, so each store of a retail chain can be identified by
  its own GLN. The GLN field of the contact, so far shown only on delivery
  addresses, is now visible on every contact (Sales & Purchase tab). One GLN
  per contact serves both purposes: on a store it identifies the buyer, on a
  delivery address it identifies the place of delivery.

5.1.0 (2026-11-06)
------------------

**Features**

- Invoices sent to Generix follow the Scheduled E-invoice Sending option of the
  electronic invoicing settings: when it is ticked, their e-invoice is kept
  and transmitted to Generix only at the time of the scheduled sending.
- Installing the module activates the scheduled action that follows up on the
  e-invoices sent to Generix ("EDI: Perform web services operations"). Odoo
  ships it archived, so until now it had to be activated by hand, or the
  status of the e-invoices was never updated.

Credits
========

Contributors
------------

* `Exo Software <https://exosoftware.pt>`_:

  * Pedro Castro Silva
  * Diogo Pereira

Maintainer
----------

This module is maintained by Exo Software, Lda.

.. image:: https://exosoftware.pt/logo.png
   :alt: Exo Software
   :target: https://exosoftware.pt
   :width: 100px
