
Portugal - Credit Notes
=======================

Rules, check and procedures for credit note issuing.

**Table of contents**

.. contents::
   :local:

Installation
============

Add the module to an addons folder, restart Odoo, update the addons list and activate
it.

You'll need to have OCA's `Account Invoice Refund Link <https://github.com/OCA/account-invoicing>`_ module
available on your system before installing this module.

Usage
=====

Available soon.

Changelog
=========

5.1.0 (2026-11-20)
~~~~~~~~~~~~~~~~~~~

**Features**

- New "VAT Rate Correction" option when you create a credit note from a
  customer invoice or a vendor bill. It creates a credit note that only
  corrects the VAT, for instance after a wrong VAT rate, as the Ofício-Circulado
  n.º 25120/2026 requires. Each line refers to the invoice line it corrects,
  has no taxable amount and carries only the VAT difference.
- On the draft credit note, choose the corrected VAT rate of each line and
  remove the lines that need no adjustment. The line description then states
  the corrected VAT rate, for instance "VAT rate correction to 6%".
- A credit note can't be posted while a line has no corrected VAT rate, when
  the corrected rate is not lower than the applied one, or when it adjusts
  more VAT than the invoice line still has.
- The adjustment lines use the archived product "VAT Adjustment", created on
  the first VAT adjustment of the company. This product can't be deleted nor
  restored.
- A VAT adjustment does not reduce the quantity that later credit notes of
  the same invoice can return.

5.0.4 (2026-09-29)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The migration now absorbs ``account_invoice_refund_link`` also on databases
  migrated through the Odoo upgrade platform, which leaves the module in the
  "to upgrade" state instead of "installed".

5.0.3 (2026-09-23)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Credit notes registered as integration documents (issued by another
  software, for instance imported from a SAF-T file) no longer require each
  line to point at a line of the corrected invoice, which may not exist in
  Odoo. The check still applies to the credit notes issued here.

5.0.2 (2026-08-18)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Subsection lines on a credit note are no longer required to reference a
  line of the original invoice, just like section and note lines.

5.0.1 (2026-06-24)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Emit the SAF-T line ``References`` (Reason only, no Reference) on rappel
  credit notes, taking the reason from the move reference. Adds a dependency on
  ``ptplus_saft``.
- Require a reference on rappel credit notes, since it is reported as the
  SAF-T References/Reason (a rappel credit note has no origin invoice).

5.0.0 (2023-11-16)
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
  * João Costa
  * André Leite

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
