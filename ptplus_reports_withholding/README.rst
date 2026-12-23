=======================================
Portugal - Withholding Tax Statements
=======================================

Add legally compliant income and withholding tax related statements and reports.

* Annual Withholding Statement
* Monthly Withholding Statement
* Modelo 30
* Modelo 10

**Table of contents**

.. contents::
   :local:

Installation
============

Add the module to an addons folder, restart Odoo, update the addons list and activate
it.

Usage
=====

Known issues / Roadmap
======================

Available soon.

Changelog
=========

1.6.2 (2026-12-10)
~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Monthly withholding statement: the XML now rounds each amount to the cent.
  Before, an amount such as 1190.37 could go out as 1190.36 on its line, and
  the AT refused the file because the total was different from the sum of the
  lines.

1.6.1 (2026-11-12)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- Modelo 30: the computation now stops with a clear message when the company
  has no VAT. Before, the XML was exported with errors from the AT schema that
  didn't show the cause.

**Bugfixes**

- Modelo 30: the column of table 7 is now translated as the payment guide
  number, not the payslip number.

1.6.0 (2026-11-12)
~~~~~~~~~~~~~~~~~~~

**Features**

- Modelo 30: when the Portuguese payroll is installed, the declaration now
  includes the salaries paid to non-resident employees, read from their
  validated payslips. Each employee is declared as dependent work (income type
  15). When the employee has no IRS rate, the income is declared as taxed under
  a double taxation convention (regime 02); otherwise it is declared as taxed
  under the IRS Code (regime 01), with the rate and the IRS withheld on the
  payslips, which is also added to the dependent work total.

1.5.0 (2026-11-09)
~~~~~~~~~~~~~~~~~~~

**Features**

- Modelo 10: from 1 January 2027 the AT only accepts the declaration as an XML
  file. The statement can now export the declaration as XML, next to the TXT
  file. The online submission sends the TXT file until 31 December 2026, which
  is the only format the AT accepts up to then, and the XML file from
  1 January 2027. The TXT file will be removed in a future version.

1.4.2 (2026-08-20)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The tabs of the monthly statement and of the income statement are now shown in
  your language, instead of always in English.

1.4.1 (2026-08-20)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The withholding statements no longer require the accounting modules to be
  installed: they are part of the invoicing offer and work on their own.

1.4.0 (2026-08-19)
~~~~~~~~~~~~~~~~~~~

**Improvement**

- Monthly Withholding Statement: the statement now warns you when a credit note
  was posted on a period other than the one of the invoice it corrects, listing
  the credit notes that don't belong to the period being filed and the ones,
  from later periods, that do. The withholding is due on the period of the
  invoice, so those periods have to be filed again as a replacement statement.

**Bugfixes**

- Modelo 30: filling the statement no longer fails with a technical error when
  the PT+ accounting module isn't installed: it is now installed along with this
  one, since the beneficiary's country code (Quadro 08, field 33) comes from it.

- Modelo 30: the taxation regime (Quadro 08, field 36) is now taken from the
  withholding tax used on each line, instead of always being reported as
  "01 - Tributação nos termos dos Códigos do IRS e/ou IRC". Fill the
  **Withholding Taxation Regime** field on your withholding taxes; the
  statement now warns you when it is missing.

1.3.0 (2026-07-15)
~~~~~~~~~~~~~~~~~~~

**Features**

- Modelo 10: submit / validate / consult / receipt / errors online through the
  AT "Obrigações Acessórias" webservice.

**Improvement**

- Reuse the shared ``l10n_pt.oa.statement.mixin`` from ptplus_reports for the OA
  webservice; each model only declares its model code and file format (Modelo 30
  ``M30`` XML, Modelo 10 ``M10`` TXT).

1.2.0 (2026-07-14)
~~~~~~~~~~~~~~~~~~~

**Features**

- Modelo 30: submit, validate, consult and fetch the receipt online through the
  AT "Obrigações Acessórias" webservice, reusing the generated declaration XML.

1.0.0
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
