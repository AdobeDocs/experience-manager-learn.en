---
title: Dynamic Media Templates
description: Explore Dynamic Media Templates and best practices to optimize media management and content delivery for better performance.
feature: Smart Services, Image Sets, Image Profiles
version: Experience Manager as a Cloud Service
role: User
level: Beginner, Intermediate
doc-type: Feature Video
duration: 383
last-substantial-update: 2025-03-18T00:00:00.000Z
jira: KT-17563
exl-id: 28098410-64d3-4cfc-8bc6-56e1d4016525
TQID: 'https://experienceleague.adobe.com/05I2L71RX8AaTAXaFUH8zueaMEYV8dmtvhS6t6vF3sM'
product_v2:
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: bd0d2470-932c-4269-8eca-6d939b72d9ef
    internal-label: Dynamic Media
  - id: eb3ad9f8-54a2-45f3-abb1-d3976415a718
    internal-label: Personalization
  - id: 74ec00bc-0862-520e-86dc-e377aeccc141
    internal-label: Search
  - id: 8a70d214-ab7b-58c1-b001-2ed2e5d6303d
    internal-label: Operations
  - id: a01bfd36-4ab8-4bf8-9dc0-5b45b890552e
    internal-label: APIs
  - id: a45b1e7f-e65f-4cd3-be86-5cec5d9449ef
    internal-label: Content management
  - id: bf880260-df8b-5119-aa05-7cdf430a7b60
    internal-label: Templates
  - id: da0dfbce-df02-4f8b-b32d-a4e3b1d05085
    internal-label: Configuration
  - id: d4b6216b-4a89-4ff0-8ac0-5a699ba23100
    internal-label: Images and videos
subfeature_v2:
  - id: b2fe52d9-cde8-4c1d-9c28-72ffc0cc7558
    internal-label: Smart Services
  - id: e2dc1259-9034-40fc-a518-b92a34fe6642
    internal-label: Image sets
  - id: afe09f80-87de-4606-96de-7aecd50f1a65
    internal-label: Image profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
---
# Dynamic Media Templates {#dynamic-media-templates}

