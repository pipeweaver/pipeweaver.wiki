There have been a lot of questions about getting Pipeweaver working with EasyEffects.

Some Pipeweaver routing configurations are incompatible with the way EasyEffects processes audio. In particular, if an application is routed to a specific output in Pipeweaver and you enable processing for that application in EasyEffects, the processed audio will be sent to the output configured in EasyEffects instead of continuing through Pipeweaver's selected route.

Most of the reports and issues posted here are from people trying to apply **global effects** (such as headphone EQ) while still using Pipeweaver for routing. This guide shows how to configure both applications so that:

* Output effects (for headphones/speakers) are applied globally.
* Input effects (for your microphone) are processed correctly.
* Pipeweaver remains responsible for routing and mixing.

> **Note**
> This setup only supports one microphone and one output device (headphones or speakers). EasyEffects cannot apply effects to multiple input or output devices simultaneously. Additionally, using per-application processing in EasyEffects may interfere with Pipeweaver's per-application routing, so this guide is intended for global input and output effects only.

Huge shout-out to wwmm, the author of EasyEffects who did most the leg work for this guide.

## 1. Configure EasyEffects

Open the **☰** menu and select **Preferences**.

Navigate to **Audio** and ensure the following options are **disabled**:

* `Process all output streams`
* `Process all input streams`

<img width="560" height="88" alt="image" src="https://github.com/user-attachments/assets/745b3c5d-90a1-47cf-b4d7-c7b313f6bfab" />

Close the Preferences window and return to the main EasyEffects window. Open the **PipeWire** tab.

Configure the devices as follows:

### Input

* Disable **Use default input**.
* Set **Name** to your **physical microphone**.

### Output

* Disable **Use default output**.
* Set **Name** to your **physical headphones or speakers**.

<img width="553" height="266" alt="image" src="https://github.com/user-attachments/assets/9e318bdc-4ec8-435c-b704-c2917e4355b7" />

EasyEffects is now configured.

## 2. Configure Pipeweaver

Open the Pipeweaver UI.

For your **Microphone Source**:

* Open the device selector.
* Deselect your physical microphone.
* Select **Easy Effects Source**.

For your **Headphones/Speakers Target**:

* Open the device selector.
* Deselect your physical headphones/speakers.
* Select **Easy Effects Sink**.

<img width="383" height="368" alt="image" src="https://github.com/user-attachments/assets/c0305f25-7b5d-40f5-8dd8-aab3e9b431cc" />

<img width="282" height="284" alt="image" src="https://github.com/user-attachments/assets/6bd2009b-5909-4fa5-b08e-c702f029bbcc" />

## How it works

With this configuration:

* **Microphone effects** are applied in EasyEffects before audio reaches Pipeweaver for routing.
* **Output effects** are applied in EasyEffects after Pipeweaver has finished routing and mixing audio.

You can now add or adjust effects in the **Input** and **Output** sections of EasyEffects, and they will be applied automatically while Pipeweaver continues to handle all audio routing.
