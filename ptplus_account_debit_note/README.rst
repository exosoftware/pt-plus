======================
Portugal - Debit Notes
======================

Rules, check and procedures for debit note issuing.
Extends Odoo's debit note module and adapts it for PT Localization.

**Table of contents**

.. contents::
   :local:

Installation
============

Add the module to an addons folder, restart Odoo, update the addons list and activate
it.

Usage
=====

Available soon.

Changelog
=========

5.1.0 (2026-11-20)
~~~~~~~~~~~~~~~~~~~

**Features**

- New "VAT Rate Correction" option when you create a debit note from a
  customer invoice or a vendor bill. It creates a debit note that only charges
  the VAT missing on the invoice, for instance after a VAT rate lower than due,
  as the Ofício-Circulado n.º 25120/2026 requires. Choose the corrected VAT
  rate of each line on the draft debit note; it must be higher than the
  applied one.

5.0.1 (2026-06-24)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Report the SAF-T line ``References`` (origin invoice and reason) on debit
  notes, so they point at the invoice they correct. Adds a dependency on
  ``ptplus_saft``.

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