Create real time customizable templates for your banners and flyers using [!DNL Dynamic Media] templates, a WYSIWYG template editor. Publish your [!DNL Dynamic Media] template and use it in downstream applications. A [!DNL Dynamic Media] template includes image, text, shape, and countdown timer layers. Add parameters to the image, text, shape, and countdown timer layers of the template and use [[!DNL Dynamic Media] URLs](https://experienceleague.adobe.com/en/docs/commerce-admin/content-design/wysiwyg/storage/catalog-urls-dynamic-media) to reposition and resize the layer and update its content in real-time. 

You can further activate this Dynamic Media Template natively within Adobe Journey Optimizer (AJO) to drive 1:1 personalisation. Watch this video to learn more:

>[!VIDEO](https://delivery-p49105-e258067.adobeaemcloud.com/adobe/assets/urn:aaid:aem:26a8ad72-0169-4afb-a355-2e5785803eb5/play?playbacktype=hls&isletterboxed=true)

Some of the key features include:

* **[!DNL Dynamic Media] WYSIWYG Template Editor:** Create customizable banners with image, text, shape, and countdown timer layers.

* **Layer Parameterization:** Define dynamic key-value pairs for layers to enable real-time updates.
* **[!DNL Dynamic Media] URL Support:** Use [!DNL Dynamic Media] URLs for templates, integrating personalized values from Adobe and non-Adobe applications.
* **Layer Visibility Control:** Dynamically hide or show layers as needed.
* **Smart Text Resizing:** Automatically adjust text size to fit designated areas.
* **Countdown Timer Layer:** Add countdown timers to templates and configure their end time, display units (Days, Hours, Mins, Seconds), suffix, fallback text, and CTA. When the seconds component is enabled, the timer renders as an animated GIF.

Some of the key benefits of [!DNL Dynamic Media] templates include:

* **Optimize 1:1 Personalization:** Tailor content to real-time customer signals.
* **Reduce Manual Effort:** Automate and accelerate content creation and management.
* **Ensure Consistent Omnichannel Experiences:** Maintain brand consistency across channels.
* **Reuse Content Effectively:** Avoid single-use content and scale with dynamic, parameterized templates.
* **Mitigate Risks:** Update pricing, discounts, and links in real-time.
* **Enhance Customer Engagement:** Drive interactive, contextually relevant experiences.

>[!NOTE]
>
>Customers with subscriptions to the Enhanced Security SKU cannot use any [!DNL Dynamic Media] capabilities, including [!DNL Dynamic Media] Templates, on that Cloud Services program.

<!--

Learn to create a [!DNL Dynamic Media] template step by step in this video:

>[!VIDEO](https://video.tv.adobe.com/v/3443281)

-->

## AEM Dynamic Media Templates with AJO in Adobe Coworker - Design once, adapt to every moment at send and open time {#dynamic-media-templates-ajo-coworker}

Explore how AEM Dynamic Media templates work with Adobe Journey Optimizer (AJO) in Adobe Coworker to create personalized content variations from a single design. The following video demonstrates how reusable templates simplify content adaptation without creating a separate design for every variation.

>[!VIDEO](https://video.tv.adobe.com/v/3510357)

>[!NOTE]
>
>To participate in AEM Dynamic Media Template with Adobe Journey Optimizer (AJO) in Adobe Coworker co-innovation, send an email to `dm-beta-feedback@adobe.com`.


## Before you begin{#prerequisites-for-dynamic-media-wysiwyg-template}

Fulfil the following requirements to create a [!DNL Dynamic Media] template and generate its delivery URL:

1. Access to [!DNL Dynamic Media].
1. On the [!DNL Assets View] homepage, you have a folder in **[!UICONTROL Dynamic Media Assets]** to save your template. [Create a folder](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/assets-view/add-delete-assets-view) in ![Assets](./assets/templates/Asset-icon.svg)**[!UICONTROL Assets]** to replicate that folder in **[!UICONTROL Dynamic Media Assets]**.
1. [Sync the images available in your [!DNL AEM Assets] instance with [!DNL Dynamic Media] to use them for creating the template](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/dynamicmedia/config-dm).
1. Publish the images to use in creating the template to generate the delivery URL of the template after creating it. The delivery URL can be used in downstream applications.
1. To use a font other than the default [!UICONTROL Adobe Sans F2] font in the template's text layer, [upload and publish the font file to AEM and Dynamic Media simultaneously](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/assets-view/publish-assets-to-aem-and-dm?lang=en#dynamic-media-publish-mode-set-to-upon-activation). [The supported font file formats are, AFM, OTF, PFB, PFM, PhotoFont, TTC, TTF](https://experienceleague.adobe.com/en/docs/dynamic-media-classic/using/upload-publish/uploading-files#supported-asset-file-formats). Also, ensure to [reprocess](/help/assets/reprocessing-assets-view.md) the existing fonts to use them. See [Fonts](https://experienceleague.adobe.com/en/docs/dynamic-media-classic/using/support-files/fonts) for more information.<!--(On [!DNL Assets View] home page, click ![Assets](/help/assets/assets/Asset-icon.svg)**[!UICONTROL Assets]**, navigate to the font file location, select the font file one at a time and click ![Reprocess](/help/assets/assets/Refresh-docs.svg)**[!UICONTROL Reprocess]**)-->
1. Verify the following in Admin View:
   * On the **[!UICONTROL Edit [!DNL Dynamic Media] Configuration page]**, **[!UICONTROL [!DNL Dynamic Media] sync mode]** that is set to **[!UICONTROL Disabled by default]**, is not applied to all AEM folders (**[!UICONTROL Sync all content]** is unchecked). See [configuring Dynamic Media Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/dynamicmedia/config-dm) for more information.
   * **[!UICONTROL [!DNL Dynamic Media] sync mode]** is set to **[!UICONTROL Enable for subfolders]** for the destination folder or subfolder where you plan to save the template after creation. See [configuring [!DNL Dynamic Media] Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/dynamicmedia/config-dm) for more information.
 
## Create [!DNL Dynamic Media] template{#how-to-create-dynamic-media-template}

Execute the following steps to create a [!DNL Dynamic Media] template:

<!--
1. Navigate to your [!DNL Assets View] and [create a folder](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/assets-view/add-delete-assets-view) in ![Assets](./assets/templates/Asset-icon.svg)**[!UICONTROL Assets]**. The folder tree in ![Assets](./assets/templates/Asset-icon.svg)**[!UICONTROL Assets]** replicates in **[!UICONTROL Dynamic Media Assets]**. Save your [!DNL Dynamic Media] template in this [!UICONTROL Dynamic Media Assets] folder. 
1. Select ![Assets](/help/assets/assets/Asset-icon.svg)**[!UICONTROL Assets]** and [upload and publish your images to [!DNL AEM] and [!DNL Dynamic Media] simultaneously](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/assets-view/publish-assets-to-aem-and-dm#dynamic-media-publish-mode-set-to-upon-activation) to use them in creating the template. Publishing images is required to generate the template's delivery URL, after creating the template. The delivery URL can be used in downstream applications.
1. [Execute these asset uploading and publishing steps](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/assets-view/publish-assets-to-aem-and-dm?lang=en#dynamic-media-publish-mode-set-to-upon-activation) to upload and publish a font file to AEM and Dynamic Media simultaneously to use it in creating the template. [!UICONTROL Adobe Sans F2] is the only default font available in the text layer. [The supported font file formats are, AFM, OTF, PFB, PFM, PhotoFont, TTC, TTF](https://experienceleague.adobe.com/en/docs/dynamic-media-classic/using/upload-publish/uploading-files#supported-asset-file-formats). Ensure to [reprocess](/help/assets/reprocessing-assets-view.md) the existing fonts to use them in creating the template (On [!DNL Assets View] home page, click ![Assets](./assets/templates/Asset-icon.svg)**[!UICONTROL Assets]**, navigate to the font file location, select the font file one at a time and click ![Reprocess](./assets/templates/Refresh-docs.svg)**[!UICONTROL Reprocess]**). See [Fonts](https://experienceleague.adobe.com/en/docs/dynamic-media-classic/using/support-files/fonts) to know more about fonts.
-->

1. [Create a blank canvas](#create-a-canvas)
1. [Add images to the canvas](#add-images-to-the-canvas)
1. [Add text layers to the canvas](#add-text-to-the-canvas)
1. [Add shapes to the canvas](#add-shapes-to-the-canvas)
1. [Add countdown timer to the canvas](#add-countdown-timer-to-the-canvas)
1. [Edit or delete a layer](#edit-or-delete-a-layer)
1. [Parameterise layers](#parameterise-a-layer)

### Create a blank canvas{#create-a-canvas}

Execute these steps to create a blank canvas: 

1. Navigate to [!DNL Assets View], select **[!UICONTROL Dynamic Media Templates]** available in the left panel and navigate to your folder to save your template in that folder.

   ![Dynamic Media templates](./assets/templates/DM-Assets1.png)

   >[!IMPORTANT]
   >
   >If you are using Admin view, select the asset and click **[!UICONTROL Create Template]** to view the **[!UICONTROL New Template]** dialog box.

1. Select **[!UICONTROL Create Template]**. The **[!UICONTROL New Template]** dialog box displays.

   ![how to create dynamic templates that can be customised in real time](./assets/templates/new-template.png)

   >[!NOTE]
   >
   >  The template is saved in the location where you create it. On the [!DNL Assets View] home page, select **[!UICONTROL Dynamic Media Assets]** and click **[!UICONTROL Create Template]** to save the template in **[!UICONTROL Dynamic Media Assets]** root folder.
 
1. Specify a template name, define the canvas width and height, and click **[!UICONTROL Create]**. A blank canvas displays with menu options on both sides to use for creating the template. Hover over the menu options to see their tooltip. 
![real-time customizable template](./assets/templates/blank-canvas-page.png)

   >[!NOTE]
   >
   > The allowed width and height range is from 50 to 5000.

**Menu options on the right pane:** Use these options to add the necessary images and text layers to the canvas.

* ![DM Templates](./assets/templates/add-image.svg): Click to add images to the canvas.
* ![customizable templates](./assets/templates/add-text.svg): Click to add texts to the canvas.
* ![customizable templates](./assets/templates/show-layers-list.svg): Click to see the list of all layers (image, text, shape, and countdown timer) on the canvas. Every layer added to the canvas is represented as a separate layer.
* ![add countdown timer](./assets/templates/Smock_Clock_18_N.svg): Click to add a countdown timer layer to the canvas.

**Menu options on the left pane:** Use these options for the following common editor actions.

* ![DM Templates](./assets/templates/layer-selector.svg): Select ![DM Templates](./assets/templates/layer-selector.svg) and click a layer on the canvas to select it.
* ![templates that support customization](./assets/templates/bring-forward.svg): Click ![templates that support customization](./assets/templates/bring-forward.svg) or use keyboard shortcut, **Ctrl** + **`]`** (Windows) or **Cmd** + **`]`** (Mac) to bring a selected layer forward. 
* ![how to create a template that can be customized easily](./assets/templates/send-backward.svg): Click ![how to create a template that can be customized easily](./assets/templates/send-backward.svg) or use keyboard shortcut, **Ctrl** + **`[`** (Windows) or **Cmd** + **`[`** (Mac) to send a selected layer backward.
* ![create a template that can be customized instantly](./assets/templates/undo.svg): Click ![create a template that can be customized instantly](./assets/templates/undo.svg) or use keyboard shortcut, **Ctrl** + **Z** (Windows) or **Cmd** + **Z** (Mac) to undo the last action.
* ![template to create banners rapidly](./assets/templates/redo.svg): Click ![template to create banners rapidly](./assets/templates/redo.svg) or use keyboard shortcut, **Ctrl** + **Y** (Windows) or **Cmd** + **Y** (Mac) to redo the last action.
* ![template to create flyers rapidly](./assets/templates/zoom-in.svg): Click ![template to create flyers rapidly](./assets/templates/zoom-in.svg) or use keyboard shortcut, **Ctrl** + **+** (Windows) or **Cmd** + **+** (Mac) to zoom in the canvas.
* ![template to create banners rapidly](./assets/templates/Zoom-out.svg): Click ![template to create banners rapidly](./assets/templates/Zoom-out.svg) or use keyboard shortcut, **Ctrl** + **-** (Windows) or **Cmd** + **-** (Mac) to zoom out the canvas.
* Press **backspace** or **delete** to delete the selected layer if no text or property is being edited.

Click ![template to create flyers rapidly](./assets/templates/show-layers-list.svg) and select more options (![](./assets/templates/three-dots.svg)) on the Canvas layer to edit the canvas dimensions anytime while creating the template.
![](./assets/templates/edit-canvas1.png)

>[!NOTE]
>
> Templates allow a maximum of 100 layers, including the Canvas.

### Add images to the canvas{#add-images-to-the-canvas}

Execute these steps to add images to the canvas:

1. Click ![create a banner in no time](./assets/templates/add-image.svg) to open the [Asset Selector](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/manage/asset-selector/overview-asset-selector) panel. The panel displays the images in your AEM Assets instance that are synced to [!DNL Dynamic Media]. 
1. Browse the panel or use keywords in the search bar to find a specific image.
1. Drag and drop an image on the canvas to use it. See the [**[!UICONTROL Properties Panel]**](#reposition-resize-delete-a-layer) for resizing or repositioning a layer on the canvas.
![create a banner within seconds](./assets/templates/add-image-to-canvas.png)
1. Enable the **[!UICONTROL Uniform Radius]** toggle and use the **[!UICONTROL Corner Radius]** slider to adjust the roundness of all four corners of an image uniformly. Disable the toggle to customize the corner roundness by assigning specific radius values to each corner.
![adjust corner roundness of image](./assets/templates/enable-uniform-radius-image.png)

#### Stretch an image to fit the layer

You can stretch an image to fit the layer dimensions exactly.

1. Select an image layer on the canvas and expand the **[!UICONTROL Fit]** section in the Properties panel.
1. Enable **[!UICONTROL Stretch To Fit Image]**.

   ![Stretch To Fit Image toggle](./assets/templates/stretch-to-fit-image.png)

   An interactive resize handle appears on the canvas.

1. Resize the image using the interactive resize handle.

1. Click **[!UICONTROL Accept crop]** to apply the new width and height and re-render the image to fill the resized area.

1. Click **[!UICONTROL Cancel crop]** to discard the changes.

   ![Accept crop and Cancel crop buttons](./assets/templates/stretch-to-fit-resize.png)

1. Alternatively, specify the exact **[!UICONTROL Stretch Width]** and **[!UICONTROL Stretch Height]** values in the Properties panel.

When you accept the changes, the image is re-rendered to fill the layer dimensions using the specified width and height.

If you disable **[!UICONTROL Stretch To Fit Image]**, the image is re-rendered without the stretch modifiers and its original aspect ratio is restored. The image is scaled to the last saved **[!UICONTROL Stretch Height]**, with the width adjusted according to the image's natural aspect ratio.

#### Use Stretch To Fit with the delivery URL

When the template is requested using its delivery URL, the image is rendered according to the **[!UICONTROL Stretch To Fit Image]**, **[!UICONTROL Stretch Width]**, and **[!UICONTROL Stretch Height]** settings configured for the image layer.

You can use the delivery URL the same way as other [!DNL Dynamic Media] template delivery URLs.

### Add text layers to the canvas{#add-text-to-the-canvas}

Execute these steps to add text layers to the canvas:

1. Click ![creating new banners quickly](./assets/templates/add-text.svg) to add a text layer to the canvas and open the Properties panel. 
1. Select the layer and click the text to update it. 
1. Select **[!UICONTROL Smart Text Resize]** in the Properties panel to automatically adjust the text length and font size to optimally fit in the designated area. 

>[!NOTE]
>
>The Design canvas, Preview output, and Delivery output may show minor differences in text position or size due to differences in how the content is rendered.


>[!NOTE]
>
>Dynamic Media template text layers that use the `textPs=` rendering command do not support right-to-left (RTL) text flow. When Arabic text is combined with English product names or URLs in the same text layer, the text might appear in the incorrect order, or punctuation might be misplaced. Right-aligning the text does not resolve this limitation. It can affect both the editor preview and the final generated asset.
>
>As a workaround, arrange the text segments in the desired visual order and validate the final generated asset to verify the character order and punctuation. This workaround does not provide full bidirectional text support and might not be practical for large numbers of localized strings.

![best customizable banners](./assets/templates/add-text-layer.png)

See the [**[!UICONTROL Properties Panel]**](#reposition-resize-delete-a-layer) to reposition, resize, rotate or delete the layer. Format your text to the required font, size, color, style, alignment (in the layer) by changing their values in the respective fields under the **[!UICONTROL Text]** section of the panel. The **[!UICONTROL Font Family]** field displays [!UICONTROL Adobe Sans F2] default font, the reprocessed existing fonts and the newly uploaded and published fonts. See point 5 in the [Before you begin](#prerequisites-for-dynamic-media-wysiwyg-template) section above for more information.

[Format specific parts of text](#apply-formatting-to-substring) and [parameterize them to control them independently](#substring-parameterisation).

#### Format selective text {#apply-formatting-to-substring}

Execute the following steps to format specific parts of a string:

1. Select one or more characters in the string to format.
1. Format the selection using the [properties panel](#properties-panel). The following formatting options are applicable to substrings and their parts:
   * **Font Style**: Bold, italic, underline, subscript, and superscript using the **[!UICONTROL Font Style]** option.
   * **Font Properties**: Change font family, color, size, and line spacing using the respective panel options.
   ![format-substring](./assets/templates/format-substring.png)

>[!NOTE]
>
>If a multi-line text layer contains substrings with different font sizes and a custom line spacing is applied, the preview or delivery output may not exactly match the Canvas View. In some cases, the generated output may display reduced spacing between lines.

Each formatted string part displays as a substring in the substring selector, available within the parameters panel. [Add parameters to these formatted parts to format them dynamically using the template's delivery URL](#substring-parameterisation).

### Add shapes to the canvas {#add-shapes-to-the-canvas}

Execute these steps to add shapes to the canvas:

1. Click ![creating shapes](./assets/templates/Shapes.svg), select a shape (rectangle or circle) to add it to the canvas. Use the shape's [[!UICONTROL Properties Panel]](#reposition-resize-delete-a-layer) to reposition, resize, rotate or delete the layer. 
1. Scroll to the **[!UICONTROL Style]** section of the panel, define a hex code in the **[!UICONTROL Shape Color]** field or use the color picker to fill color in the selected shape. 
1. Enable the **[!UICONTROL Uniform Radius]** toggle and use the **[!UICONTROL Corner Radius]** slider to adjust the roundness of all four corners of the rectangle uniformly. Disable the toggle to customize the corner roundness by assigning specific radius values to each corner.
![adjust corner roundness of shapes](./assets/templates/enable-uniform-radius-shape.png)
1. [Add the **[!UICONTROL Hide]** parameter to the selected layer](#parameterise-a-layer) to show or hide the layer in the template in real time using the template URL. 
1. Select the layer to [add a [!UICONTROL CTA] link](#add-CTA-in-dynamic-media-templates) to it, allowing users to click the shape as a hyperlink in the live template.

### Add countdown timer to the canvas {#add-countdown-timer-to-the-canvas}

Execute these steps to add a countdown timer layer to the canvas:

1. Click ![add countdown timer](./assets/templates/Smock_Clock_18_N.svg) to add a countdown timer layer to the canvas. The countdown timer layer is added, and the **[!UICONTROL Properties]** panel opens automatically.

2. Select the countdown timer layer to configure its properties.

3. Use the **[!UICONTROL Position]** section to reposition, resize, rotate, or hide the countdown timer layer.

4. Use the **[!UICONTROL Text]** section to configure the appearance of the countdown timer text, such as font family, font size, text color, alignment, opacity, and rotation.

5. Scroll to the **[!UICONTROL Timer]** section and configure the countdown timer settings, such as specifying the end time, enabling or disabling time units, defining suffix text, and specifying fallback text.

6. Use the **[!UICONTROL CTA]** section to specify a destination URL and make the countdown timer layer clickable.

   ![countdown timer layer properties](./assets/templates/countdown-timer.png)

See the [**[!UICONTROL Properties Panel]**] to reposition, resize, rotate, delete, or parameterise the countdown timer layer.

### Edit or delete a layer {#edit-or-delete-a-layer}

Execute these steps to edit or delete a canvas layer:

1. Click ![templates with support to dynamic updates](./assets/templates/show-layers-list.svg) and select the layer either on the canvas or from the Layers list.
1. Click **[!UICONTROL more options]** (![templates with support to real-time updates](./assets/templates/three-dots.svg)) to edit or delete the layer. 
1. Click **[!UICONTROL Delete]** to delete the layer. 
1. Click **[!UICONTROL Edit]** to edit the layer using the [**[!UICONTROL Properties Panel]**](#reposition-resize-delete-a-layer).
![rapid banner creation](./assets/templates/edit-delete-layer.png)

### Properties panel {#properties-panel}

[!UICONTROL Properties] panel includes sections to [reposition](#reposition-resize-delete-a-layer), [resize](#reposition-resize-delete-a-layer) and [rotate](#reposition-resize-delete-a-layer) a layer. It also provides color fill options for [shape layers](#add-shapes-to-the-canvas), [text formatting options](#text-formatting-options-on-properties-panel) for [text layers](#add-text-to-the-canvas), countdown timer configuration options for [countdown timer layers](#add-countdown-timer-to-the-canvas), and an option to [add a [!UICONTROL CTA] link](#add-CTA-in-dynamic-media-templates) to any selected layer.

To navigate to a layer's properties panel, click ![rapid content creation](./assets/templates/show-layers-list.svg) and select the layer from the list to display its [!UICONTROL Properties] panel. 

![rapid content creation](./assets/templates/properties-panel.png)

From the [!UICONTROL Properties] panel of a layer, select another layer on the canvas to navigate to its [!UICONTROL Properties] panel.
 
#### Reposition, resize, rotate or delete a layer{#reposition-resize-delete-a-layer}

See these common layer editing actions to edit an image, text, shape, or countdown timer layer:

* **Reposition the layer:** Drag the layer to move it anywhere on the canvas. This action updates the X and Y values in the properties panel. X and Y are the coordinates of the layer's center on the canvas plane.
* **Resize the layer:** Select the layer and drag its edge handles to resize it. This action updates the W (width) and H (height) values in the properties panel.
* **Rotate the layer:** Drag the square handle placed vertically above the layer to rotate it around its center. This action updates the angle values in the properties panel. 
* **Delete the layer:** Press **Backspace** or **delete** and then click **[!UICONTROL Confirm]** to delete a selected layer.

#### Text formatting options{#text-formatting-options-on-properties-panel}

Format your text to the required font, size, color, style, alignment (within the layer) by changing their values in the respective fields under the **[!UICONTROL Text]** section on the panel.
Ensure to include **[!UICONTROL Smart Text Resize]**. [!UICONTROL Smart Text Resize] works on [Copyfitting](https://experienceleague.adobe.com/en/docs/dynamic-media-developer-resources/image-serving-api/image-serving-api/http-protocol-reference/text-formatting/r-copy-fitting) algorithm to optimally fill text in the text area and prevents text overflow and minimizes extra space at the bottom of the text.

![content creation in no time](./assets/templates/smart-text-resize.png)

#### Countdown timer properties {#countdown-timer-properties}

Configure the countdown timer settings using the **[!UICONTROL Timer]** section in the [!UICONTROL Properties] panel. These settings control the countdown timer display, expiration behavior, and optional hyperlink functionality.

Use the following options:

* **Days, Hours, Mins, Secs** – Enable or disable specific time units to control which values appear in the countdown timer. When enabled, the selected units display in the countdown timer. When the **Secs** component is enabled, the countdown timer renders as an animated GIF with a 60-second duration. If the **Secs** component is disabled, the timer renders as a static image.

  ![Animated countdown timer showing the seconds countdown](./assets/templates/count-timer.gif)

* **Suffix** – Specify additional text displayed after each enabled time unit. For example, you can use suffix values such as "d", "h", or "m", or separators such as ":" to customize the display format.

* **End Time (Epoch)** – Specifies the exact expiration date and time of the countdown timer. The countdown updates dynamically and displays the remaining time until the specified end time. 
      
    The countdown timer automatically updates on the screen as time elapses. The remaining time is displayed in hours, minutes, and seconds without requiring a manual page refresh.

* **Fallback Text** – Specifies the text displayed after the countdown timer reaches its expiration time. For example, you can display a message such as "Time's up!" or "Offer expired".

To make the countdown timer layer clickable, use the **[!UICONTROL CTA]** section and specify a destination URL.

### Configure a default image in a Dynamic Media template {#configure-default-image}

The Default Image feature lets you specify a fallback image for a [!DNL Dynamic Media] template. If an image referenced in a delivery request cannot be found, [!DNL Dynamic Media] uses the configured default image according to the applicable `DefaultImageMode` configuration.

The default image is configured at the template level.

#### Set a default image {#set-default-image}

To configure a default image for a [!DNL Dynamic Media] template:

1. Open the template in the [!DNL Dynamic Media] Template Editor.
1. Select the **Default Image** icon in the right-side toolbar.
1. In the **Default Image** panel, select the browse/search icon to open the asset picker.

   ![Default Image icon in the Dynamic Media Template Editor](./assets/templates/default-image-icon.png)

1. Browse eligible Image assets with Published Dynamic media sync status.

1. In the **Set Default Image** dialog, confirm your selection.

    ![Confirmation dialog for removing the default image](./assets/templates/remove-default-image-confirmation.png)
1. Select **Save** in the template editor to save the change.

After you save the template, the selected image is included through the `defaultImage` parameter in the template preview and copied delivery URL. Unsaved selections are not used.

#### Replace or remove a default image {#replace-remove-default-image}

To replace the configured default image:

1. Open the Default Image panel.
1. Select **Browse assets** and choose another eligible image.
1. Confirm your selection and select **Save**.

To remove the configured default image:

1. Open the **Default Image** panel and select the delete icon.
1. In the **Remove default image** dialog, select **Remove** to confirm the action.
1. Select **Save** in the template editor to save the change.

After saving, the editor no longer adds the template-specific `defaultImage` parameter. However, a catalog-level default image might still apply.

#### Default image behavior and limitations {#default-image-behavior-limitations}

The behavior of a default image depends on the Dynamic Media `DefaultImageMode` configuration:

* **Mode 0:** The default image replaces the entire requested composition when an image is missing.
* **Mode 1:** The default image replaces all broken or missing image layers

### Parameterise layers {#parameterise-a-layer}

After creating a template with multiple layers of images, texts, shapes, and countdown timers, parameterise the selected layers. When a layer or its property is parameterised, it gets a key-value pair (also called as parameter). This parameter can be included in the template URL to update the layer's position, size or content in real time resulting in template customisation in no time.

To parameterise a layer:

1. click ![instant content creation](./assets/templates/show-layers-list.svg), select a layer and click **[!UICONTROL Parameters]**. The **[!UICONTROL Parameters]** panel displays.
1. Toggle **[!UICONTROL Include Parameter]** to parameterise a property. See the [Parameters panel option](#parameterisation-options-or-allowed-parameters) to know the property's behavior after parameterisation.
1. **Optional:** Rename the parameter name. A parameter name has a layer name followed by a suffix. For a selected layer all its parameterized properties share the same layer name followed by a varying suffix. Rename the layer name by following the semantic naming convention so that when you include the parameter in the URL, the parameter name self explains about the layer's content or its purpose.
1. Click **[!UICONTROL Save]**.
![instant content creation](./assets/templates/parameterise-a-layer.png)
To switch between the Parameter panel of an image and text layer, select the layer on the canvas and click **[!UICONTROL Parameters]**.

#### Parameters panel option {#parameterisation-options-or-allowed-parameters} 

The parameterised properties can be included as URL parameters in the template URL to edit the template in real time using the URL. 

##### Layer parameters{#layer-parameters}

The following are layer parameters that apply to both image and text layers.

**[!UICONTROL X]:** Include to move the layer horizontally along its centerline, parallel to the X-axis of the template plane, by changing the parameter's value in the URL.
**[!UICONTROL Y]:** Include to move the layer vertically along its centerline, parallel to the Y-axis of the template plane, by changing the parameter's value in the URL. 
**[!UICONTROL Width]:** Include to adjust the layer's width by changing the parameter's value in the URL.
**[!UICONTROL Height]:** Include to adjust the layer's height by changing the parameter's value in the URL.
**[!UICONTROL Hide]:** Include to hide or show the layer in the template using 0 (show) and 1 (hide).

##### Image parameter{#image-parameter}

Include **[!UICONTROL Source]** parameter to replace the layer's image with a new image by changing the image path in the parameter's value in the URL.
![image source parameter](./assets/templates/image-parameter.png)

##### Text formatting parameters{#text-formatting-parameters}

Include the following parameters to edit the text, its font, color and size from the delivery URL by updating the parameter values in the URL:

**[!UICONTROL Text]:** Include to update text from the URL.
**[!UICONTROL Font Family]:** Include to update the text's font from the URL.
**[!UICONTROL Font Size]:** Include to update the text's font size from the URL.
**[!UICONTROL Text color]:** Include to update the text's font color from the URL.

##### Countdown Timer parameters {#countdown-timer-parameters}

For countdown timer layers, the following parameters can be included to dynamically update the timer via URL:

* **[!UICONTROL End Time]**: Include to set the countdown's end time. Use a Unix epoch timestamp or predefined date-time format as the parameter value.  
* **[!UICONTROL Fallback Text]**: Include to display text after the countdown ends (e.g., "Time's up!").  
* **Optional timer parameters**:  
  * `countdown_show_days`, `countdown_show_hours`, `countdown_show_mins` - Set 1/0 to show or hide specific time units.  
  * `countdown_cta` – Optional CTA link to redirect after countdown completion.
![timer source parameter](./assets/templates/parameters-timer.png)

These parameters allow real-time updates to the countdown timer directly from the template URL.

##### Parameterize substrings{#substring-parameterisation}

In the **[!UICONTROL Parameters]** panel, scroll to the **[!UICONTROL Substring Parameters]** section. This section includes a **substring selector** that displays the complete string (selected text layer) with consistent formatting or its formatted parts as separate substrings. Select a substring to [parameterize its text, font family, font size, and color](#text-formatting-parameters).
Use the substring selector to [split substrings](#split-substring) to parameterize its individual parts or [merge substrings](#merge-substring) to apply uniform parameters.

###### Split substring{#split-substring}

To parameterize a specific part of a substring, pull out the part to make it a separate substring for individual selection and parameterization. Execute the following steps to split a substring into separate substrings:

1. In the substring selector, select the characters within a substring  to separate it.
1. Click ![split substring](./assets/templates/unmerge.svg) to pull out the selection and make it a separate substring within the **substring selector**. 
![split substring](./assets/templates/split-a-substring.png)
You can select the required substring to [parameterize its text, font family, font size, and color](#text-formatting-parameters).

###### Merge substring{#merge-substring}

Merging substrings removes their existing individual parameters and enables you to apply consistent parameters across the newly formed substring.
Execute the following steps to merge two adjacent substrings to apply uniform parameters to the resulting substring:

1. In the substring selector, select characters across two adjacent substrings with same formatting.
1. Click ![merge substring](./assets/templates/merge.svg) to merge the substrings.

   ![merge identical substrings](./assets/templates/merge-two-substrings.png)

   You can apply uniform parameters to the newly formed substring.

   >[!NOTE]
   >
   >Only substrings with identical formatting can be merged.

### Group layers to control their visibility simultaneously{#group-layers}

Another way to keep your templates flexible, is by using a single parameter name to control multiple layers. This strategy is helpful for the visibility (hide or show layers) parameter, to update the design or graphics from a single template.

Follow these steps to assign the same name to the [!UICONTROL Hide] parameters (![fast content creation](./assets/templates/Visibility-icon.svg)) of multiple layers, allowing you to hide or show them simultaneously.

1. Navigate to the [**[!UICONTROL Properties Panel]**](#parameterise-a-layer) of a layer.
1. Toggle the **[!UICONTROL Hide]** Parameter if not parameterised earlier.
1. **Optional:** Rename the **[!UICONTROL Hide]** Parameter.
1. Copy the **[!UICONTROL Hide]** Parameter name. 
1. Go to the Parameter panel of other layers by selecting them from the canvas and toggle their **[!UICONTROL Hide]** Parameter if not parameterised.
1. Replace their **[!UICONTROL Hide parameter]** name with the copied name.
1. Click **[!UICONTROL Save]** to group the layers. 
1. Execute step 3 and then 4 in the [**[!UICONTROL Preview and Publish]**](#preview-and-publish-template-and-copy-template-deliver-url) section to see your changes. 

## Create a Dynamic Media template from a PSD {#create-a-dynamic-media-template-from-a-psd}

The PSD to Dynamic Media Template conversion feature lets you generate an editable Dynamic Media template from a Photoshop (PSD) file in AEM as a Cloud Service. The generated template is available in the Dynamic Media Template Editor for further editing.

Before you convert a PSD, make sure the required Photoshop settings are enabled in Dynamic Media General Settings.

### Before you begin {#before-you-begin}

Before you convert a PSD file to a Dynamic Media template, make sure the required Photoshop settings are enabled in Dynamic Media General Settings.

1. In AEM, go to **[!UICONTROL Tools]** > **[!UICONTROL Assets]** > **[!UICONTROL Dynamic Media General Settings]**.
1. Select the **[!UICONTROL Photoshop]** tab.
1. Enable the following options:
   * **[!UICONTROL Maintain Layers]**
   * **[!UICONTROL Create Template]**
   * **[!UICONTROL Extract Text]**
1. Select **[!UICONTROL Save]**.
![Dynamic Media General Settings](./assets/templates/dynamic-media-general-setting.png)

Once these settings are enabled, you can import a PSD file to generate a Dynamic Media template.

### Convert a PSD to a Dynamic Media template {#convert-a-psd-to-a-dynamic-media-template}

Before uploading the PSD file to AEM, convert it to 8-bit if it uses 16-bit or 32-bit color depth.

1. In AEM, select **[!UICONTROL Dynamic Media Templates]**.
1. Navigate to the folder where you want to import the PSD file.
1. Select **[!UICONTROL Import PSD]**.
![Import PSD](./assets/templates/import-psd.png)

1. In the **Import PSD** dialog, browse for and select the `.PSD` file you want to convert.
1. Verify the destination **Path**.
1. Select **[!UICONTROL Import]**.
![Import PSD Tab](./assets/templates/import-psd-tab.png)

The PSD file is processed and a Dynamic Media template is generated.

The generated template is displayed in **[!UICONTROL Dynamic Media Templates]**.

By default, the generated template name follows this format:

`<PSD-file-name>_template`

You can open the generated template in the Dynamic Media Template Editor for further editing.

>[!NOTE]
>
>If the PSD file is uploaded in Admin view, the template is created in the same folder in Admin view.

### Resolve missing fonts {#resolve-missing-fonts}

If a PSD contains fonts that are not available in Dynamic Media, the generated Dynamic Media template is displayed with a **[!UICONTROL Missing Fonts]** indicator. The template preview is not rendered until the missing font issue is resolved.

![Edit template fonts](./assets/templates/edit-template.png)

>[!NOTE]
>
>Text layers that have missing fonts are rendered using Adobe Sans F2 until the missing fonts are resolved.

You can resolve missing fonts by adding the original font to Dynamic Media or replacing it with an available font.

To resolve a missing font:

1. Select the **[!UICONTROL Missing Fonts]** indicator.
1. Select **[!UICONTROL Edit]** to open the template.
1. In the Template Editor, select the missing-font alert to view the unavailable fonts.
1. Choose one of the following options:

    * To use the original font, upload the missing font to AEM and make it available for Dynamic Media. Once the font is available in Dynamic Media, it will available in editor for replacement.

    * To use an available font, select a font from the automatically populated list in the Replacement column, then select [!UICONTROL Replace].

1. If multiple occurrences of the same missing font exist, select **[!UICONTROL Replace all]**.
1. Save the template.

![Missing fonts](./assets/templates/missing-font.png)

After the missing font is added or replaced, the template preview is rendered.

### Re-extract a template from a PSD {#re-extracting-a-template-from-a-psd}

Reprocessing a PSD that already has a generated template does not create a new template or update the existing template.

To generate a new template from the PSD:

1. Delete the existing generated template.
1. Reprocess the original PSD.

A new Dynamic Media template is then generated.

### PSD file recommendations {#psd-file-recommendations}

For best results when converting a PSD file to a Dynamic Media template, follow these recommendations:

* **Use 8-bit PSD files:** Use 8-bit PSD files for Dynamic Media template creation. As a best practice, convert 16-bit or 32-bit PSD files to 8-bit before uploading them.

* **Use a single page or artboard:** PSD to Dynamic Media template conversion supports a single page or artboard. PSD files with multiple pages or artboards may result in an incomplete or incorrect template.

* **Avoid using `+` in image layer names:** Avoid using the `+` character in image layer names. For example, use `my_sample_psd_file` instead of `my_sample+psd_file`. Using the `+` character in an image layer name may cause the image layer to be converted incorrectly and can result in image synchronization issues.

* **Apply rotation at the layer level:** For image and text layers that require rotation, apply rotation at the individual layer level rather than to the overall PSD composition. For text layers, use layer-level rotation only; avoid **Vertical Text** or other text alignment options, as they may cause inaccurate layer rendering in the generated Dynamic Media template.

### Impact of PSD file operations {#impact-of-psd-file-operations}

Copying, moving, or deleting the original PSD does not affect the generated Dynamic Media template. The generated template is managed separately.

If the template is no longer required, delete it manually. Deleting the original PSD does not automatically delete the generated template.

### Download generated templates {#downloading-generated-templates}

Generated Dynamic Media templates currently do not support the **[!UICONTROL Download]** option.

### Image assets used in the PSD {#image-assets-used-in-the-psd}

Image layers used in the PSD are extracted and displayed in the generated Dynamic Media template.

However, the individual images extracted from the PSD are not visible as separate assets in AEM Assets. Therefore, the extracted images cannot be independently managed in AEM Assets.

### Gradient layers {#gradient-layers}

The Dynamic Media Template Editor does not support Photoshop gradient layers or gradient fill layers.

If a PSD contains gradient layers:

* The generated template may not exactly match the original PSD.
* In some cases, the gradient may be converted to an image.
* The final appearance may differ from the original design.

For best results, avoid using gradient or gradient fill layers in PSD files intended for Dynamic Media Template conversion.

### Smart Objects with shapes {#smart-objects-with-shapes}

PSD files containing Smart Objects combined with shapes may not be extracted accurately.

For example, an image placed inside a shape using a Smart Object may appear differently in the generated template.

For best results, avoid complex combinations of Smart Objects and shapes in PSD files intended for template conversion.

### Masking layers {#masking-layers}

PSD files that use masking layers may not always be extracted accurately. As a result, the generated Dynamic Media template may look different from the original PSD design.

For best results, avoid complex masking configurations in PSD files intended for template conversion.

### Maximum layer limit {#maximum-layer-limit}

The Dynamic Media Template Editor supports up to **100 layers** in a template.

If a PSD contains more than 100 layers, the generated template may not fully match the original PSD. Layers beyond the supported limit are not rendered in the Template Editor.

For best results, use PSD files containing **100 layers or fewer** when converting them to Dynamic Media Templates.

### Use rasterized images {#use-rasterized-images}

If possible, use rasterized images in the PSD to reduce the number of layers. This may helps in smoother opening/editing in the Dynamic Media Template Editor.

## Preview and publish the Dynamic Media template to copy the delivery URL {#preview-and-publish-dynamic-media-template-and-copy-template-deliver-url}

Execute these steps to preview and publish the template and copy the delivery URL:

1. On the canvas page, click **[!UICONTROL Preview]**. You can also navigate to **[!UICONTROL Assets View]** **>** **[!UICONTROL Dynamic Media Assets]** **>** find and select your template **>** click **[!UICONTROL Edit Template]** **>** click **[!UICONTROL Preview]**. The preview page displays the template, its parameters (parameterized layers and properties), publish status, and the **[!UICONTROL Publish]** option.
1. Select parameters from the **[!UICONTROL Template Parameters]** panel to edit their values and instantly update the content, size, position, or text formatting of the corresponding template layer in the preview. For example: 
   1. Select a text layer and edit its text.
   1. Select an image layer, click ![creating content on the fly](./assets/templates/add-image.svg), select an image from the asset selector, and click **[!UICONTROL Refresh]**. 
   1. Select a countdown timer layer to modify the end time, display units, suffix, fallback text, or CTA

   The template updates immediately, displaying the edited text and replacing the previous image with the new one. Additionally, the image parameter value reflects the new image path. Similarly, you can resize a layer by adjusting its values, and the changes are applied to the template in real time. 
1. Select the **[!UICONTROL Hide]** parameter for [grouped layers](#group-layers) from the list to show or hide them together in the template. 
1. **Optional:** Change the **[!UICONTROL Hide]** parameter value between 0 and 1 and click **[!UICONTROL Refresh]** to see the changes. Layers with the same **[!UICONTROL Hide]** parameter hides or displays together. Similarly, you can control the layers' visibility from the URL.

   ![creating content on the fly](./assets/templates/dm-templates-publish-status.png)
   You can also toggle **[!UICONTROL Include all parameters]** to edit all of the displayed parameter values and see the updates in the template preview.
   <br>
1. To publish the template from the preview page, click **[!UICONTROL Publish]**  and confirm to publish. A **[!UICONTROL Publish Complete]** message displays and the publish status updates to **[!UICONTROL Published]**.

### Copy the delivery URL

The selected parameters on the **[!UICONTROL Preview]** page become the URL parameters in the template URL.

Ensure the images in the template are already published to AEM and Dynamic Media to generate the delivery URL of the template.

Execute the following steps to copy the delivery URL of the template:

1. Click **[!UICONTROL Copy URL]**. The **[!UICONTROL Copy URL]** dialog box displays. Select and copy the displayed URL. The first parameter in the URL starts after a question mark **([!UICONTROL ?])** and a key-value pair starts with **[!UICONTROL $]** and ends with **[!UICONTROL &]**. The key and value are separated by an equals sign **([!UICONTROL =])**, with the key on the left and the value on the right. 
1. Paste this URL in your browser tab and see your live template. Customize the template in real time by updating the required parameter's value (Key's value) in the URL directly as demonstrated in [step 2](#preview-and-publish-template-and-copy-template-deliver-url) of **Preview and Publish** section.  
1. Use this URL for rapid merchandising of your products or services. You can share this URL with your customers or integrate it into your website or any downstream third-party application to display the banner and make real-time updates to it to reflect the ongoing offers.

## Make real-time updates to the Dynamic Media template from the URL {#update-the-template-from-the-url}

Editing parameters directly in the URL can be tedious. To simplify: 

1. Copy the URL and paste it into a notepad. 
1. Use Cmd+F (Mac) or Ctrl+F (Windows) to find and edit the parameter values. Such as:
   * Find and replace image paths for image layers.
   * Find the layer's [parameterized](#parameterise-a-layer) coordinates, width and height, to adjust their values. 
   * Edit text, font, color, size, or alignment for text layers. 
   * Change visibility values between 0 and 1. 

Paste this updated URL in your browser to view the changes. 

## Edit the Dynamic Media template {#edit-the-template}

Edit the template by following these steps:

1. On the [!DNL Assets view], click **[!UICONTROL Dynamic Media Assets]**.
2. Navigate to the template location.
3. Select the template.
4. Click **[!UICONTROL Edit Template]**. The template canvas displays the template and the list of all its layers in the Layers panel. Start editing your template as per your requirements.

## Add Call to Action (CTA) link to your Dynamic Media template layer {#add-CTA-in-dynamic-media-templates}

Turn any image, text or shape layer of your [!DNL Dynamic Media] template into a hyperlink by adding a CTA link to it that directs users to a target page. 

Execute these steps to add a CTA link to a layer:

1. Navigate to your template location, select the template and click ![edit](./assets/templates/edit-pen-icon.svg) **[!UICONTROL Edit Template]**. The template displays on the canvas.
1. Select the template layer and [navigate to its properties panel](#edit-or-delete-a-layer) to add a CTA link to it.
1. On the properties panel, select **[!UICONTROL Add CTA]**, specify the destination URL in the **[!UICONTROL URL]** field and click **[!UICONTROL Save]**. 

   ![add CTA](./assets/templates/add-cta.png)

1. Click **[!UICONTROL Preview]** and select **[!UICONTROL Publish]** to publish your template, if not published earlier. 
1. Navigate to the folder where this template is saved, select this template and click ![details page](./assets/templates/details-page-icon.svg) **[!UICONTROL Details]**.
1. Click **[!UICONTROL Copy Options]** and select **[!UICONTROL Copy Embed Code]**. Ensure to publish the template images to [!DNL AEM and Dynamic Media] to copy the embed code.
    
   ![copy embed code](./assets/templates/copy-options1.png)

   The following is an example of the Embed Code:

   ``` json
    <div class="adobe-dynamicmedia-template-embed-container">
    <img id="<Image ID>>" src="<Image Source>>" alt="adobe dynamicmedia template" usemap="#adobe-dynamicmedia-template-map" width="800" height="300">
    <map name="adobe-dynamicmedia-template-map">
    <area shape="rect" coords="417,-60,817,340" href="https://business.adobe.com/products.html" alt="Layer with CTA" title="https://business.adobe.com/products.html" target="_blank">
    <area shape="rect" coords="6,206.57,129,231.43" href="https://business.adobe.com/products.html" alt="Layer with CTA" title="https://business.adobe.com/products.html" target="_blank">
    </map>
    </div>
   ```

1. Add the copied embed code to your site's HTML file and run it in your browser to display the template.

1. Click the CTA element on the template to navigate to the destination page.

Watch this step by step video to learn how to add a CTA link to a template layer.

>[!VIDEO](https://video.tv.adobe.com/v/3457616)

## Manage Dynamic Media templates in Adobe Journey Optimizer {#dynamic-media-templates-ajo-integration}

Add your Dynamic Media template in Journey Optimizer and update your media content whenever needed. You can now incorporate personalization fields into your media, allowing you to create more customized and engaging content within Journey Optimizer.

For more information, see [Manage Dynamic Media templates in Adobe Journey Optimizer](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/content-management/combine/aem-dynamic#dynamic-media-template).

## Important points to note {#important-points-to-note}

* After creating a template with parameterized image layers for dynamic updates, ensure that the images intended for future updates share the same dimensions as the parameterized images. This ensures the images fit perfectly within the layers without overflowing or leaving empty spaces. Currently, the template does not support automatic dimension adjustments to fit images into the layers.
* There is no substring support in a text layer. The user cannot apply different font properties on substring of a text layer.
* Support of multiple [!DNL Dynamic Media] companies is not currently available with [!DNL Dynamic Media] Templates.
* In case of copy or move, Destination Selector shows all the folders (including non-[!DNL Dynamic Media] synced folders). Also, currently, it does not display the [!DNL Dynamic Media] Template assets (both of these are limitations of the destination selector).
* Any update operation on a folder (for example, Publish or Delete) from Assets section impacts the [!DNL Dynamic Media] Templates available within that folder. 
* Trash does not work for [!DNL Dynamic Media] Templates. If an asset is moved to trash and then restored, the asset is restored in AEM but not on [!DNL Dynamic Media]. The same is valid for [!DNL Dynamic Media] Templates.

## See also

* Explore [[!DNL Dynamic Media] and its capabilities](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/dynamicmedia/dynamic-media)
* Explore [[!DNL Dynamic Media] with OpenAPI capabilities](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/dynamicmedia/dynamic-media-open-apis/dynamic-media-open-apis-overview)
