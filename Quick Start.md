<link rel="stylesheet" href="./css/step-image.css">

# Quick Start Guide

This page will teach you the basics of ConversationHUD and how to use it in your game.

## Step 1: Access the Conversation Sidebar

1. The module adds a new **Conversation** tab to the sidebar, usually under the **Chat Messages** tab
2. Click the **Conversation** tab button to display the conversation sidebar
3. As a GM, you'll see a button at the bottom to **Create Conversation**

<div class="step-image">
  <a href="./images/quick-start/step_1.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_1.png" alt="Step 1" style="height: 300px"/>
  </a>
</div>

## Step 2: Choose a Conversation Type

When you click "Create Conversation", you'll be prompted to choose a conversation type:

- **GM Controlled**: The GM manually controls which participant is speaking
- **Collective**: Multiple users can control different participants (currently still WIP and not enabled)

<div class="step-image">
  <a href="./images/quick-start/step_2.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_2.png" alt="Step 2" style="height: 300px"/>
  </a>
</div>

## Step 3: Add Participants

After selecting a conversation type, a **Conversation Creation** form window will open. This form contains:

- **Conversation Settings**: A section at the top where you can optionally set a background image for the conversation
- **Conversation Participants**: The main area displaying your participant list (initially empty)
- **Action Buttons**: At the top-right of the participants section:
  - **Pull Participants from Scene** button - to import tokens from the current scene
  - **Add Participant** button - to manually create a new participant
- **Drag & Drop Area**: Inside the participants list, there is a drop area where you can drag actors, tokens or even journal entries to quickly add them to the conversation

<div class="step-image">
  <a href="./images/quick-start/step_3.1.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_3.1.png" alt="Step 3.1" style="height: 300px"/>
  </a>
</div>
<br>

The form is now ready for you to add participants. There are several ways to add participants to your conversation:

### Method 1: Drag and Drop

The fastest way to add participants is by dragging them directly into the conversation window's drop zone:

- **Actors**: Drag from the Actors directory - the actor's name and portrait will be used
- **Journal Entries**: Drag journal entries with pages containing:
  - **Image pages** - Uses the image and caption to create a participant
  - **Monks Enhanced Journal** entries (Person, Picture, Organization, Loot, Place, POI types) - The MEJ data will be used to create a participant
  - **Saved Conversations** - Imports all participants from another conversation at once
- **Conversation Participants**: Drag existing participants from other active conversations or forms

**Tip**: Hold `Ctrl` (or `Cmd` on Mac) while dragging to **replace** all existing participants instead of adding to them.

### Method 2: Manual Entry

For complete control over participant details:

1. Click the **Add Participant** button
2. A new window will appear with the participant configuration form

<div class="step-image">
  <a href="./images/quick-start/step_3.2.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_3.2.png" alt="Step 3.2" style="height: 300px"/>
  </a>
</div>
<br>

3. Fill in the participant details in the form that opens:
   - **Name**: The participant's display name
   - **Display Name**: Toggle whether to show the name to players
   - **Portrait Image**: The character portrait
   - **Portrait Scale**: Adjust the zoom level of the portrait
   - **Portrait Anchor**: Control how the portrait is positioned (vertical/horizontal alignment)
   - **Linked Journal**: Link to a journal entry, useful to quickly access notes or information about the character (optional)
   - **Linked Actor**: Link to an actor, useful when creating conversation participants that have actor sheets already created (optional)
   - **Faction**: Assign a faction to the participant (optional)
4. Click the **Add Participant** button to add the newly created participant to the conversation

This method is ideal when you need precise control or want to add someone not yet in your world.

**Tip**: Don't worry about filling in every field - you can create a participant with just a name, or even leave everything blank! The module will fill in sensible defaults for any missing information.

### Method 3: Pull from Scene

Quickly add multiple characters that are already on your active scene:

1. Click the **Pull Participants from Scene** button
2. A dialog will appear showing all tokens on the current scene
3. Select the tokens you want to add as participants
4. Click confirm to add them all at once

This is perfect for any scene or situation where the NPCs are already placed on the map.

**Note**: When adding participants through any method, their data is processed to ensure compatibility with the conversation system. You can always edit participants after adding them.

### Faction Banners (Optional)

Add visual flair and help players identify allegiances by assigning faction banners to participants. Faction banners appear near the participant portraits during a conversation.

**To configure a faction banner:**

1. **Edit the participant** - Click the edit button on an existing participant or create a new one
2. **Go to the Faction tab** - Switch to the faction tab in the participant form

