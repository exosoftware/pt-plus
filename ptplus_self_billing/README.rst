=======================
Portugal - Self-billing
=======================

Install this module to allow legally compliant self-billing, which is an
invoicing process where a company invoices itself on behalf of a supplier.

**Table of contents**

.. contents::
   :local:

Installation
============

Add the module to an addons folder, restart Odoo, update the addons list and
activate it.

Configuration
=============

* To allow self-billing invoices for a supplier, check its Self-billing field
  on the supplier card
* If you're planning on transmitting the self-billing invoices via webservices
  to the Tax Authority you should fill the vendor's credentials (see Roadmap)
* Create a fiscal document type for that partner's self billing invoices. Don't
  forget to check the self-billing flag and fill the self-billing partner. You
  must also create a new sequence for the vendor's self-bills.

Usage
=====

To issue and print self-billing invoices:
* On a vendor bill, activate the Self-billing option. You'll then be able to
select the fiscal document type you created on the previous step.
* Validate the invoice.
* Use the regular Print menu options to print the self-billing invoice. The
document will look as if the vendor is the issuer and your company is the customer.

To export the SAF-T file for a self-billing partner:
* Open the SAF-T PT exporting wizard
* Select Self-billing on the Type field
* Select the specific self-billing partner
* Select the dates and other usual options and export

Known issues / Roadmap
======================

The self-billing series registration webservices are not yet implemented.

Changelog
=========

5.0.1 (2026-12-09)
~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The module now installs in databases where the Odoo electronic invoicing
  module (UBL/CII) is not up to date. Before, the installation stopped with
  an error about a missing view.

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
