---
title: Display icons in Adaptive Forms choice components
description: Enhance the user experience of Adaptive Forms by displaying icons alongside the options in Drop-down, Checkbox Group, and Radio Button Group Core Components.
type: Documentation
role: Developer
level: Beginner, Intermediate
version: Experience Manager as a Cloud Service
feature: Adaptive Forms
topic: Development
jira: KT-23374
badgeVersions: label="AEM Forms as a Cloud Service" before-title="false"
---

# Display icons in Adaptive Forms choice components

Enhance the user experience of Adaptive Forms by displaying icons alongside the options in Drop-down, Checkbox Group, and Radio Button Group Core Components.

For example, a banking application can display country flags in a country selection drop-down, or a municipal service request form can display icons representing potholes, graffiti, and damaged
street lights.

This enhancement uses a ready-to-use client library without requiring you to create custom components or write JavaScript and CSS.

![Adaptive Forms drop-down with icons](assets/dropdown-icons.png)

## Prerequisites

Before following this tutorial, download and deploy the sample client library as described in
[Ready-to-use Core Component enhancements](../core-components-enhancements/overview.md).

## Upload the sample icons to AEM Assets

The sample SVG icons used in this tutorial are available in the [GitHub repository](https://github.com/gbedekar489/aem-forms-component-enhancements/tree/main/assets/icons/city-icons).

1. Download the sample icons from the GitHub repository.
1. Navigate to **Assets > Files** in your AEM author instance.
1. Create a folder named `city-icons`.
1. Upload the downloaded SVG files to the folder.

The resulting DAM structure should be as follows:

```text
/content/dam/city-icons/
    email.svg
    mobile-phone.svg
    pothole.svg
    graffiti.svg
    street-light.svg
```

![Sample SVG icons stored in AEM Assets](assets/dam-icons.png)

You can also use your own SVG or PNG images to meet your
business requirements.

>[!IMPORTANT]
>
>Publish the assets to make them available on the publish instance.

## Configure the option display text

Adaptive Forms choice components use two properties to define
their options:

* **Data Value:** The underlying value associated with an option
  when it is selected.
* **Display Text:** The label displayed to the user.

To display an icon alongside an option, configure the Display
Text property using the following convention:

```text
Display text|DAM asset path
```

For example:

```text
Pothole|/content/dam/city-icons/pothole.svg
```

The pipe character (`|`) separates the display label from the
icon path.

The client library extracts the icon path and displays the
icon alongside the label.

>[!NOTE]
>
>The customization does not modify the configured Data Value. The existing Adaptive Forms runtime continues to manage selection, validation, and data binding.

## Display icons in a Drop-down component

Create or open an Adaptive Form based on Core Components.

1. Add a Drop-down component to the form.
1. Open the component's configuration dialog.
1. Set the title to **Type of Issue**.
1. Configure the following options:

   | Data Value | Display Text |
   |---|---|
   | POTHOLE | `Pothole\|/content/dam/city-icons/pothole.svg` |
   | GRAFFITI | `Graffiti\|/content/dam/city-icons/graffiti.svg` |
   | STREET_LIGHT | `Street Lights\|/content/dam/city-icons/street-light.svg` |

1. Save the component configuration.

![Configure Drop-down options with icon paths](assets/dropdown-configuration.png)

Preview the Adaptive Form and expand the drop-down.

The icons appear alongside their corresponding options.
When an option is selected, its icon and display text appear
in the collapsed drop-down.

![Drop-down displaying graphical options](assets/dropdown-icons.png)

## Display icons in Checkbox Group and Radio Button Group components

The Checkbox Group and Radio Button Group components use the same Display Text convention as the Drop-down component to display icons alongside their options.

1. Add a Checkbox Group or Radio Button Group component to your Adaptive Form.
1. Open the component's configuration dialog.
1. Specify the Data Value and configure the Display Text using
   the following convention:

   ```text
   Display text|DAM asset path
   ```

1. Save the component configuration and preview the Adaptive Form.

### Checkbox Group example

Configure a Checkbox Group component to allow users to select one or more neighbourhood issues.

Use the following Display Text values:

```text
Pothole|/content/dam/city-icons/pothole.svg
Graffiti|/content/dam/city-icons/graffiti.svg
Street Lights|/content/dam/city-icons/street-light.svg
```

![Configure Checkbox Group options](assets/checkbox-configuration.png)

The icons appear alongside the existing checkbox controls, allowing users to select multiple options.

![Checkbox Group displaying icons](assets/checkbox-icons.png)

### Radio Button Group example

Configure a Radio Button Group component to allow users to select their preferred contact method.

Use the following Display Text values:

```text
Email|/content/dam/city-icons/email.svg
Mobile|/content/dam/city-icons/mobile-phone.svg
```

![Configure Radio Button Group options](assets/radio-button-configuration.png)

The icons appear alongside the existing radio button controls, allowing users to select a single option.

![Radio Button Group displaying icons](assets/radio-button-icons.png)


A form can contain multiple choice components with different icons, as well as standard choice components without icons.

No additional JavaScript configuration is required for each component instance.

## Browser compatibility

Graphical Drop-down options require browser support for the modern HTML customizable select capability.

On browsers without this capability, the sample implementation is designed to display text labels without icons.

Checkbox Group and Radio Button Group icons do not depend on customizable select support.

>[!NOTE]
>
>The sample implementation currently excludes multi-select Drop-down components from icon rendering.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Icons are not displayed | Verify that the client library is loaded and the icon paths are correct. |
| DAM paths appear in the option labels | Verify that the option icons JavaScript is loaded. |
| A backslash appears after the display label | Use only the pipe character as the delimiter when configuring Display Text. |
| Icons appear on author but not on publish | Verify that the assets are published and accessible. Check for cached responses. |
| Drop-down icons do not appear in a particular browser | Verify browser support for `appearance: base-select`. |

## Implementation considerations

The icon path is stored as part of the existing `enumNames` property. Applications that consume display labels in rules,localization workflows, generated documents, or integrations should account for this convention.

Before using the enhancement in production, validate browser compatibility, accessibility, keyboard navigation, dynamic option updates, form reset, repeatable panels, and form submission behavior.

## Related resources

* [Ready-to-use Core Component enhancements](../core-components-enhancements/overview.md)
* [Display options as selectable cards and star ratings](../choice-component-styles/card-layouts-and-star-ratings.md)
* [Adaptive Forms Drop-down Core Component](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/drop-down-list)
* [Adaptive Forms Checkbox Group Core Component](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/checkbox-group)
* [Adaptive Forms Radio Button Core Component](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/radio-button)