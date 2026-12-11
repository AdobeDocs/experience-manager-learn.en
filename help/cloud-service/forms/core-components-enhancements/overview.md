---
title: Ready-to-use Adaptive Forms Core Component enhancements
description: Enhance Adaptive Forms Core Components using a ready-to-use client library that provides graphical options, selectable cards, star ratings, address autocomplete, enhanced navigation, and inline image previews.
feature: Adaptive Forms, Core Components
version: Cloud Service
topic: Development
role: Developer
level: Intermediate
---

# Ready-to-use Adaptive Forms Core Component enhancements

Enhance the user experience of Adaptive Forms in Adobe Experience Manager (AEM) Forms as a Cloud Service using a collection of
ready-to-use component enhancements.

These enhancements are available through a reusable client library that you can integrate into your existing AEM project. You do not
need to create custom components or write JavaScript and CSS to use the provided enhancements.

Once the client library is deployed, form authors can configure the enhancements using existing Adaptive Forms authoring
capabilities, such as component properties, the AEM Style System, and Rule Editor custom functions.

## Available enhancements

The sample client library provides the following enhancements:

| Enhancement | Core Component | Description |
|---|---|---|
| Address autocomplete and location picker | Text Input | Display address suggestions and the selected location on an interactive map. |
| Option icons | Drop-down, Checkbox Group, Radio Button Group | Display icons alongside option labels. |
| Selectable cards | Checkbox Group, Radio Button Group | Display options as selectable cards, with or without icons. |
| Star ratings | Radio Button Group | Collect user feedback using a configurable number of stars. |
| Vertical tab icons | Vertical Tabs | Display icons alongside tab titles. |
| Navigation progress bar | Vertical Tabs | Display the user's current position within a multi-section form. |
| Inline image preview | File Attachment | Display previews of uploaded images directly within the form. |

## Try the interactive sample

Explore the available enhancements in a sample Adaptive Form designed for reporting neighbourhood issues.

The sample demonstrates how multiple enhancements can be combined to create a richer form-filling experience.

![Sample Adaptive Form with enhanced Core Components](assets/neighbourhood-issue-form.png)

[Try the interactive sample form](https://publish-p133654-e1305513.adobeaemcloud.com/content/forms/af/report-a-neighborhood-issue.html){target="_blank"}

## Prerequisites

* AEM Forms as a Cloud Service.
* An AEM project using Adaptive Forms Core Components.
* Access to Cloud Manager to deploy the client library.

## Download the client library

The JavaScript, CSS, and sample icons required for these enhancements are available in the
[AEM Forms Component Enhancements GitHub repository](https://github.com/gbedekar489/aem-forms-component-enhancements).

[Download the sample repository](https://github.com/gbedekar489/aem-forms-component-enhancements/archive/refs/heads/main.zip)

The repository contains a reusable client library named `clientlib-forms-enhancements`.

It also includes sample SVG icons that you can upload to AEM Assets and use when configuring the enhancements.

## Integrate the client library into your AEM project

1. Clone or download the GitHub repository.
1. Copy the `clientlib-forms-enhancements` folder into the clientlibs directory of your existing AEM project's `ui.apps` module.

   For example:

   ```text
   ui.apps/src/main/content/jcr_root/apps/
       your-project/
           clientlibs/
               clientlib-forms-enhancements/
   ```

1. Open the `.content.xml` file of your application's
   base client library.
1. Add the following client library category to the
   existing `embed` property:

   ```text
   aemforms.enhancements
   ```

   Preserve any existing embedded client library categories.

1. Commit the changes to your project repository.
1. Deploy the project using Cloud Manager.

>[!NOTE]
>
>You only need to install and deploy the client library once. All the enhancements included in the deployed library are then available to Adaptive Forms that load the client library. Individual enhancements may require additional authoring configuration.

## Get started

After deploying the client library, follow the individual tutorials in this section to configure the enhancements in your Adaptive Forms.

You can use the enhancements independently or combine them to meet your form design requirements.

>[!NOTE]
>
>These enhancements are reusable customization samples and are not additional out-of-the-box Core Component features.Validate the >samples against your application's browser, accessibility, security, and production requirements.