# Partnership

The **Partnership** tab helps run in-game giveaways: it builds a list of pilots you've fought from your combat logs, then randomly assigns skins from your inventory to them. It only reads the logs and never changes them.

The tab has three parts: **Pilot Scan**, **Skin Inventory** and **Assignment**.

## 1. Find the pilots (Pilot Scan)

1. Check the **Combat log folder:**. It's your EVE `Gamelogs` folder, found automatically; use **Browse…** if yours is elsewhere.
2. Optional: set a date range with **From:** and **To:** (`yyyy-mm-dd`, in EVE time, the same clock as the logs). Leave both blank to scan everything.
3. Under **Count as fought:**, choose what counts as an encounter:
   - **Damage / EWAR**: weapon hits, and energy neutralizers and drains, in either direction.
   - **Healed me**: remote armour, shield or hull repair, or capacitor, you received. Repairs you gave don't count.
   - **Tackled me**: warp scrambles, disruptors or webs applied to you. Tackle you only saw, between other pilots, doesn't count.
4. Click **Scan Logs**.

The table lists each pilot with how often you met them, the ships you saw them in, and when you last saw them. Only pilots ticked in the **In Pool** column take part in the draw. Scanning again keeps anyone you unticked out of the pool.

Your own characters are left out automatically: each log names the character it belongs to, and the status line says how many were left out.

For repairs and tackle, the logs show the other ship's overview label rather than a plain name. EVEMA works out which part of your label is the pilot from your own logs, so it doesn't matter how your overview orders them. A label that holds only a name is usually an NPC or a drone, so it counts only for a pilot your logs name elsewhere.

Tidy the list:

- **Add Pilot** adds someone by hand.
- The checkbox in the **In Pool** column's header puts every pilot in the pool, or takes every pilot out. **⋯** → **Invert Selection** swaps them.
- Right-click a pilot (or several highlighted ones) for **Remove**, which takes them out of this list, or **Blacklist and Remove**, which also keeps future scans from adding them. A scan brings back a pilot you only removed.
- While any pilots are ticked, a bar under the table offers **Remove Checked**, which takes them out of this list, and **Blacklist Checked**, which moves their names (NPCs, drones, your own alts) to the blacklist so future scans skip them. **⋯** → **Manage Blacklist…** edits that list.

## 2. Load the prizes (Skin Inventory)

- **Import** replaces the inventory with a pasted list. In game, open the container holding the skins, select the items, copy them, and paste into the **Import Skin Inventory** window. One line per skin, name then count.
- **Add Skin** and **Remove** edit the list by hand.

## 3. Run the draw (Assignment)

1. Optional: under **Options**, enter a **Seed**. The same seed, pilots and skins always give the same draw, so you can preview a result, or let others check it. Leave it blank and EVEMA picks one and shows it after the draw, so any draw can be repeated.
2. Optional: under **Options**, set **Max winners**.
3. Optional: under **Draw odds**, pick how skins and pilots are drawn (below).
4. Click **Run Draw**. Each winner in turn gets a skin, until pilots, skins or **Max winners** run out.
5. Optional: under **Options**, tick **Reveal on the prize wheel** to give the winners away one spin at a time (below).

### Prize wheel

With **Reveal on the prize wheel** ticked, the draw opens a wheel styled as a ship's targeting display, made to be shown on a stream or in fleet comms. It shows the pilot who is up next. Click **Spin** (or press Space or Enter) and the wheel turns for a few seconds, slowing to a crawl, until the lock-on bracket at the top snaps shut on their skin and **Target locked** comes up with its name. Winners so far are listed down the right, numbered. Spin again for the next pilot, or click **Reveal All** to show everyone left at once. Winners are revealed in the order the draw picked them.

For a stream:

- Drag the window's edges to make it bigger; the wheel grows with it.
- **Fullscreen** (or F11) fills the screen. Esc or F11 leaves fullscreen; Esc again closes the wheel.
- The buttons along the bottom stay faint until the pointer is over them, so a capture shows the wheel rather than the controls.
- **Sound** plays a tick as each slice passes the pointer and a tone on lock-on. It is off until you turn it on, and EVEMA remembers your choice. On macOS it needs `afplay`, which comes with the system; on Linux, `paplay` or `aplay`.

The wheel doesn't change who wins. The draw is worked out first, from the seed and the draw odds, exactly as without the wheel, and the wheel lands on that result. Each slice is sized by that skin type's real chance at that pick, with the skins already given to earlier winners taken off, so a slice gets smaller as its type runs out. Very thin slices have no label; the line under the wheel names the skin under the pointer while it turns.

To show the wheel again for the draw on screen, use **⋯** → **Spin the Prize Wheel**. A draw brought back after restarting EVEMA can't be shown on the wheel, since the order its winners were picked in isn't saved.

### Draw odds

The **Draw odds** panel shows how the next draw will pick, before you run it. **Skins** chooses how likely each skin type is:

- **Every copy equal** (the original draw): every copy is one ticket. With 20 copies, each copy is a 1 in 20 chance, so a type with 16 copies comes up far more often than a type with one.
- **Every type equal**: every type is one ticket, however many copies it has, until it runs out. With 5 types, each is a 1 in 5 chance.
- **Custom weights**: type a **Weight** for each type in the table. 2 is twice as likely as 1, 0.5 half as likely, and 0 is only drawn once nothing else is left. Weights are saved with the inventory and kept when you import it again.
- **Rare skins stay rare**: each type counts its copies squared, so common skins make up most prizes and a one-off is a real jackpot.

**Pilots** chooses who is likely to win, which matters only when there are more pilots than skins:

- **Every pilot equal**: everyone in the pool has the same chance.
- **Top pilots favored**: a pilot's chance grows with how many times you met them in the logs (the Pilot Scan **Count**). A pilot added by hand counts once.

The table lists each type with its copies, weight, **Chance per pick** (the chance the first skin handed out is that type) and **Expected** (how many of that type a draw hands out on average). Pilot Scan's **Win Chance** column shows each pilot's chance of a skin. For the weighted modes, EVEMA works these out by running the draw a couple of thousand times, so they're close estimates rather than exact figures. The modes you pick are remembered, and each draw saves its modes (and any custom weights) in the draw history.

The results list who gets which skin, plus **Pilots with no skin left** and **Leftover skin inventory**.

Each winner's row also shows who the pilot is: their current **Corporation** and **Alliance**, from ESI, which fill in a moment after the draw. Once a pilot is found, their name becomes a link: click it to open their page on zKillboard, the community killboard, in your browser, for their kills, losses and history. "No such character" means ESI knows no character by that exact name, and the name stays plain text.

Deliver the skins:

1. Right-click a winner → **Copy Name**, and paste it into the in-game contract. **Copy Skin Name** is there too.
2. Tick **Contracted** once the contract is sent. The count next to **Finished** shows how many are done.
3. Click **Finished** when the giveaway is done. EVEMA asks first if some winners aren't ticked. The draw is cleared from the tab, ready for the next one.

Every draw is saved for your records, one file each, with its seed, winners, when each was contracted, the pilots left out and the leftover skins. A draw replaced by a new one before it was finished is kept and marked as replaced. If you close EVEMA before clicking **Finished**, the draw and its ticks are back when you open it again. **⋯** → **Open Draw History Folder** shows the files.

- **⋯** → **Copy Results** or **Export to File…** to share the result.
- **Apply to Inventory** takes each assigned skin off the inventory, ready for the next giveaway.