<div class="step-image">
  <a href="./images/quick-start/step_3.3.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_3.3.png" alt="Step 3.3" style="height: 300px"/>
  </a>
</div>
<br>

3. **Toggle Display Faction** - Enable this to show the faction banner during conversations
4. **Choose or create a faction:**
   - Select an existing saved faction from the dropdown
     **- or -**
   - Create a new faction by selecting the **New Faction** option and filling in the details

**Faction Configuration Options:**

- **Faction Name**: The name of your faction
- **Faction Logo**: An optional image that represents the faction - this could be a crest, symbol, or emblem
- **Display Banner**: When enabled, shows a decorative banner shape behind the logo. When disabled, the logo scales up to fill the entire faction display area
- **Banner Shape**: Select from 6 different decorative banner shapes to frame your faction logo
- **Banner Color**: The tint color applied to the banner shape

**Tip**: Since the logo automatically scales to fill the available space when **Display Banner** is disabled, you can use a detailed banner image as the logo itself - no need to use the decorative banner shapes!

**Saving Factions for Reuse:**

If you create a custom faction configuration, you can save it for future use:

- Click the **Save** button (disk icon) next to the faction name field
- Give it a name and select a folder
- The faction will be saved and available in the dropdown for other participants

Any future changes you make to the saved faction will automatically update across all participants that have it linked.

## Step 4: Finalize Your Conversation

Once you've added participants, you can fine-tune the conversation setup before launching it. Each participant in your list has several controls available:

### Participant Controls

- **Reorder**: Drag participants up or down using the ⇅ handle to arrange them in your preferred order
- **Set Default Active**: Check the checkbox next to a participant to have them highlighted as the active speaker when the conversation starts
- **Edit**: Click the edit button (pencil icon) to modify any participant details like name, portrait, or faction
- **Clone**: Click the clone button to duplicate a participant - useful for creating variations of the same character
- **Remove**: Click the remove button (trash icon) to delete a participant from the conversation

### Conversation Settings

Additionally, uou can also set a **background image** for the conversation in the Conversation Settings section at the top.

<div class="step-image">
  <a href="./images/quick-start/step_4.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_4.png" alt="Step 4" style="height: 300px"/>
  </a>
</div>
<br>

Once you're satisfied with your setup, you're ready to launch!

## Step 5: Launch and Manage the Conversation

When everything is configured, it's time to bring your conversation to life:

### Starting the Conversation

1. Click the **Start Conversation** button at the bottom of the form
2. The conversation form will close and the conversation interface will appear on your screen

<div class="step-image">
  <a href="./images/quick-start/step_5.1.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_5.1.png" alt="Step 5.1" style="height: 300px"/>
  </a>
</div>
<br>

3. Participant will now appear in the conversation sidebar in the order you arranged them
4. In the middle of the screen, you will see the container where the portrait of the active participant will appear along with their faction (if configured)
5. If you set a default active participant, they will be highlighted automatically

### GM Control Panel

As a GM, once the conversation is active, just above the macro hotbar at the botton of the screen you will see an additional control panel with several management options:

<div class="step-image">
  <a href="./images/quick-start/step_5.2.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_5.2.png" alt="Step 5.2" style="height: 60px"/>
  </a>
</div>
<br>

- **Show/Hide**: Toggle conversation visibility for players - useful for preparing conversations before revealing them
- **Minimize**: Collapse the conversation to a compact form to allow users to interact with the scene canvas
- **Lock Minimization**: Lock the minimization state to the state of the GM that activates the lock (by default, any user can minimize the conversation on their device which might not always be the desired behavior)
- **Toggle Background**: Toggle the background image on or off
- **Change Background**: Change the conversation background image
- **Save Conversation**: Save the current conversation setup as a reusable journal entry
- **Close**: End the conversation and remove it from everyone's screen

**Note**: Non-GM players also have a control panel situated in the same spot above the macro hotbar. This control panel however is much more limited and does not have many of the features available for the GMs.

### Indicating the Active Speaker

To control who is the active speaker, all you need to do is:

- **Click** on any participant inside the conversation sidebar to highlight them as the active speaker
- **Click again** on the same participant to clear them of the active speaker highlight
- The highlighted participant will now be visually emphasized to help players keep track who is talking

<div class="step-image">
  <a href="./images/quick-start/step_5.3.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_5.3.png" alt="Step 5.3" style="height: 300px"/>
  </a>
</div>
<br>

**"Speak As" Mode**: If enabled in the module settings, clicking a participant will also automatically switch your chat speaker to that participant - making it seamless to roleplay!

