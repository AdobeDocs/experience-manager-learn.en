---
title: Customize Adaptive Forms choice components using the Style System
description: Learn how to use the AEM Style System and custom CSS to display Checkbox Group and Radio Button Group options as selectable cards and star ratings.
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

The AEM Style System enables form authors to apply alternative
visual presentations to existing Adaptive Forms Core Components
without creating new components.

In this tutorial, you learn how to use custom CSS and the AEM
Style System to:

* Display Checkbox Group options as selectable cards.
* Display Radio Button Group options as selectable cards.
* Transform a Radio Button Group into a star rating control.

These customizations retain the existing native input controls
and Adaptive Forms runtime.


## Prerequisites

* AEM Forms as a Cloud Service.
* An AEM project using Adaptive Forms Core Components.
* Access to Cloud Manager.
* Permissions to configure Adaptive Form templates and
  component policies.

## Download and deploy the sample client library

The CSS required for the customizations described in this
tutorial is available in the
[AEM Forms Component Enhancements GitHub repository](https://github.com/gbedekar489/aem-forms-component-enhancements).

1. Clone or download the GitHub repository.
1. Copy the `clientlib-forms-enhancements` folder into your
   project's clientlibs directory under the `ui.apps` module.
1. Embed the following category in your application's base
   client library configuration:

   ```text
   aemforms.enhancements
   ```

1. Deploy the project using Cloud Manager.

The following CSS files provide the styles used in this tutorial:

* `option-icons.css`
* `star-rating.css`

>[!NOTE]
>
>If you have already deployed the client library while following
>the Display icons in Adaptive Forms choice components tutorial,
>you do not need to deploy it again, provided your installed
>version contains these styles.

## Understand the AEM Style System

The AEM Style System allows developers to define CSS classes
that form authors can apply to components.

The available styles are configured through component policies
associated with Adaptive Form templates.

In this tutorial, we use the following CSS classes:

| Component | Style Name | CSS Class |
|---|---|---|
| Checkbox Group | Card Layout | `af-checkbox-cards` |
| Radio Button Group | Card Layout | `af-radio-cards` |
| Radio Button Group | Star Rating | `af-star-rating` |

The CSS classes are defined in the sample client library.

## Configure the Checkbox Group card layout

### Create the component policy

1. Navigate to **Tools > General > Templates**.
1. Open the template associated with your Adaptive Form.
1. Open the template in Structure mode.
1. Locate the Checkbox Group component policy.
1. Open the policy configuration.
1. Select the **Styles** tab.
1. Enter `Checkbox Group Styles` as the Policy Title.
1. Under **Allowed Styles**, click **Add**.
1. Enter `Layout` as the style group name.
1. Add the following style:

   | Property | Value |
   |---|---|
   | Style Name | Card Layout |
   | CSS Classes | `af-checkbox-cards` |

1. Leave **Default CSS Classes** empty.
1. Save the policy.

![Checkbox Group Style System configuration](assets/checkbox-card-policy.png)

Leaving Default CSS Classes empty ensures that the standard
component appearance is retained unless the author explicitly
selects the Card Layout style.

### Apply the Card Layout style

Create or open an Adaptive Form based on the configured template.

1. Add a Checkbox Group component.
1. Set the title to **Type of issue**.
1. Configure the following options:

   | Data Value | Display Text |
   |---|---|
   | POTHOLE | Pothole |
   | GRAFFITI | Graffiti |
   | STREET_LIGHT | Street Lights |

1. Save the component configuration.
1. Select the component and apply the **Card Layout** style.
1. Preview the Adaptive Form.

![Checkbox Group displayed as selectable cards](assets/checkbox-cards.png)

Each option is displayed as an individual card.

Selecting a card highlights its border and background.
Users can select multiple cards because the underlying
component retains its native checkbox controls.

### Display icons inside checkbox cards

You can combine the Card Layout style with the option icons
customization.

Configure the Display Text of each option using the following
convention:

```text
Display text|DAM asset path
```

For example:

```text
Pothole|/content/dam/city-icons/pothole.svg
Graffiti|/content/dam/city-icons/graffiti.svg
Street Lights|/content/dam/city-icons/street-light.svg
```

![Checkbox cards displaying icons](assets/checkbox-cards-with-icons.png)

>[!NOTE]
>
>Icons are optional. The Card Layout style works with both
>text-only options and options configured with icons.

Refer to the Display icons in Adaptive Forms choice components
tutorial for instructions on uploading and configuring icons.

## Configure the Radio Button Group card layout

### Create the component policy

Repeat the component policy configuration steps for the
Radio Button component.

Configure the following properties:

| Property | Value |
|---|---|
| Policy Title | Radio Button Group Styles |
| Style Group | Layout |
| Style Name | Card Layout |
| CSS Classes | `af-radio-cards` |

Leave **Default CSS Classes** empty and save the policy.

![Radio Button Group card layout policy](assets/radio-card-policy.png)

### Apply the Card Layout style

1. Add a Radio Button Group component to the Adaptive Form.
1. Set the title to **Contact me**.
1. Configure the following options:

   | Data Value | Display Text |
   |---|---|
   | EMAIL | Email |
   | MOBILE | Mobile |

1. Apply the **Card Layout** style.
1. Preview the Adaptive Form.

To display icons inside the cards, configure the Display Text
as follows:

```text
Email|/content/dam/city-icons/email.svg
Mobile|/content/dam/city-icons/mobile-phone.svg
```

![Radio Button Group with selectable cards](assets/radio-button-cards.png)

Unlike Checkbox Group cards, Radio Button Group cards allow
only one option to be selected at a time.

The existing Adaptive Forms runtime continues to manage the
selected data value.

## Create a star rating control

The Radio Button Group Core Component can also be presented
as a star rating control.

This customization is useful for collecting customer
satisfaction ratings, service feedback, and survey responses.

### Configure the rating options

1. Add a Radio Button Group component to the Adaptive Form.
1. Set the title to **How satisfied are you with our service?**
1. Set the component name to `serviceRating`.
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
>Configure the rating options in ascending order. The CSS
>highlights the selected star and all preceding stars.

### Configure the Star Rating style

Open the existing Radio Button Group component policy.

1. Select the **Styles** tab.
1. Locate the existing Layout style group.
1. Add the following style:

   | Property | Value |
   |---|---|
   | Style Name | Star Rating |
   | CSS Classes | `af-star-rating` |

The Layout style group should now contain the following styles:

| Style Name | CSS Classes |
|---|---|
| Card Layout | `af-radio-cards` |
| Star Rating | `af-star-rating` |

Ensure that **Styles can be combined** is unchecked.

Card Layout and Star Rating are alternative presentations
of the same component and should not be applied simultaneously.

![Radio Button Group policy with Card Layout and Star Rating](assets/radio-card-policy.png)

Save the policy.

### Apply the Star Rating style

1. Return to the Adaptive Form editor.
1. Select the Radio Button Group component configured for ratings.
1. Apply the **Star Rating** style.
1. Preview the Adaptive Form.
1. Select a star to provide a rating.

![Radio Button Group displayed as a star rating control](assets/rating-configuration.png)

The selected star and all preceding stars are highlighted
in gold.

The number of stars is determined by the number of configured
radio button options.

You can configure a three-star, five-star, or ten-star rating
scale without modifying the CSS.

No additional DAM assets are required for the star rating
presentation.

## Understand how the customization works

The card layouts and star rating presentation are implemented
using standard CSS.

### Card layouts

The card layouts use CSS Grid and Flexbox to arrange the
existing checkbox and radio button options.

The CSS `:has()` selector detects the checked state of the
native input and highlights the corresponding card.

For example:

```css
.af-checkbox-cards
.cmp-adaptiveform-checkboxgroup__option-label:has(input:checked),
.af-radio-cards
.cmp-adaptiveform-radiobutton__option-label:has(input:checked) {
    border-color: #2563eb;
    background-color: #eff6ff;
}
```

### Star rating

The star rating implementation uses a CSS pseudo-element
to generate a star symbol.

```css
.af-star-rating
.cmp-adaptiveform-radiobutton__option-label::after {
    content: "\2605";
    font-size: 44px;
    color: #d1d5db;
}
```

The CSS `:has()` selector and sibling selectors highlight
the selected star and all preceding stars.

No additional JavaScript is required to manage card
selection styling or star highlighting.

The underlying native checkbox and radio button controls
remain responsible for selection.

## Verify the selected data values

These customizations modify the visual presentation of the
components without changing their configured data values.

For example, to verify the selected star rating, execute
the following expression in the browser console:

```javascript
guideBridge.resolveNode("$form.serviceRating").value;
```

Selecting the fourth star returns the configured data
value associated with the fourth option.

## Publish the Adaptive Form

Publish the Adaptive Form and any updated template policies.

If the form uses icons, ensure that the corresponding DAM
assets are also published.

Verify that the custom styles are available and rendered
correctly on the publish instance.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Card Layout or Star Rating is unavailable | Verify the component policy associated with the Adaptive Form template. |
| The style is selected but the appearance does not change | Verify that the client library is loaded and the CSS class is applied. |
| Icons are missing from cards | Verify the Display Text configuration and DAM asset accessibility. |
| Star highlighting is incorrect | Verify that rating options are configured in ascending order. |
| Styles work on author but not publish | Verify policy publication, client library availability, and caching. |

## Implementation considerations

Before adopting these customizations in production, validate:

* Browser support for modern CSS selectors, including `:has()`.
* Responsive behavior on mobile devices.
* Keyboard navigation and focus indicators.
* Screen reader accessibility.
* Required-field validation.
* Disabled and read-only states.
* Form reset and submission behavior.
* Compatibility with existing Adaptive Form themes.

These customizations demonstrate alternative presentations
of existing Adaptive Forms Core Components. They are not
additional out-of-the-box component types.

## Summary

In this tutorial, you learned how to use the AEM Style System
and standard CSS to transform existing Adaptive Forms Core
Components into selectable cards and star rating controls.

By leveraging component policies, authors can select the
desired presentation without creating new components or
modifying the underlying Adaptive Forms runtime.

## Related resources

* [AEM Forms Component Enhancements GitHub repository](https://github.com/gbedekar489/aem-forms-component-enhancements)
* Display icons in Adaptive Forms choice components
* [AEM Style System](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/authoring/page-editor/style-system)

