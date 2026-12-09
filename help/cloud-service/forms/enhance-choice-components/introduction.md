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

Enhance the user experience of Adaptive Forms by displaying icons
alongside the options in Drop-down, Checkbox Group, and Radio Button
Group Core Components.

For example, a banking application can display country flags in a
country selection drop-down, or a municipal service request form can
display icons representing potholes, graffiti, and damaged street lights.

This tutorial demonstrates how to implement graphical options in AEM
Forms as a Cloud Service using a reusable client library, without
creating custom components or modifying the underlying Adaptive Forms
runtime.

![Adaptive Forms drop down with icons](assets/dropdown-icons.png)

## Prerequisites

* AEM Forms as a Cloud Service.
* An AEM project using Adaptive Forms Core Components.
* Access to Cloud Manager to deploy custom client libraries.
* SVG or PNG icons uploaded to AEM Assets.

## Download and deploy the sample client library

The JavaScript and CSS required for this customization are available
in the [AEM Forms Component Enhancements GitHub repository](https://github.com/gbedekar489/aem-forms-component-enhancements).

Perform the following steps to integrate the sample into your existing
AEM project:

1. Clone or download the [GitHub repository.](https://github.com/gbedekar489/aem-forms-component-enhancements)
1. Copy the `clientlib-forms-enhancements` folder into your project's
   clientlibs directory under the `ui.apps` module.
1. Include the following client library category in your application's
   base client library configuration:

   ```text
   aemforms.enhancements
   ```

1. Commit the changes to your project repository.
1. Deploy the project using Cloud Manager.

The following files in the sample client library are responsible for
rendering and styling the option icons:

* `option-icons.js`
* `option-icons.css`

>[!NOTE]
>
>The sample client library also contains other Adaptive Forms
>enhancements that are covered in separate tutorials.

## Upload the sample icons to AEM Assets

The sample SVG icons used in this tutorial are available in the
[GitHub repository](https://github.com/gbedekar489/aem-forms-component-enhancements/tree/main/assets/icons/city-icons).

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

The sample client library uses the existing Display Text property
to specify both the display label and an optional icon path.

Use the following convention when configuring the Display Text:

```text
Display text|DAM asset path
```

For example:

```text
Pothole|/content/dam/city-icons/pothole.svg
```

The pipe character (`|`) separates the display label from the
icon path.

The custom JavaScript extracts these two values and displays
the icon alongside the label.

>[!NOTE]
>
>The customization does not modify the configured Data Value.
>The existing Adaptive Forms runtime continues to manage
>selection, validation, and data binding.

## Display icons in a Drop-down component

Create or open an Adaptive Form based on Core Components.

1. Add a Drop-down component to the form.
1. Open the component's configuration dialog.
1. Set the title to **Type of Issue**.
1. Configure the following options:

### Pothole

Data Value:

```text
POTHOLE
```

Display Text:

```text
Pothole|/content/dam/city-icons/pothole.svg
```

### Graffiti

Data Value:

```text
GRAFFITI
```

Display Text:

```text
Graffiti|/content/dam/city-icons/graffiti.svg
```

### Street Lights

Data Value:

```text
STREET_LIGHT
```

Display Text:

```text
Street Lights|/content/dam/city-icons/street-light.svg
```

Save the component configuration.

![Configure Drop-down options with icon paths](assets/dropdown-configuration.png)

Preview the Adaptive Form and expand the drop-down.

The icons appear alongside their corresponding options. When an
option is selected, its icon and display text appear in the
collapsed drop-down.

![Drop-down displaying graphical options](assets/dropdown-icons.png)

## Display icons in a Checkbox Group

Add a Checkbox Group component to the Adaptive Form.

Configure the options using the same Display Text convention
described in the previous section.

For example:

```text
Pothole|/content/dam/city-icons/pothole.svg
Graffiti|/content/dam/city-icons/graffiti.svg
Street Lights|/content/dam/city-icons/street-light.svg
```

Specify a corresponding Data Value for each option.

![Configure Checkbox Group options](assets/checkbox-configuration.png)

Save the configuration and preview the form.

The icons appear alongside the existing checkbox controls.
Users can select multiple options, and the Adaptive Forms
runtime continues to maintain the selected data values.

![Checkbox Group displaying icons](assets/checkbox-icons.png)

## Display icons in a Radio Button Group

Add a Radio Button Group component to the Adaptive Form.

Set the title to **Contact me** and configure the following options.

### Email

Data Value:

```text
EMAIL
```

Display Text:

```text
Email|/content/dam/city-icons/email.svg
```

### Mobile

Data Value:

```text
MOBILE
```

Display Text:

```text
Mobile|/content/dam/city-icons/mobile-phone.svg
```

![Configure Radio Button Group options](assets/radio-button-configuration.png)

Save the configuration and preview the form.

The Email and Mobile options appear with their respective icons.
The existing radio buttons continue to provide single-selection
behavior.

![Radio Button Group displaying icons](assets/radio-button-icons.png)

## Configure options without icons

Icons are optional.

To display an option without an icon, specify only the Display Text
without the pipe delimiter or DAM asset path.

For example:

```text
Other
```

A form can contain multiple choice components with different icons,
as well as standard choice components without icons.

No additional JavaScript configuration is required for each
component instance.

## Understand how the customization works

The customization uses standard browser technologies to enhance
the presentation of existing Adaptive Forms Core Components.

The JavaScript performs the following operations:

1. Identifies the supported choice components.
1. Reads the option display text.
1. Separates the display label and icon path using the pipe delimiter.
1. Validates that the icon path references a same-origin DAM asset.
1. Creates an HTML image element and inserts it alongside the
   display label.

### Drop-down rendering

For the Drop-down component, the implementation uses the modern
HTML customizable select capability.

The CSS property `appearance: base-select` enables graphical
options on supported browsers.

The HTML `selectedcontent` element displays the content associated
with the selected option.

The implementation retains the native HTML select element instead
of replacing it with a third-party drop-down widget.

### Checkbox and radio button rendering

Checkbox Group and Radio Button Group components use native
HTML labels, which already support image elements.

The sample JavaScript inserts an image alongside the existing
input control and display label.

### Handle dynamic option updates

A `MutationObserver` detects changes to the rendered components
and reapplies the icon rendering logic when necessary.

The customization does not introduce a new component property,
custom Sling Model, or HTL override.

## Verify the selected data values

The customization changes the visual presentation of the options
without changing their configured Data Values.

For example, selecting Email in a Radio Button Group named
`contactDetails` can be verified using the following browser
console expression:

```javascript
guideBridge.resolveNode("$form.contactDetails").value;
```

When the Data Value is configured as `EMAIL`, the expected
result is:

```text
EMAIL
```

The existing Adaptive Forms runtime continues to manage the
selected value.

## Browser compatibility

Graphical Drop-down options require browser support for the
customizable select capability.

On browsers without this capability, the sample implementation
is designed to display text labels without icons.

Checkbox Group and Radio Button Group icons do not depend on
customizable select support.

>[!NOTE]
>
>Validate the customization against the browsers supported
>by your application.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Icons are not displayed | Verify that the client library is loaded and the icon paths are correct. |
| DAM paths appear in the option labels | Verify that `option-icons.js` is included in the client library. |
| A backslash appears after the display label | Use only the pipe character as the delimiter. |
| Icons appear on author but not on publish | Verify that the assets are published and accessible. Check for cached responses. |
| Drop-down icons do not appear in a particular browser | Verify support for `appearance: base-select`. |

## Implementation considerations

The sample demonstrates a presentation-layer customization
of Adaptive Forms Core Components.

The icon path is stored as part of the existing `enumNames`
property. Applications that consume display labels in rules,
localization workflows, generated documents, or integrations
should account for this convention.

Before adopting the customization in production, validate:

* Browser compatibility.
* Accessibility and keyboard navigation.
* Dynamic option updates.
* Form reset and validation.
* Repeatable panels.
* Form submission behavior.
* Performance of DOM observation.

>[!NOTE]
>
>The sample implementation currently excludes multi-select
>Drop-down components from icon rendering.

## Summary

In this tutorial, you learned how to display icons in Drop-down,
Checkbox Group, and Radio Button Group Core Components using
a reusable client library.

By leveraging standard HTML, JavaScript, and CSS, you can enhance
the visual presentation of existing Adaptive Forms Core Components
while preserving their configured data values and runtime behavior.

## Related resources

* [Adaptive Forms Drop-down Core Component](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/drop-down-list)
* [Adaptive Forms Checkbox Group Core Component](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/checkbox-group)
* [Adaptive Forms Radio Button Core Component](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/radio-button)
* [AEM Forms Component Enhancements GitHub repository](https://github.com/gbedekar489/aem-forms-component-enhancements/)