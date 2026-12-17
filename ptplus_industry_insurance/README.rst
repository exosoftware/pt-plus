=============================
Portugal - Insurance Industry
=============================

Features specific to the insurance sector.

Premium receipts
~~~~~~~~~~~~~~~~

Support for the **RP - Premium Receipt** fiscal document type (also known as
"aviso/recibo de prémio" or "aviso de cobrança"), i.e. the document an insurer
sends to the customer, ahead of the payment date, to announce the debit that
starts or renews a policy for a given period.

Only the fiscal side of the document is covered: the policy itself, its
coverage and its billing plan are business specific and belong to each
insurer's own development.

As instructed by the Tax Authority (AT FAQ 3519):

- premium receipts are exported on the SAF-T table 4.3 ``WorkingDocuments``
  with ``WorkType`` ``RP`` and reference the number of the underlying policy on
  the ``OrderReferences`` structure;
- the invoice (``FT`` or ``FR``) exported on the table 4.1 ``SalesInvoices``
  references the premium receipts that originated it, also on
  ``OrderReferences``;
- once the invoice is issued, the premium receipt shows ``WorkStatus`` ``F``
  (invoiced). Cancelling the invoice takes it back to ``N``;
- the ``Payment`` structure of the invoice, or the receipt issued against it,
  is handled by the regular Portuguese invoicing modules.

A premium receipt is issued as a working document and, unlike a quotation, it
keeps its own document type through the confirmation, so that the invoice
issued out of it references the premium receipt itself.

**Table of contents**

.. contents::
   :local:

Installation
============

Add the module to an addons folder, restart Odoo, update the addons list and activate
it.

Usage
=====

Choose the *Premium Receipt* document type on a new quotation and fill in the
policy number, which is required to issue the document. Issue it to send it to
the customer and confirm it when the premium is due. The invoice is then created
from the premium receipt as usual.

Changelog
=========

1.0.0 (2026-12-10)
~~~~~~~~~~~~~~~~~~

**Features**

- Support for the RP - Premium Receipt fiscal document type: own series, policy
  number reported on the SAF-T ``OrderReferences`` of the working document, the
  premium receipt reported on the ``OrderReferences`` of the invoice it
  originates, and the invoiced (``F``) work status

Credits
=======

Authors
~~~~~~~

* Exo Software, Lda.

Contributors
~~~~~~~~~~~~

* `Exo Software <https://exosoftware.pt>`_:

  * André Leite
  * João Costa

Maintainers
~~~~~~~~~~~

This module is maintained by Exo Software, Lda.

.. image:: https://exosoftware.pt/logo.png
   :alt: Exo Software
   :target: https://exosoftware.pt
   :width: 100px
