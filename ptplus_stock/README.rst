================
Portugal - Stock
================

Portuguese localization of stock and product movement handling. The feature list includes:

- Legally valid deliveryslip issuing
- Electronic Movement of Goods reporting to the Tax Authtority
- Mandatory end-of-year stock reporting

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

Known issues / Roadmap
======================

The end-of-year stock reporting is not yet valued.

Changelog
=========

5.1.18 (2026-12-17)
~~~~~~~~~~~~~~~~~~~

**Features**

- A transport document issued in another system, such as the Portal das
  Finanças, can now be registered on a transfer with an integration series, so
  the goods leave the stock without issuing a second document. The transfer
  shows the Source Method and an Integration Info tab for the number, the
  system entry date and the signature of the original document. It is not
  reported again to the Tax Authority, keeps the delivery start entered by the
  user, and goes into the SAF-T and the invoices with the number of the
  original document. Before, these transfers could not be validated.

5.1.17 (2026-12-04)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- In the document series of transport documents, the Picking Type Filter now
  only offers active operation types. Before, archived operation types were
  also listed.

5.1.16 (2026-11-26)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- A transfer with several products, each with its own stock valuation entry,
  can now be validated as a transport document. Before, the validation failed
  with a technical error.

5.1.15 (2026-11-18)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Printing the multi-way delivery slip for a transfer that is not an issued
  transport document, such as a receipt from a vendor or a draft, now shows a
  clear message. Before, it failed with a technical error.

5.1.14 (2026-10-29)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The SAF-T now reports, for each line of a transport document, the
  description written on that line of the document, instead of the
  description of the sales order line or the product name. The product name
  is only used when the line has no description

5.1.13 (2026-10-15)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Fixed the Loading/Unloading addresses printed on the delivery slip and
  reported to the Tax Authority for consignment stock movements (tracked as
  a sub-location of our own warehouse): sending consignment stock now
  correctly shows the customer as Unloading instead of repeating our own
  address, and returning it now correctly shows the customer as Loading

5.1.12 (2026-09-30)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Creating several stock operations at once no longer fails with an "Expected
  singleton" error. This happened, for example, when confirming a sales order
  whose components are grouped into waves

5.1.11 (2026-09-09)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The Stock Operations report no longer prints the QR code and the
  certification text. A stock operation is internal paperwork, and only the
  transport document printed from it is a fiscal document

5.1.10 (2026-07-14)
~~~~~~~~~~~~~~~~~~~

**Bugfixes**

- The Delivery Slip (multi-way) report no longer registers its printed PDF as
  a chatter attachment

5.1.9 (2026-07-13)
~~~~~~~~~~~~~~~~~~

**Improvement**

- The Delivery Slip (multi-way) report only shows up in the print menu when
  the picking has a source billing set

5.1.8 (2026-07-07)
~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Printed transport documents now source their loading/unloading partners from
  the same computed fields as the AT webservice communication, so an unknown
  destination is no longer rendered as the company address.

5.1.7 (2026-07-07)
~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Omit CustomerAddress and AddressTo from the AT transport document
  communication when the destination is unknown (no partner nor destination
  warehouse on the picking), instead of sending incomplete or company-fallback
  addresses; SAF-T exports report the unloading place as unknown accordingly.

5.1.6 (2026-06-17)
~~~~~~~~~~~~~~~~~~

**Bugfixes**

- Drop the reverted per-category inventory loss account view on upgrade so the
  registry can load on databases that had the feature installed.

5.1.5 (2026-06-16)
~~~~~~~~~~~~~~~~~~

**Improvement**

- Added the SAF-T element status as an optional column on the transfers list,
  plus list actions to (un)block and to recompute the element on the spot.

5.1.3 (2026-06-03)
~~~~~~~~~~~~~~~~~~

**Features**

- Allow receptions to issue transport documents: selecting a document type on an incoming picking marks it as a fiscal document. Return notes (GD) apply only to deliveries, asset transport notes (GA) accept any operation except deliveries, and waybills (GT) accept internal transfers and deliveries like delivery notes.
- Report the transport movement direction following the actual goods flow, so a reception loads at the counterparty and unloads at our warehouse.

5.1.1 (2026-01-15)
~~~~~~~~~~~~~~~~~~~
**Improvement**

- Change Inventory Statement calculation to stock move lines, and include components and products in transformation (production).


5.1.0 (2025-11-11)
~~~~~~~~~~~~~~~~~~~

**Features**

- Implement SAF-T elements logic with real-time and delayed validations.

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
