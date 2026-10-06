# HR Connect (Lily): Terms of Use Acknowledgement
### Click-by-click build guide for Copilot Studio (classic) + Power Automate + SharePoint

---

## How it works

1. A **gate topic** fires whenever a user sends a message and Lily doesn't already know they've accepted the ToU.
2. The gate calls a **Check flow**. The flow looks in a SharePoint list for an "Accepted" row for this user, for the current ToU version, that hasn't expired.
3. **If a valid row exists**, the gate saves the expiry date in a global variable and steps aside. Lily answers normally, and the flow won't run again this conversation.
4. **If no valid row exists**, the user gets an Adaptive Card with Accept / Decline.
   - **Accept** → the **Record flow** writes a row that expires in 365 days → Lily continues.
   - **Decline** → the Record flow logs the decline → the conversation ends with an alternate HR contact.
5. **Re-prompting:** after 365 days, or when you bump the ToU version, the check fails and the user sees the card again.

Work through the parts in order. Each one ends with a **✅ Checkpoint**. Don't move on until it passes.

---

## Before you start

Gather these first:

| Item | Example | Notes |
|---|---|---|
| SharePoint site for the list | `https://citynational.sharepoint.com/sites/HRConnect` | Use the same site as your HR Forms list if you like |
| Full ToU document URL | PDF in a SharePoint library everyone can read | The card links to it |
| Short ToU summary (3–5 bullets) | Approved by Legal/Compliance | Shown on the card |
| ToU version string | `2026.1` | Bump it whenever Legal changes the terms |
| Alternate HR contact | HR mailbox / phone | Shown to users who decline |
| The solution Lily lives in (DEV) | — | All new components go here |

**Confirm authentication.** In Copilot Studio, open **Lily** → **Settings** → **Security** → **Authentication**. It should be **Authenticate with Microsoft**, which is the Teams / M365 Copilot default. This setting is what fills in `System.User.PrincipalName`, `System.User.Id`, and `System.User.DisplayName`.

---

## Part 1: Create the SharePoint list

1. Go to your SharePoint site → **+ New** → **List** → **Blank list**.
2. **Name:** `LilyTouAcknowledgements` (no spaces, so the internal name stays clean). Description: `Terms of Use acknowledgements for HR Connect – Lily`. Click **Create**.
3. Rename the **Title** column: click the **Title** header → **Column settings** → **Edit** → **Name:** `UserUPN` → **Save**.
   - The internal name stays `Title`. That's expected, and the flows use `Title`.
4. Add the columns below with **+ Add column**. **Type each name with no spaces exactly as shown** so the internal names match the flows.

| Column name | Type | Settings |
|---|---|---|
| `UserObjectId` | Single line of text | — |
| `DisplayName` | Single line of text | — |
| `TouVersion` | Single line of text | — |
| `Decision` | Single line of text | Will hold `Accepted` or `Declined` |
| `RespondedOn` | Date and time | **More options** → Include time: **Yes** |
| `ExpiresOn` | Date and time | **More options** → Include time: **Yes** |
| `Channel` | Single line of text | — |
| `ConversationId` | Single line of text | — |

5. **Index the lookup columns** so the list stays fast past 5,000 rows:
   - Click **⚙️ (Settings)** → **List settings** → scroll to **Columns** → **Indexed columns** → **Create a new index**.
   - Primary column: **UserUPN (Title)** → **Create**.
   - Repeat for **ExpiresOn**.
6. **Lock down permissions.** Users never touch this list directly; the flows write to it using your connection.
   - **List settings** → **Permissions for this list** → **Stop Inheriting Permissions** → **OK**.
   - Remove broad groups such as Members and Visitors.
   - Keep: the HR admins who need audit access, plus the account behind the flows' SharePoint connection.

✅ **Checkpoint 1:** Add one test row by hand. Then open **List settings**, click each column, and check that the URL ends in `Field=<the name you typed>`. Delete the test row.

---

## Part 2: Environment variables (in Lily's solution)

These keep the flows portable across DEV → UAT → QA, and let you bump the ToU version without editing anything.

1. Go to **make.powerapps.com** → make sure the **DEV** environment is selected → **Solutions** → open **Lily's solution**.
2. **Site variable**
   - **+ New** → **More** → **Environment variable**
   - Display name: `Lily ToU Site` → Data type: **Data source** → Connector: **SharePoint** → Connection: your SharePoint connection → Parameter type: **Site**
   - **Default value:** pick your HR site → **Save**
