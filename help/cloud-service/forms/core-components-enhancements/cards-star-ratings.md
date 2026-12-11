---
title: Customize Adaptive Forms choice components using the Style System
description: Learn how to use the AEM Style System to display Checkbox Group and Radio Button Group options as selectable cards and star ratings.
type: Documentation
role: Developer
level: Beginner, Intermediate
version: Experience Manager as a Cloud Service
feature: Adaptive Forms
topic: Development
jira: KT-23379
badgeVersions: label="AEM Forms as a Cloud Service" before-title="false"
---

# Customize Adaptive Forms choice components using the Style System

Enhance the visual presentation of Adaptive Forms choice components using ready-to-use styles and the AEM Style System.

In this tutorial, you learn how to:

* Display Checkbox Group and Radio Button Group options as selectable cards.
* Transform a Radio Button Group into a star rating control.

These enhancements retain the existing native input controls and Adaptive Forms runtime without requiring you to create custom components or write CSS.

## Prerequisites

Before following this tutorial, download and deploy the sample client library as described in
[Ready-to-use Core Component enhancements](../core-components-enhancements/overview.md).

Ensure that you have permissions to configure Adaptive Form templates and component policies.

## Configure component styles

The AEM Style System allows form authors to apply alternative visual presentations to existing Core Components.

The available styles are configured through component policies associated with Adaptive Form templates.

The sample client library provides the following styles:

| Component | Style Name | CSS Class |
|---|---|---|
| Checkbox Group | Card Layout | `af-checkbox-cards` |
| Radio Button Group | Card Layout | `af-radio-cards` |
| Radio Button Group | Star Rating | `af-star-rating` |

### Configure the Checkbox Group policy

1. Navigate to **Tools > General > Templates**.
1. Open the template associated with your Adaptive Form.
1. Open the template in Structure mode.
1. Locate and open the Checkbox Group component policy.
1. Select the **Styles** tab.
1. Enter `Checkbox Group Styles` as the Policy Title
   if you are creating a new policy.
1. Under **Allowed Styles**, add a style group named `Layout`.
1. Configure the following style:

   | Property | Value |
   |---|---|
   | Style Name | Card Layout |
   | CSS Classes | `af-checkbox-cards` |

1. Leave **Default CSS Classes** empty if no default
   style is required.
1. Save the policy.

![Checkbox Group Style System configuration](assets/checkbox-card-policy.png)

### Configure the Radio Button Group policy

Repeat the preceding steps for the Radio Button Group component.

Create a style group named `Layout` and configure the following two styles:

| Style Name | CSS Classes |
|---|---|
| Card Layout | `af-radio-cards` |
| Star Rating | `af-star-rating` |

Ensure that **Styles can be combined** is unchecked because Card Layout and Star Rating are alternative presentations of the same component.

Save the policy.

![Radio Button Group Style System configuration](assets/radio-card-policy.png)

## Display options as selectable cards

The Card Layout style transforms Checkbox Group and Radio Button Group options into individual selectable cards.

### Checkbox Group

1. Add a Checkbox Group component to your Adaptive Form.
1. Configure the options.
1. Select the component in the Adaptive Form editor.
1. Open the style selection and select **Card Layout**.
1. Preview the Adaptive Form.

![Checkbox Group displayed as selectable cards](assets/checkbox-cards.png)

Each option is displayed as an individual card. Selected cards are highlighted with a blue border and a light blue background.

Users can select multiple cards.

### Radio Button Group

1. Add a Radio Button Group component to your Adaptive Form.
1. Configure the options.
1. Select the component in the Adaptive Form editor.
1. Open the style selection and select **Card Layout**.
1. Preview the Adaptive Form.

![Radio Button Group displayed as selectable cards](assets/radio-button-cards.png)

Unlike Checkbox Group cards, Radio Button Group cards allow only one option to be selected at a time.

### Display icons inside cards

You can combine the Card Layout style with the option icons enhancement to display graphical cards.

![Checkbox cards displaying icons](assets/checkbox-cards-with-icons.png)

Refer to [Display icons in Adaptive Forms choice components](../core-components-enhancements/display-icons-in-choice-components.md) for instructions on uploading and configuring icons.

## Create a star rating control

Use the Star Rating style to transform a Radio Button Group into a rating control for collecting customer satisfaction ratings, service feedback, or survey responses.

### Configure the rating options

1. Add a Radio Button component to the Adaptive Form.
1. Set the title to **How satisfied are you with our service?**
1. Set the layout to Horizontal.
1. Configure the following options:

   | Data Value | Display Text |
   |---|---|
   | 1 | Very dissatisfied |
   | 2 | Dissatisfied |
   | 3 | Neutral |
   | 4 | Satisfied |
   | 5 | Very satisfied |

1. Save the component configuration.

![Configure Radio Button Group rating options](assets/rating-configuration.png)

>[!IMPORTANT]
>
>Configure the rating options in ascending order. The selected star and all preceding stars are highlighted.

### Apply the Star Rating style

1. Select the Radio Button Group component in the Adaptive
   Form editor.
1. Open the style selection and select **Star Rating**.
1. Preview the Adaptive Form.
1. Select a star to provide a rating.

![Radio Button Group displayed as a star rating control](assets/star-rating.png)

The number of stars is determined by the number of configured radio button options.

You can configure different rating scales without modifying the CSS.

No additional DAM assets are required for the star rating presentation.

## Publish the Adaptive Form

Publish the Adaptive Form, updated template policies, and any referenced DAM assets.

Verify that the enhancements render correctly on the publish instance.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Card Layout or Star Rating is unavailable | Verify the component policy associated with the Adaptive Form template. |
| The style is selected but the appearance does not change | Verify that the client library is loaded and the correct CSS class is configured. |
| Icons are missing from cards | Verify the Display Text configuration and DAM asset accessibility. |
| Star highlighting is incorrect | Verify that rating options are configured in ascending order. |
| Styles work on author but not publish | Verify policy publication, client library availability, and caching. |

## Implementation considerations

The enhancements modify the visual presentation of the components without changing their configured data values.

Before using the enhancements in production, validate browser compatibility, responsive behavior, accessibility, keyboard navigation, form validation, and compatibility with your existing Adaptive Form themes.

## Related resources

* [Ready-to-use Core Component enhancements](../core-components-enhancements/overview.md)
* [Display icons in Adaptive Forms choice components](../core-components-enhancements/display-icons-in-choice-components.md)
* [AEM Style System](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/authoring/page-editor/style-system)