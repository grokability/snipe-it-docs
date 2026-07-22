---
title: Introduction
excerpt: Snipe-IT is a Free Open Source (FOSS) project built on Laravel
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: requirements
      title: Requirements
---
Snipe-IT was made for IT asset management, to enable IT departments to track who has which laptop, when it was purchased, which software licenses and accessories are available, and so on - although we've definitely seen folks using for non-IT asset tracking as well. Oil rigs, theater equipment, even human body parts! (We didn't ask too many questions about that last one.)


<Image src="https://files.readme.io/a2414c5fa4b1974a91ea492235c6fd72fcc17865d55e277a162f96ae09973a6b-frame_generic_light.png" align="center" />


This project is  actively developed and we [release quite frequently](https://github.com/snipe/snipe-it/releases). **Check out the [Snipe-IT website](https://snipeitapp.com) for a [demo](https://snipeitapp.com/demo), a comprehensive [list of features](https://snipeitapp.com/product), screenshots and [our announcements](https://grokstar.dev/)  for updates on new versions.**

<Callout icon="📘" theme="info">
  ### This is web-based software

  This means that there is no executable file (aka no `.exe` files), and it must be run on a web server and accessed through a web browser. It runs on any flavor of Linux or OSX as well as Windows, **however you are expected to have a decent working knowledge of setting up a web server** on a LAMP (or equivalent IIS) stack.
</Callout>

## # Which Tool is Right?

There is sometimes confusion between different-but-similar systems to manage things. We've <Anchor target="_blank" href="">nicked this list from Inventree</Anchor>[https://docs.inventree.org/en/stable/concepts/terminology/](https://docs.inventree.org/en/stable/concepts/terminology/ "https://docs.inventree.org/en/stable/concepts/terminology/") (with their permission, of course) which breaks these different systems down in order to help clear things up.

Many times these systems work together, sometimes they do not - it really depends on  organization needs. Some tools incorporate aspects of other tool types because they come up often in common use-cases, so there definitely _is_ some overlap in many scenarios, but the tools themselves all really serve different primary purposes.&#x20;

### Inventory Management System (IMS)

Evolves around manufacturing of parts out of other parts. It keeps track of stock, part origin, orders, shelf live and more.

### Part Library Management (PLM)

Keeps track of BOMs, part variants, possible substitutions, versions, IPNs and further part parameters. PLM can also mean product lifecycle management – those systems manage all stages from design through manufacturing up to customer support and recycling.

A similar system is Partkeepr (seems mostly inactive - there is a 3rd party importer).

### Material Resource Planning (MRP)

Material Requirements Planning software, is designed to assist businesses in effectively managing their manufacturing processes. It helps with the planning and control of inventory, production schedules, and procurement activities. MRP software utilizes various algorithms and data inputs, such as sales forecasts, production capacity, and bill of materials, to generate material requirements plans, schedule production orders, and optimize inventory levels.

### Asset Management (AM)

Manages many unique items, which need tracking per part and are assignable to users / groups / locations. These systems often include features like item states, refurbishing / maintenance / reservation, or request-flows. Often these systems are used for IT-Hardware (then they are called ITAM). A good open-source example would be Snipe-IT (that's us!).

### Enterprise Resource Planning (ERP)

Is the centre of your business. It manages timesheets, warehousing, finances (prices, taxes, …), customer relations and more. InvenTree covers parts of this but aims to keep an intuitive and simple user interface. Popular, fully fledged ERPs are ERPNext or odoo.

### Customer Relationship Manager (CRM)

Customer relationship management (CRM) is a technology for managing all your company's relationships and interactions with customers and potential customers.

### Manufacturing Execution System (MES)

A Manufacturing Execution System (MES), oversees, monitors, records, and manages the entire manufacturing process from raw materials to finalized products.

<br />