3. **List variable**
   - **+ New** → **More** → **Environment variable**
   - Display name: `Lily ToU List` → Data type: **Data source** → Connector: **SharePoint** → Parameter type: **List** → Parent: **Lily ToU Site**
   - **Default value:** `LilyTouAcknowledgements` → **Save**
4. **Version variable**
   - **+ New** → **More** → **Environment variable**
   - Display name: `Lily ToU Current Version` → Data type: **Text**
   - **Default value:** `2026.1` → **Save**

✅ **Checkpoint 2:** All three variables appear in the solution's object list under **Environment variables**.

---

## Part 3: Flow 1 – "Lily ToU – Check Acknowledgement"

### 3.1 Create the flow
1. In Lily's solution: **+ New** → **Automation** → **Cloud flow** → **Instant**.
2. Flow name: `Lily ToU - Check Acknowledgement`.
3. Under "Choose how to trigger this flow", search **Copilot Studio** → select **When Copilot Studio calls a flow** → **Create**.
   - On some tenants this trigger is still called **When Power Virtual Agents calls a flow**.
   - If neither appears, see **Troubleshooting → "Can't find the Copilot Studio trigger"** at the end.

### 3.2 Trigger input
1. Click the trigger → **+ Add an input** → **Text**.
2. Name it `UserUPN`.

