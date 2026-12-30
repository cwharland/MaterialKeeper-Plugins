# MaterialKeeper

MaterialKeeper is a Dalamud API 15 plugin for inventory economics and liquidation planning in FFXIV. Version 0.6.22 is a test build. It can scan inventory, check AutoRetainer protection, look up market prices, and preview a liquidation plan.

## Install in Dalamud

1. Open Dalamud Settings with `/xlsettings` and select **Experimental**.
2. Under **Custom Plugin Repositories**, add this URL, enable the entry, and save.

   ```text
   https://raw.githubusercontent.com/cwharland/MaterialKeeper-Plugins/main/pluginmaster.json
   ```

3. Open `/xlplugins`, search for **MaterialKeeper**, and install it.
4. Open the plugin with `/materialkeeper`.

For manual installation, [download the ZIP](https://raw.githubusercontent.com/cwharland/MaterialKeeper-Plugins/main/versions/0.6.22/MaterialKeeper.zip), extract it, and register `MaterialKeeper.dll` in Dalamud’s developer plugin settings.

## Test the current build

Right-click an eligible item in your bags or retainer inventory and choose a MaterialKeeper vendor or market preference. The preference applies by item type and feeds the batch review. Remove it from the same menu or under **Settings → Inventory cleanup**. Crafting materials, including demimateria, have no automatic reserve. Use AutoRetainer to protect items you want to keep. The materia reserve defaults to zero and can be set under **Settings → Pricing and reserves**.

At the summoning bell, choose **Overview → Sweep and Review Sales**. MaterialKeeper scans available retainers, checks market prices, and returns to the retainer list with a review showing separate vendor, market, and storage counts. When every sale list is full, the review can offer storage moves for marketable bag stock. Market stock already on retainers stays where it is. Once approved, vendor sales run first from their original inventories. With a free bag slot, approved market stock can be staged for another retainer when the original sale list fills. Bulk workflows return to the retainer list when the game is ready. **Sweep Market Stock** groups matching marketable items from bags and retainer storage on the same retainer when space allows. If the game asks to clear retainer buyback when switching retainers, answer the game prompt and the batch will continue.

Use **Overview → Unclassified retainer stacks** to find unclassified items. Select **Consider for sale** on items you want evaluated, then scan for prices. Remove item rules under **Settings → Inventory cleanup**. In **Inventory Purge**, listings that clear a full retainer slot take priority.

Choose **Plan → Consolidate market stock** to review moves that combine matching unlisted market stock on one retainer. Consolidation requires a free player bag slot and receiving space.

Run **Scan Inventory** to inspect your player bags. To scan retainer storage or existing listings, open the corresponding retainer window before scanning again. Use **Review Plan** and **Dry Run** to see the proposed actions. AutoRetainer must be loaded for the scan to resolve its protection policy.

Dalamud opens the MaterialKeeper **Settings** tab. At a standard NPC shop, **Plan → Track a manual vendor sale** records a matching item and gil change after you make the sale yourself.

To try assisted retainer withdrawal, enable it in Settings, scan an open retainer, and choose a recommended full stack under **Plan → Assisted retainer withdrawal**. Each withdrawal requires confirmation.

To try an assisted NPC sale, enable **Experimental single-stack vendor sales**, open a standard NPC shop, and scan. Under **Plan → NPC vendor sale**, choose one recommended full stack and select **Send Sale to NPC Shop**. Review any confirmation in the game.

With retainer storage open, **Plan → Retainer vendor sale** can sell one recommended full stack from your bags or the selected retainer’s storage.

**Scan Inventory** reuses cached market quotes. **Market → Refresh Prices** requests new quotes. **Inventory → Protected only** shows protected items.

**Inventory** and **Plan** default to market items first in green, vendor items next in orange, and other decisions in gray. Use **Sort by** to change the order.

Enable **Retainer batches** in Settings. Open and scan the target retainer’s inventory for sales and transfers, or its sale list for Market Board actions. Choose a mode under **Plan → Run a batch**, review the selected stacks, and click the action once to start. Each step is verified before the next one runs.

**Inventory → Protected only** includes recognized gear turn-ins and untradeable exchange costs. Rescan after updating to refresh item classifications.

Furnishings have no default protection or crafting-material reserve. Explicit AutoRetainer protections still apply.

With **Retainer batches** enabled, scan an open retainer and use **Sell** or **List** on individual rows. **Plan → Sell and List Recommendations** runs reviewed vendor recommendations first and then lists market items using available slots. Partial vendor recommendations need a free slot for the split.

Use **Review** to open a batch’s review window, deselect any rows, then choose **Run batch**. Minions already learned by the current character can be evaluated for sale.

During a batch, the execution window shows progress and contains the pause and stop controls. Allagan gil pieces appear as **Always sell** unless explicitly protected.

If a combined batch asks you to open the same retainer’s sale list, handle any game prompt and open the list. The approved listings resume when the window is verified.

Market suggestions use observed purchase sizes. Each batch uses your bags and the selected retainer for stock and reserve checks.

Enable **Settings → Inventory cleanup → Enable confirmed discard for unusable duplicates** to open the game’s discard prompt from eligible rows. Discard is an individual action and is excluded from batches.

**Gather Market Lots** moves small marketable stacks to the selected retainer and merges compatible stacks up to the typical lot size.

From the game’s Retainer List, use **Plan → Sweep Market Stock Across Retainers** to inspect available retainers and move marketable player stacks to matching stock or spare storage.

The Market page labels quote sources. A sweep prices the stock it finds after it inspects retainer inventories.

Open a retainer’s Market Board sale list, scan, then use **Plan → Reprice listings** or **Recover stale listings**. Recovered items return to your bags. The recovery review shows whether each item will be held or returned to normal sale review.

For faster clearance, select **Inventory Purge** on Overview. Scan and review sales as usual. When you scan a retainer’s sale list, review suggested daily cuts and stale lot recoveries under **Plan**.