### Tips for Managing Active Conversations

- You can still add participants even after starting - just drag actors, tokens or journal entries into the active conversation window
- Use the minimize feature when you want to continue the conversation but also have scene interactivity
- Toggle visibility when conversations pause but you're not ready to end them

## Step 6: Saving Conversation (Optional)

To reuse a conversation in future sessions:

1. Click the **Save Conversation** button in the control panel
2. Choose a name and a folder for your saved conversation
3. The conversation will now be saved as a special journal entry

<div class="step-image">
  <a href="./images/quick-start/step_6.1.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_6.1.png" alt="Step 6.1" style="height: 300px"/>
  </a>
</div>

### Loading Saved Conversations

Saved conversations appear in the **Journal** sidebar as special journal entries:

1. Open the **Journal** tab in the sidebar
2. Locate your saved conversation and open it like any regular journal sheet
3. Click the **Activate Conversation** button to display it to the connected users

<div class="step-image">
  <a href="./images/quick-start/step_6.2.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/step_6.2.png" alt="Step 6.2" style="height: 300px"/>
  </a>
</div>

### Editing Saved Conversations

You can edit saved conversations at any time using the same familiar interface:

1. Open the saved conversation sheet from the **Journal** sidebar
2. The conversation configuration form will appear - an almost identical interface as the one used to create conversations
3. Make your changes:
   - Add, remove, or edit participants
   - Adjust the background image
   - Reorder participants or change the default active speaker
4. Click **Save Conversation** to save all the made changes

## Additional Features

### Scene-Based Conversations

Link conversations to specific scenes:

1. Open the Scene Configuration
2. Navigate to the **Ambience** tab
3. Under the **Basic Options**, you will now see an additional section dedicated to linked conversations

<div class="step-image">
  <a href="./images/quick-start/scene_conversations.png" target="_blank" title="Click to enlarge">
    <img src="./images/quick-start/scene_conversations.png" alt="Scene conversations" style="height: 300px"/>
  </a>
</div>
<br>

4. Use the **Scene Conversation** dropdown to select a saved conversation to link to the scene
5. Once the scene will be activated, the conversation will automatically start

**Tip**: You can use the **Start Conversation With Visibility Off** toggle to ensure that conversations start without visibility. This is useful when you want to have a conversation associated to a scene but you also want to have control when to show it to the players.

### Embed Conversations in Journal Entries

Like all Foundry documents, conversations can be embeded inside other journal entries. To do this you can either type `@UUID[JournalEntry.<document_id>]{<label>}` or drag and drop a saved conversation in any journal entry. This will allow you to have a quick reference to conversations inside other journal sheets.

**Tip**: Hold `Ctrl` (or `Cmd` on Mac) while clicking on an embeded conversation to instantly activate it. This is very useful if you have notes and want to quickly start a conversation.

### Macro Support

Automate conversation start with macros:

```javascript
// Create a conversation from conversation data
const conversationData = {
  type: "gm-controlled",
  background: "", // Optional
  conversation: {
    data: {
      participants: [
        {
          name: "Lord Blackwood",
          img: "path/to/portrait.jpg",
          displayName: true,
        },
      ],
      defaultActiveParticipant: 0, // Optional
    },
    features: {
      isMinimized: false,
      isMinimizationLocked: false,
      isSpeakingAs: false,
      isBackgroundVisible: true,
    },
  },
};

await game.ConversationHud.createConversation(
  { conversationData: conversationData, currentState: undefined },
  true // Conversation visibility
);

// Load and activate a saved conversation by journal ID
const journalId = "your-journal-entry-id";
const conversationData =
  game.ConversationHud.getConversationDataFromJournalId(journalId);
if (conversationData) {
  await game.ConversationHud.createConversation(
    { conversationData: conversationData, currentState: undefined },
    true // Conversation visibility
  );
}
```

For more macro examples, check the bundled macro compendium included with the module. A comprehensive API guide will be provided in the future to help with advanced macro creation (as well as additional helpers to make macro creation easier).

## Module Settings

For further customization, you can access the module settings in **Game Settings > Configure Settings > ConversationHUD**.

The settings menu provides various options to tailor the conversation experience to your preferences, including:

- **Visual customization**: Adjust portrait styles, aspect ratios, and display options
- **Behavior controls**: Configure how conversations interact with your game
- **Player permissions**: Control what information and features are available to non-GM users
- **Accessibility options**: Customize fonts, sizes, and visual elements for better readability

Explore the settings to fine-tune ConversationHUD to match your game's needs and your personal GMing style!