### 3.3 Compose – clean the UPN
1. **+** below the trigger → **Add an action** → search **Compose** → **Compose (Data Operation)**.
2. Rename the action to `UPNClean`: click **⋯** → **Rename**.
3. Click in **Inputs** → click the **fx** (expression) icon.
4. Type `replace(toLower(` → switch to the **Dynamic content** tab → click **UserUPN** → switch back and finish the expression with `), '''', '''''')`.
   The finished expression looks like:
   ```
   replace(toLower(triggerBody()?['text']), '''', '''''')
   ```
   This lower-cases the UPN and escapes apostrophes (e.g., o'brien@…) so the filter in the next step doesn't break.
5. Click **Add** / **OK**.

### 3.4 Get items
1. **+** → **Add an action** → search **SharePoint** → **Get items**. **Leave the action name as `Get items`**; the expressions below depend on it.
2. **Site Address:** open the dropdown → **Enter custom value** → open **Dynamic content** → under **Environment variables**, pick **Lily ToU Site**.
3. **List Name:** **Enter custom value** → pick **Lily ToU List**.
4. Click **Show all** / **Advanced parameters**, and turn on **Filter Query**, **Order By**, and **Top Count**.
5. **Filter Query.** Type the text below. Wherever a `[TOKEN]` appears, insert dynamic content or an expression instead of typing it:
   ```
   Title eq '[Outputs of UPNClean]' and TouVersion eq '[Lily ToU Current Version]' and Decision eq 'Accepted' and ExpiresOn gt '[NOW]'
   ```
   - `[Outputs of UPNClean]` → Dynamic content → **UPNClean** → **Outputs**
   - `[Lily ToU Current Version]` → Dynamic content → Environment variables → **Lily ToU Current Version**
   - `[NOW]` → **fx** → `formatDateTime(utcNow(), 'yyyy-MM-ddTHH:mm:ssZ')`
   - Keep the single quotes around each token.
6. **Order By:** `ExpiresOn desc`
7. **Top Count:** `1`

### 3.5 Respond to Copilot
1. **+** → **Add an action** → search **Copilot Studio** → **Respond to Copilot** (older name: **Return value(s) to Power Virtual Agents**).
2. **+ Add an output** → **Yes/No** → Name: `HasValidAck` → Value: **fx**:
   ```
   greater(length(outputs('Get_items')?['body/value']), 0)
   ```
3. **+ Add an output** → **Text** → Name: `ExpiresOn` → Value: **fx**:
   ```
   if(greater(length(outputs('Get_items')?['body/value']), 0), first(outputs('Get_items')?['body/value'])?['ExpiresOn'], '')
   ```
4. **+ Add an output** → **Text** → Name: `TouVersion` → Value: Dynamic content → **Lily ToU Current Version**.
5. **Save**.

✅ **Checkpoint 3:** Click **Test** → **Manually** → enter your UPN → **Run**. Since the list is empty, you should get `HasValidAck = false` and `ExpiresOn = ""`. If **Get items** fails, check the Filter Query quotes and the column internal names from Part 1.

---

## Part 4: Flow 2 – "Lily ToU – Record Acknowledgement"

### 4.1 Create the flow
1. Lily's solution → **+ New** → **Automation** → **Cloud flow** → **Instant**.
2. Name: `Lily ToU - Record Acknowledgement`.
3. Trigger: **When Copilot Studio calls a flow** → **Create**.

### 4.2 Trigger inputs
Click the trigger and add six **Text** inputs, in this order:

| Input name | What Copilot Studio will pass |
|---|---|
| `UserUPN` | `System.User.PrincipalName` |
| `UserObjectId` | `System.User.Id` |
| `DisplayName` | `System.User.DisplayName` |
| `Decision` | `Accepted` or `Declined` |
| `Channel` | `System.Activity.ChannelId` |
| `ConversationId` | `System.Conversation.Id` |

### 4.3 Compose – expiry date
1. **+** → **Compose** → rename it `ExpiresOnCalc`.
2. Inputs → **fx**. Type the expression below, inserting the **Decision** token from Dynamic content where shown:
   ```
   if(equals([Decision], 'Accepted'), addDays(utcNow(), 365), null)
   ```

### 4.4 Create item
1. **+** → **SharePoint** → **Create item**.
2. **Site Address** → Enter custom value → **Lily ToU Site**. **List Name** → Enter custom value → **Lily ToU List**.
3. Expand **Advanced parameters** → **Show all**, then map the fields:

| Field | Value |
|---|---|
| UserUPN (Title) | **fx** → `toLower(` + **UserUPN** token + `)` |
| UserObjectId | **UserObjectId** token |
| DisplayName | **DisplayName** token |
| TouVersion | Env var **Lily ToU Current Version** |
| Decision | **Decision** token |
| RespondedOn | **fx** → `utcNow()` |
| ExpiresOn | **ExpiresOnCalc** → **Outputs** |
| Channel | **Channel** token |
| ConversationId | **ConversationId** token |

### 4.5 Respond to Copilot
1. **+** → **Respond to Copilot**.
2. **+ Add an output** → **Text** → Name: `ExpiresOn` → Value: **fx**:
   ```
   coalesce(string(outputs('ExpiresOnCalc')), '')
   ```
3. **Save**.

✅ **Checkpoint 4:** Run two tests.
- **Test → Manually** with your UPN, any object ID and name, `Decision = Accepted`, `Channel = test`, `ConversationId = test`. A row should appear in the list with ExpiresOn about one year out.
- Re-run **Flow 1** with your UPN. It should now return `HasValidAck = true` along with the date.
- Then test `Decision = Declined`. If **Create item** rejects the null ExpiresOn, change the ExpiresOnCalc expression to `addDays(utcNow(), 365)`. Declined rows are ignored anyway, because the Check flow filters on `Decision eq 'Accepted'`.
- Delete the test rows when you're done.

---

## Part 5: The Adaptive Card

Replace the placeholder bullets and URL with your Legal-approved text. Keep the `id` values exactly as they are.

```json
{
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "type": "AdaptiveCard",
  "version": "1.5",
  "body": [
    {
      "type": "TextBlock",
      "text": "HR Connect – Lily: Terms of Use",
      "weight": "Bolder",
      "size": "Large",
      "wrap": true
    },
    {
      "type": "TextBlock",
      "text": "Before using Lily, please review and accept the Terms of Use. You'll be asked again once a year or whenever the terms change.",
      "wrap": true
    },
    {
      "type": "TextBlock",
      "text": "- Lily is an AI assistant and can make mistakes. Verify important information with HR.\n- Don't share sensitive personal information (e.g., SSN, medical details) in chat.\n- Lily's answers are not legal advice and do not change company policy.\n- Conversations may be logged and reviewed in line with company policy.",
      "wrap": true,
      "spacing": "Medium"
    },
    {
      "type": "Input.Toggle",
      "id": "agree",
      "title": "I have read and agree to the HR Connect Terms of Use",
      "valueOn": "true",
      "valueOff": "false",
      "value": "false",
      "wrap": true,
      "spacing": "Medium"
    }
  ],
  "actions": [
    {
      "type": "Action.OpenUrl",
      "title": "Read full Terms",
      "url": "https://REPLACE-WITH-YOUR-TOU-PDF-LINK"
    },
    {
      "type": "Action.Submit",
      "id": "accept",
      "title": "Accept",
      "style": "positive"
    },
    {
      "type": "Action.Submit",
      "id": "decline",
      "title": "Decline"
    }
  ]
}
```

> The checkbox isn't marked `isRequired`, because that would also block the **Decline** button. Part 6 validates the checkbox in the topic instead.

---

## Part 6: Build the gate topic in Copilot Studio

Open **copilotstudio.microsoft.com** → **DEV** environment → **Lily** → **Topics**.

### 6.1 Create the topic
1. **+ Add a topic** → **From blank**.
2. Click the topic name at the top-left and rename it `ToU Gate`.

### 6.2 Change the trigger
1. Hover over the **Trigger** node → click the **⋯** / pencil → **Change trigger** → select **A message is received**.
2. Leave the trigger's **Condition** blank for now. You'll add it in 6.8, after the global variable exists.

### 6.3 Call the Check flow
1. **+** under the trigger → **Call an action** (newer UI: **Add a tool** → **Flow** tab) → select **Lily ToU - Check Acknowledgement**.
   - If it isn't listed, refresh the page. Flows only appear once they've been saved with the Copilot Studio trigger.
2. **UserUPN** → **…** / **{x}** → **System** → `User.PrincipalName`.
3. Outputs: Copilot Studio auto-creates topic variables. Rename them with the pencil icon on each:
   - `HasValidAck` → `Topic.HasValidAck`
   - `ExpiresOn` → `Topic.CheckExpiresOn`
   - `TouVersion` → `Topic.TouVersion`

### 6.4 Branch: already accepted?
1. **+** → **Add a condition**.
2. Left branch: **Select a variable** → `Topic.HasValidAck` → **is equal to** → `true`.
3. Inside this branch:
   - **+** → **Variable management** → **Set a variable value**
     - **Set variable** → **Create new** → rename it `TouExpiresOn`. Then click the variable name → **Variable properties** pane → set **Usage** to **Global (any topic can access)**. It is now `Global.TouExpiresOn`.
     - **To value** → **…** → **Formula** tab → `DateTimeValue(Topic.CheckExpiresOn)` → **Insert**.
   - **+** → **Topic management** → **End current topic**.

   No message here. Lily steps aside silently and handles the user's question normally.

### 6.5 "All other conditions" branch: show the card
1. Under **All other conditions** → **+** → **Ask with adaptive card**.
2. Click the card node → in the properties pane, open **Edit adaptive card** → delete the sample JSON → paste the JSON from Part 5 → **Save** → close.
3. Check the node's **Outputs**. You should see `agree` and `actionSubmitId`. Rename them to `Topic.Agree` and `Topic.ActionSubmitId`.
   - If `actionSubmitId` is missing: open **Edit schema** on the node and confirm the submit actions have `id`s, then re-save the card.
4. Still on the card node: **Properties** (⋯ → **Properties**) → **Question behavior**:
   - **Skip behavior:** Ask every time
   - **Interruptions:** turn **off** "Allow switching to another topic"
   - **Reprompt:** Repeat up to 2 times. Message: `Please choose Accept or Decline on the card above to continue.`

### 6.6 Branch on the card response
Below the card node: **+** → **Add a condition**. Build three branches:

**Branch A – Accepted and checked**
1. Condition: `Topic.ActionSubmitId` **is equal to** `accept`. Then **+ New condition** (AND): `Topic.Agree` **is equal to** `true` (as text).
2. **Call an action** → **Lily ToU - Record Acknowledgement**:

   | Input | Value |
   |---|---|
   | UserUPN | `System.User.PrincipalName` |
   | UserObjectId | `System.User.Id` |
   | DisplayName | `System.User.DisplayName` |
   | Decision | type `Accepted` |
   | Channel | `System.Activity.ChannelId` |
   | ConversationId | `System.Conversation.Id` |

   Rename the output to `Topic.RecordExpiresOn`.
3. **Set a variable value** → `Global.TouExpiresOn` → Formula: `DateTimeValue(Topic.RecordExpiresOn)`.
4. **Send a message:** `Thanks, you're all set! ✅ You won't be asked again until {Text(Global.TouExpiresOn, "mmmm d, yyyy")}.`
   - To insert the formula: **{x}** → **Formula** tab.
5. **End current topic.**

**Branch B – Clicked Accept without checking the box**
1. **+ Add condition** (a new branch): `Topic.ActionSubmitId` **is equal to** `accept`.
2. **Send a message:** `Please check "I have read and agree" before selecting Accept.`
3. **+** → **Topic management** → **Go to step** → click the **Ask with adaptive card** node.

**All other conditions – Declined**
1. **Call an action** → **Lily ToU - Record Acknowledgement**. Use the same inputs as Branch A, but `Decision` = `Declined`.
2. **Send a message:** `No problem. You'll need to accept the Terms of Use before using HR Connect – Lily. For help in the meantime, contact HR at [mailbox/phone].`
3. **+** → **Topic management** → **End conversation**.

> Branch order matters. Branch A must sit **above** Branch B. Use the **⋯** on a branch to move it if needed.

### 6.7 Save
Click **Save** (top-right).

### 6.8 Add the trigger condition
1. Click the **Trigger** node → **⋯** → **Properties**.
2. **Condition** → **…** → **Formula** tab → paste:
   ```
   !IsBlank(System.Activity.Text) && (IsBlank(Global.TouExpiresOn) || Global.TouExpiresOn < Now())
   ```
   - `!IsBlank(System.Activity.Text)` keeps card button clicks from re-firing the gate, since card submits carry no text.
   - The date check makes the gate fire only when Lily has no valid acceptance cached for this conversation, or when the cached one has expired.
3. **Priority:** leave the default, unless you already have other "A message is received" topics. In that case, make sure this one runs first.
4. **Save**.

✅ **Checkpoint 5:** Run two tests in the **Test your agent** pane.
- Clear the list, refresh the test pane (**⟳**), and type `What's the PTO policy?`. The card should appear.
- Check the box and click **Accept**. You should get the confirmation, then Lily should answer the PTO question.
  - If Lily *doesn't* answer the original question, add `Now, what can I help you with?` to the Branch A confirmation message.

---

## Part 7: Publish and test in the real channels

1. **Publish** (top-right) → **Publish** → wait for "Published successfully".
2. Run each test below in **Teams** and in **M365 Copilot**. Use a test account if you have one, and clear its rows from the list between runs.

| # | Test | Expected |
|---|---|---|
| 1 | First message ever | Card appears |
| 2 | Click Accept **without** checking the box | "Please check…" message, card shown again |
| 3 | Check the box → Accept | Confirmation; row in list with Decision = Accepted, ExpiresOn about +1 year |
| 4 | Send another message | No card. Flow 1's run history shows **no new run** (cache is working) |
| 5 | New conversation (in Teams, type `start over`) | No card. Flow 1 **does** run and returns true |
| 6 | In the list, edit your row's ExpiresOn to yesterday → new conversation | Card appears again |
| 7 | Change **Lily ToU Current Version** to `2026.2` → new conversation | Card appears again. Set it back afterward |
| 8 | Click Decline | Row logged as Declined; message shown; conversation ends; next message shows the card again |
| 9 | Type a message while the card is waiting | Reprompt; no access to Lily without a choice |

> To change an environment variable's value in DEV: Solution → click the variable → **Current value** → **+ New value**.

---

## Part 8: Promote to UAT / QA

1. Make sure everything is in Lily's solution: both flows, all three environment variables, the topic, and the SharePoint **connection reference**.
   - If a flow is missing: **Add existing** → **Automation** → **Cloud flow**.
2. **Export** → **Managed**, as usual for your pipeline.
3. On import into UAT/QA, the import wizard asks for:
   - **Connection reference** → choose the SharePoint connection for that environment.
   - **Lily ToU Site / List** → point to that environment's site and list. Either create a matching list there, or point all environments at one shared list.
   - **Lily ToU Current Version** → keep `2026.1`.
4. After import: turn on both flows if they're off → open Lily in that environment → **Publish**.

---

## Troubleshooting

**Can't find the Copilot Studio trigger.** Create the flow from the topic instead.
1. In the topic: **Call an action** → **Create a flow**. This opens Power Automate with the correct trigger and response already in place.
2. Build the steps from Part 3 or 4.
3. Back in your solution, use **Add existing** if the flow didn't land there.

**Card appears every message.** One of these is the cause:
- `Global.TouExpiresOn` is still a **Topic** variable rather than a Global one. Check its Usage setting (6.4).
- The flow returned an empty `ExpiresOn`.
- `DateTimeValue` couldn't parse the returned text. Check the flow's run output.

**Flow 1 always returns false after accepting.** Two common causes:
- The UPN case doesn't match. Both flows lower-case it, so check that you used `toLower` in Create item.
- The ToU version in the row doesn't match the env var's **current** value.

**`System.User.PrincipalName` is blank.** Authentication isn't set to **Authenticate with Microsoft**, or you're testing in a channel without SSO.

**Want Dataverse instead of SharePoint later?** The design stays identical. Swap the list for a custom table in the solution, and swap the SharePoint actions for Dataverse **List rows** / **Add a new row**. The Dataverse **List rows** filter uses the same OData syntax.
